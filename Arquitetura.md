# Arquitetura — RUMO

Resumo da arquitetura. O detalhe completo (tabelas, RPCs, variáveis, decisões) está no [README do repositório](https://github.com/danielfercope/rumo-app/blob/main/README.md).

## Visão geral

```mermaid
flowchart LR
    subgraph Cliente
        APP[App Flutter<br/>Android · iOS · Web]
    end

    FB[(Firebase<br/>Auth · Crashlytics · Analytics)]

    subgraph EC2["AWS EC2 · Docker Compose"]
        CADDY[Caddy<br/>TLS · proxy · site e APK]
        PGRST[PostgREST]
        API[Backend FastAPI]
        DB[(PostgreSQL 16<br/>+ PostGIS)]
    end

    CW[(CloudWatch Logs)]
    HUB[HubSpot<br/>CRM de cada organização]
    PUB[Fontes públicas<br/>BrasilAPI · Minha Receita · Compras.gov<br/>IBGE · Comex Stat]
    GOO[Google<br/>Geocoding · Places]
    MAPS[Google Maps / OpenStreetMap]

    APP -- login --> FB
    APP -- "/rest/* (tabelas e RPCs)" --> CADDY
    APP -- "/backend/* (token, CRM, carteira,<br/>enriquecimento, diagnóstico)" --> CADDY
    APP -- tiles --> MAPS
    CADDY --> PGRST --> DB
    CADDY --> API
    API -- valida idToken --> FB
    API -- "papel crm_sync" --> PGRST
    API --> HUB
    API --> PUB
    API --> GOO
    EC2 -. logs dos containers .-> CW
```

**Segurança:** o app nunca acessa o banco com credencial própria. Ele troca o `idToken` do Firebase por um **JWT interno** (`POST /backend/auth/exchange`), e o PostgREST usa esse JWT para aplicar **Row Level Security** no Postgres.

## App (Flutter) — MVVM feature-first

| Camada | Onde | Exemplos |
|---|---|---|
| **Model** | `features/*/models/` | `Company`, `UserProfile`, `Group`, `CrmConnection`, `PriorityResult`, `TaxDiagnosis` |
| **View** | `*_page.dart`, `presentation/` | `RadarPage`, `LeadsPage`, `CompanyDetailsModal`, `CrmConnectionWizard` |
| **ViewModel** | providers do Riverpod 2 (`Notifier`, `FutureProvider`) | `mapFiltersProvider`, `radarViewModelProvider`, `companiesProvider`, `priorityProvider` |
| **Dados** | `services/`, `data/` | `CompanyRepository` (interface `ICompanyRepository`) → `CompanyService` → `ApiClient` |

```
lib/
├── main.dart              # Firebase, roteamento por login e abas
├── core/                  # AppConfig, ApiClient, analytics, relatório de erros do Web
└── features/
    ├── auth/              # login, cadastro, perfil, política de privacidade
    ├── groups/            # organizações, convite, membros, aceite do rastreamento, Mapa da Equipe, histórico
    ├── carteira/          # conexão com o CRM e prioridade dos leads
    ├── map/               # Radar: mapa, filtros, pinos por prioridade, detalhes
    ├── leads/             # busca e visão Prioridades
    ├── enrichment/        # dados públicos nos detalhes (Receita, governo, município, Google)
    ├── diagnosis/         # oportunidade tributária
    └── company/           # cadastro de empresa e ações no CRM
```

A navegação está na página [Navegação](Navegacao).

## Backend (FastAPI)

| Rota (`/backend/...`) | Função |
|---|---|
| `POST /auth/exchange` | Troca o `idToken` do Firebase pelo JWT interno |
| `POST /company-lookup` | Dados do CNPJ (BrasilAPI) |
| `POST /crm` | Notas e contatos no CRM da organização (ler e gravar) |
| `GET /enriquecimento/{fonte}` | Dados públicos: `receita`, `compras`, `comex`, `municipio`, `google` (com cache) |
| `GET /diagnostico/tributario` | Oportunidade de recuperação tributária |
| `GET /carteira/prioridade`, `/carteira/prioridade/empresa` | Leads por prioridade e a explicação de um lead |
| `POST /carteira/conexao/validar`, `/previa`, `/sincronizar` · `PUT`/`DELETE /carteira/conexao` | Conectar, sincronizar e desconectar o CRM (só admin) |
| `POST /client-errors` | Erros do Flutter Web, gravados no log |

Os serviços ficam em `backend/app/services/`, com nomes que não citam o fornecedor (`CrmService`, `CompanyLookupService`, `GeocodingService`, `CrmConnector`), para trocar de provedor sem mudar o contrato. Um loop em segundo plano sincroniza a carteira de cada organização com o CRM a cada 10 minutos e recalcula a prioridade quando a carteira muda.

## Banco de dados

PostgreSQL + PostGIS, schema em `db/schema/001…021_*.sql`.

| Grupo | Tabelas |
|---|---|
| Empresas (catálogo global de dados públicos) | `companies`, `company_financial_profile`, `company_contacts`, `company_crm_sync` |
| Organização | `groups`, `group_members`, `carteira_empresas` (empresa ↔ organização, com status cliente/lead/perdido) |
| CRM | `crm_conexoes` (token cifrado), `sincronizacoes`, `carteira_pendencias` |
| Prioridade | `prioridade_modelos`, `carteira_prioridade` |
| Enriquecimento e diagnóstico | `enriquecimento_cache`, `teses_tributarias` (+ `_perguntas`, `_cnaes`) |
| Usuários e rastreamento | `profiles`, `tracking_equipe`, `tracking_history`, `tracking_consentimentos` |

### Isolamento entre organizações

A carteira é da organização e não existe base global. O isolamento é aplicado em três camadas:

1. **Banco:** `companies` e as tabelas satélite só são legíveis se a empresa está na carteira de uma organização do usuário. As buscas e o cadastro exigem organização com CRM conectado.
2. **Backend:** cada rota confere se o usuário é membro, se a organização tem CRM e se o CNPJ está na carteira dela.
3. **App:** sem organização com CRM, as abas Radar e Leads nem aparecem.

Testado em `db/tests/isolation_test.sql` (`make test-db`).

### Rastreamento com consentimento

O administrador liga o rastreamento da organização, mas nada é coletado sem o aceite de cada membro:

1. **App:** o `TrackingGate` mostra a tela de autorização a quem ainda não decidiu e só inicia a coleta com o aceite. Em **Organização → Minha localização** o membro revê ou retira a autorização.
2. **Banco** (`021_consentimento_rastreamento.sql`): sem aceite a gravação é recusada; o administrador só lê o que foi registrado depois do aceite dado à organização dele; a hora de cada ponto é a do servidor.

Cada decisão fica registrada com data e versão do texto. Testado em `db/tests/isolation_test.sql`.

## Qualidade e observabilidade

| Item | Ferramenta |
|---|---|
| CI | GitHub Actions: app (formatação, `flutter analyze`, `flutter test`), backend (`pytest` com cobertura mínima de 75% e imagem Docker), banco (`make test-db`) e SonarCloud |
| CD | GitHub Actions (`deploy.yml`), disparo manual na `main` |
| Análise estática e segurança | SonarCloud (projeto `danielfercope_rumo-app`) |
| Testes | `test/` (Flutter: modelos, providers, serviços e widgets), `backend/tests/` (pytest + respx), `db/tests/` (isolamento) |
| Erros no app | Firebase Crashlytics (Android/iOS); no Web, `POST /backend/client-errors` |
| Uso | Firebase Analytics (navegação entre abas) |
| Logs do servidor | CloudWatch Logs, grupo `/rumo-app/backend`, um stream por container |
| Infraestrutura como código | CloudFormation (`infra/aws/backend-stack.yaml`, `artifacts-stack.yaml`) |
