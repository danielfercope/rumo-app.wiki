# Deploy e Instalação — RUMO

## Web (Docker + nginx)

```bash
# Build e subir localmente
docker-compose up --build
```

Build multi-stage: `flutter build web --release --dart-define-from-file=.env` na primeira etapa, servido via `nginx:alpine` na segunda.

## Android — instalação para testes (Firebase App Distribution)

O app é distribuído para testadores via Firebase App Distribution (projeto Firebase `rumo-app-b05fe`). Para instalar:

1. Peça para ser adicionado ao grupo de testadores.
2. Você receberá um convite por e-mail com o link de instalação.
3. Instale o app Firebase App Tester (Android) e baixe a release mais recente pelo link recebido.

Link da release mais recente disponível no [console do Firebase](https://console.firebase.google.com/project/rumo-app-b05fe/appdistribution).

## Build local (desenvolvimento)

```bash
# Rodar em modo desenvolvimento (Web)
flutter run -d chrome --dart-define-from-file=.env

# Build web de produção
flutter build web --release --dart-define-from-file=.env

# Build APK de release (assinado)
flutter build apk --release --dart-define-from-file=.env

# Análise estática
flutter analyze
```

O build de release Android usa um keystore próprio (`android/app/upload-keystore.jks`, fora do controle de versão) configurado via `android/key.properties`. Veja `android/app/build.gradle.kts` para a configuração de assinatura.

## Variáveis de ambiente

Definidas em `.env` (não versionado) e injetadas via `--dart-define-from-file=.env`. Ver `lib/core/app_config.dart` para a lista de variáveis esperadas (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `GOOGLE_API_KEY`, `TOKEN_EMPRESA_AQUI`, `HUBSPOT_TOKEN`, `URL_WEBHOOK_CRM`, entre outras).

## CI/CD

Pipeline em `.github/workflows/ci.yml` (GitHub Actions): roda `flutter analyze`, `dart format --set-exit-if-changed` e `flutter test` em todo push para `main`/`dev` e em qualquer pull request.
