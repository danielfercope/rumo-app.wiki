# RUMO — Wiki

Prospecção inteligente e dinâmica baseada em geolocalização para equipes de vendas externas (Field Sales).

## Páginas

- [Requisitos Funcionais](Requisitos-Funcionais)
- [Casos de Uso e Fluxos de Uso](Casos-de-Uso)
- [Arquitetura](Arquitetura)
- [Deploy e Instalação](Deploy)
- [Política de Privacidade](https://github.com/danielfercope/rumo-app/blob/main/POLITICA_DE_PRIVACIDADE.md)

## Stack

| Camada | Tecnologia |
|---|---|
| UI | Flutter + Cupertino Widgets |
| State management | Riverpod 2 (Notifier + FutureProvider) |
| Backend | Supabase (Auth + PostgreSQL + RPC) |
| Mapa | Google Maps Flutter |
| CRM | HubSpot API v3 |
| API externa | EmpresaAqui (dados de CNPJ) |
| Observabilidade | Firebase Crashlytics + Analytics |
| CI/CD | GitHub Actions |
| Deploy | Docker + nginx (Web) / Firebase App Distribution (Android) |
