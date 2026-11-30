# Deploy e Instalação — RUMO

## Instalar e testar

| Plataforma | Como |
|---|---|
| **Android** | Baixe e instale o APK: <https://rumo-app.duckdns.org/download/rumo.apk>. Permita a instalação de fontes desconhecidas quando o Android pedir |
| **Navegador** (qualquer sistema) | Acesse <https://rumo-app.duckdns.org> |
| **iOS** | Sem distribuição pública. Use o navegador ou rode pelo Xcode (ver abaixo) |

O app pede a localização só enquanto está aberto. Sem GPS, ele usa uma posição padrão. Se a organização ligar o rastreamento, cada membro vê o que será coletado e decide se autoriza; recusar não impede o uso.

### Acesso para avaliação

A carteira é da organização: uma conta nova só vê as abas **Organização** e **Perfil** até entrar numa organização com CRM conectado. Para ver o app completo:

1. Peça o **código de convite da organização de demonstração** ao responsável pelo projeto, pelo contato da [Política de Privacidade](https://github.com/danielfercope/rumo-app/blob/main/POLITICA_DE_PRIVACIDADE.md#8-contato) (seção 8). Por segurança, o código não é publicado.
2. Crie uma conta (e-mail e senha ou Google).
3. Na aba **Organização**, em **Entrar com um convite**, cole o código e toque em **Entrar na organização**.
4. As abas **Radar** e **Leads** aparecem com a carteira de demonstração.

## Ambiente de produção (AWS, us-east-1)

| Peça | O quê |
|---|---|
| Servidor | 1 EC2 `t3.micro` com volume EBS de dados e IP elástico, criada por CloudFormation (`infra/aws/backend-stack.yaml`). Acesso só por SSM, sem SSH |
| Contêineres | `docker-compose.backend.yml` + `docker-compose.prod.yml`: Postgres/PostGIS, PostgREST, FastAPI e Caddy. Só as portas 80/443 ficam abertas |
| Domínio e TLS | `rumo-app.duckdns.org`, com certificado automático do Let's Encrypt pelo Caddy |
| Segredos | AWS Secrets Manager (`rumo-app/backend-env`, `rumo-app/firebase-service-account`) |
| Site e APK | Gerados na pipeline ou localmente, enviados a um bucket S3 privado (`infra/aws/artifacts-stack.yaml`) e servidos pelo Caddy no mesmo domínio da API |
| Logs | CloudWatch Logs, grupo `/rumo-app/backend` |

### Publicar uma versão

A EC2 acompanha a branch `main`. Ordem: merge na `main` → deploy → migrações novas, se houver, **antes** de publicar o app que depende delas.

**Pela pipeline** (recomendado): **Actions → Deploy → Run workflow**, na `main`, escolhendo `tudo`, `backend`, `web` ou `apk`. O workflow roda o CI inteiro e só então publica.

**Com migração nova**, não use `tudo`: rode `backend` (leva o arquivo para a EC2), aplique a migração e só então rode `web` e `apk`.

**Manualmente** (alternativa):

```bash
make deploy INSTANCE_ID=<instance-id>
make deploy-web INSTANCE_ID=<instance-id> ARTIFACTS_BUCKET=<bucket>
make deploy-apk INSTANCE_ID=<instance-id> ARTIFACTS_BUCKET=<bucket>
```

Migrações em `db/schema/` não são aplicadas sozinhas num banco existente, e a pipeline não as aplica. Os scripts de `infra/scripts/` (`enable_carteira_sync.sh`, `isolate_organizations.sh`) cobrem parte delas, com `DRY_RUN=1` para conferir antes; para as demais, o comando está no [README](https://github.com/danielfercope/rumo-app/blob/main/README.md#migrações-em-produção).

### Provisionar do zero (uma vez)

```bash
aws secretsmanager create-secret --region us-east-1 --name rumo-app/backend-env --secret-string file://infra/.env.json
aws secretsmanager create-secret --region us-east-1 --name rumo-app/firebase-service-account --secret-string file://infra/firebase-service-account.json

aws cloudformation deploy --region us-east-1 --template-file infra/aws/backend-stack.yaml \
  --stack-name rumo-app-backend --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides VpcId=<vpc-id> SubnetId=<subnet-id> AvailabilityZone=<az>

aws cloudformation deploy --region us-east-1 --template-file infra/aws/artifacts-stack.yaml \
  --stack-name rumo-app-artifacts --capabilities CAPABILITY_NAMED_IAM
```

## Rodar localmente

Pré-requisitos: Flutter, Docker, um projeto Firebase e as chaves do Google Maps.

```bash
cp infra/.env.example infra/.env   # segredos do backend
make db-up                          # db + postgrest + backend + caddy em http://localhost:8080
make data                           # opcional: empresas fictícias
make run DEVICE=chrome              # ou DEVICE=<id> de `flutter devices`
```

O `make run` sobe o backend e passa o IP atual da máquina ao app, então funciona no celular físico sem editar nada. No iOS, copie `ios/Flutter/Secrets.xcconfig.example` para `Secrets.xcconfig`, preencha `GOOGLE_MAPS_API_KEY` e rode `cd ios && pod install`.

### Gerar o APK

```bash
flutter build apk --release --dart-define-from-file=.env   # exige android/key.properties + keystore
```

## CI/CD

`.github/workflows/ci.yml` roda a cada push em `main`/`dev` e em todo pull request:

| Job | O que faz |
|---|---|
| App | Formatação (`dart format --set-exit-if-changed`), `flutter analyze` e `flutter test` com cobertura |
| Backend | `pytest` com cobertura mínima de 75% e build da imagem Docker |
| Banco | `make test-db`: isolamento entre organizações e consentimento do rastreamento |
| SonarCloud | Análise de `lib/` e `backend/app` com as coberturas |

`.github/workflows/deploy.yml` publica em produção, por disparo manual na `main`, depois do CI. Infraestrutura e migrações ficam fora dele. A configuração (secrets e variáveis) está no [README](https://github.com/danielfercope/rumo-app/blob/main/README.md#deploy-e-produção).
