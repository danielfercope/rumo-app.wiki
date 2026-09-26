# Arquitetura — RUMO

## Estrutura de diretórios

```
lib/
├── main.dart                          # Inicialização + roteamento por authState
│
├── core/
│   ├── app_config.dart                # Variáveis de ambiente (--dart-define-from-file)
│   └── services/
│       ├── supabase_config.dart       # Inicialização do Supabase
│       └── analytics_service.dart     # Provider do Firebase Analytics
│
└── features/
    ├── auth/                          # Autenticação e perfil do usuário
    │   ├── login_page.dart
    │   ├── register_page.dart
    │   ├── privacy_policy_page.dart
    │   └── providers/
    │       ├── auth_provider.dart     # authStateProvider + AuthController
    │       └── profile_provider.dart  # profileProvider + UserProfile model
    │
    ├── map/                           # Feature principal: mapa + radar de empresas
    │   ├── radar_page.dart            # Página do mapa (GoogleMap + bottom list)
    │   ├── models/company_model.dart
    │   ├── providers/                 # company/location/filter providers
    │   ├── services/                  # company_service.dart, tracking_service.dart
    │   ├── data/company_repository.dart
    │   └── presentation/              # radar_viewmodel, filter_modal, company_details_modal
    │
    ├── leads/                         # Busca textual de leads
    │
    └── company/                       # Cadastro de novas empresas
        ├── add_company_modal.dart     # Multi-step modal (3 passos)
        ├── hubspot_service.dart
        ├── registration_service.dart  # EmpresaAqui API + geocoding + Supabase upsert
        └── constants.dart
```

## Diagrama de providers

```mermaid
graph TD
    AUTH[authStateProvider<br/>StreamProvider&lt;AuthState&gt;]
    CTRL[authControllerProvider<br/>Provider&lt;AuthController&gt;]
    PROFILE[profileProvider<br/>FutureProvider&lt;UserProfile?&gt;]

    LOC[locationProvider<br/>FutureProvider&lt;Position&gt;]
    FILTERS[mapFiltersProvider<br/>NotifierProvider&lt;MapFilters&gt;]
    REPO[companyRepositoryProvider<br/>Provider&lt;ICompanyRepository&gt;]
    COMPANIES[companiesProvider<br/>FutureProvider&lt;List&lt;Company&gt;&gt;]

    RADAR_VM[radarViewModelProvider<br/>NotifierProvider&lt;RadarUiState&gt;]
    TRACKING[trackingServiceProvider<br/>Provider&lt;TrackingService&gt;]
    ANALYTICS[analyticsProvider<br/>Provider&lt;FirebaseAnalytics&gt;]

    SEARCH_Q[leadsSearchQueryProvider<br/>StateProvider&lt;LeadsSearchQuery&gt;]
    LEADS[leadsResultsProvider<br/>FutureProvider&lt;List&lt;Company&gt;?&gt;]

    HS_NOTES[hubspotNotesProvider.family<br/>FutureProvider&lt;List&lt;HubSpotNote&gt;&gt;]
    HS_CONTACTS[hubspotContactsProvider.family<br/>FutureProvider&lt;List&lt;HubSpotContact&gt;&gt;]

    LOC --> COMPANIES
    FILTERS --> COMPANIES
    REPO --> COMPANIES
    COMPANIES --> RADAR_VM
    FILTERS --> LEADS
    REPO --> LEADS
    SEARCH_Q --> LEADS
    PROFILE --> TRACKING
```

## Fluxo de navegação

```mermaid
flowchart TD
    BOOT[Boot / main.dart] --> AUTH_STATE{authStateProvider}
    AUTH_STATE -->|session == null| LOGIN[LoginPage]
    AUTH_STATE -->|session != null| NAV[MainNavigation]

    LOGIN -->|email + senha| SIGN_IN[AuthController.signIn]
    LOGIN -->|Google| GOOGLE[AuthController.signInWithGoogle]
    LOGIN -->|cadastro| REGISTER[RegisterPage]
    LOGIN -->|política de privacidade| PRIVACY[PrivacyPolicyPage]

    NAV -->|Tab 0| RADAR[RadarPage]
    NAV -->|Tab 1| LEADS[LeadsPage]
    NAV -->|Tab 2| PROFILE_TAB[Perfil + Logout]

    RADAR -->|tap marker| DETAILS[CompanyDetailsModal]
    RADAR -->|filtros| FILTER_MODAL[FilterModal]
    RADAR -->|+ empresa| ADD[AddCompanyModal]

    ADD -->|salvar| SUPABASE[(Supabase)]
    ADD -->|webhook| CRM[(CRM Webhook)]
```

## Banco de dados (Supabase)

| Tabela | Uso |
|---|---|
| `profiles` | Perfis de usuário (nome, departamento, nivel_acesso) |
| `central_data` | Empresas cadastradas (CNPJ, lat/lon, dados EmpresaAqui) |
| `tracking_equipe` | Posição atual de cada usuário (upsert por user_id) |
| `tracking_history` | Histórico de localizações (append-only) |

## Observabilidade

- **CI/CD**: GitHub Actions — `flutter analyze`, `dart format --set-exit-if-changed`, `flutter test` em todo push/PR.
- **Monitoramento**: Firebase Crashlytics (crash reports) + Firebase Analytics (eventos de navegação), inicializados em `main.dart` com captura de erros via `FlutterError.onError`, `PlatformDispatcher.instance.onError` e `runZonedGuarded`.

Documentação completa de arquitetura e padrões de código: [`CLAUDE.md`](https://github.com/danielfercope/rumo-app/blob/main/CLAUDE.md) no repositório.
