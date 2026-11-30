# RUMO — Wiki

> **Prospecção inteligente baseada em geolocalização para equipes de vendas externas (Field Sales).**

O RUMO junta a carteira do CRM da organização, a localização do executivo e dados públicos das empresas numa só tela, e responde **quem visitar, por que e como abordar**. O executivo vê clientes e leads no mapa, coloridos pela prioridade calculada a partir da carteira da própria organização. Nos detalhes de cada empresa, encontra a provável **oportunidade de recuperação tributária** e registra notas e contatos direto no HubSpot.

- **Site:** <https://rumo-app.duckdns.org>
- **APK Android:** <https://rumo-app.duckdns.org/download/rumo.apk>
- **Repositório:** <https://github.com/danielfercope/rumo-app>

## Páginas

| Página | Conteúdo |
|---|---|
| [Requisitos Funcionais](Requisitos-Funcionais) | O que o app faz (RF01–RF51) e os requisitos não funcionais |
| [Casos de Uso](Casos-de-Uso) | Atores, user stories e os fluxos de uso completos |
| [Navegação](Navegacao) | Mapa de telas, abas e modais |
| [Arquitetura](Arquitetura) | App MVVM, backend, banco, isolamento entre organizações e observabilidade |
| [Deploy e Instalação](Deploy) | Como instalar e avaliar, produção na AWS, rodar localmente e CI/CD |
| [Política de Privacidade](https://github.com/danielfercope/rumo-app/blob/main/POLITICA_DE_PRIVACIDADE.md) | Dados coletados, rastreamento e consentimento |

## Stack

| Camada | Tecnologia |
|---|---|
| App | Flutter (Android, iOS e Web) + Cupertino, MVVM com Riverpod 2 |
| Autenticação | Firebase Auth (e-mail/senha e Google) |
| Backend | Python + FastAPI, PostgREST, PostgreSQL 16 + PostGIS, Caddy |
| Mapa | Google Maps, com fallback para OpenStreetMap |
| CRM | HubSpot, conectado por organização |
| Dados públicos | BrasilAPI / Minha Receita, Compras.gov.br, IBGE, Comex Stat, Google Places |
| Infraestrutura | AWS (EC2, EBS, S3, Secrets Manager, SSM, CloudWatch), via CloudFormation |
| Qualidade | GitHub Actions + SonarCloud |
| Observabilidade | Firebase Crashlytics e Analytics, CloudWatch Logs |

A documentação técnica completa está no [README](https://github.com/danielfercope/rumo-app/blob/main/README.md). Os arquivos `docs/` do repositório são a fonte das páginas de requisitos, casos de uso e navegação.
