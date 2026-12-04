<a id="top"></a>

<div align="center">

# 📡 BeaconOps · VALLIER.FLUX

### Local API availability monitor · Monitor local de disponibilidade de API

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=Cadastra+um+endere%C3%A7o+e+monitora;Falha+repetida+abre+incidente;Sucesso+repetido+fecha;Indicadores+por+per%C3%ADodo+na+API" alt="Project Typing Banner" />

<p>
  <kbd>🧪 Projeto demonstrável em desenvolvimento</kbd>&nbsp;<kbd>🐍 Python 3.11+</kbd>&nbsp;<kbd>⚡ FastAPI</kbd>&nbsp;<kbd>📄 MIT License</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=py,fastapi,postgres,sqlite,docker,githubactions,git&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>

## 🇺🇸 English Documentation

> **Know when an endpoint stops answering, before a customer tells you.**

BeaconOps is a small FastAPI service that checks HTTP endpoints on a schedule. You register a monitor with name, URL, method, interval, timeout and expected status. Each check is stored, repeated failures open an incident, repeated successes close it, and a metrics route summarizes the period. SQLite is the default database.

> [!NOTE]
> A **demonstrable project still in development**, with no real client so far and no business metric.

<p align="center">
  <kbd><a href="#en-overview">🎯 Overview</a></kbd>
  <kbd><a href="#en-features">✨ Features</a></kbd>
  <kbd><a href="#en-architecture">🏗️ Architecture</a></kbd>
  <kbd><a href="#en-install">🚀 Install</a></kbd>
  <kbd><a href="#en-usage">💻 API</a></kbd>
  <kbd><a href="#en-security">🛡️ Security</a></kbd>
  <kbd><a href="#en-license">📄 License</a></kbd>
</p>

<a id="en-overview"></a>
### 🎯 Overview

<table>
<tr>
<td width="50%" valign="top">
<h4>Problem</h4>
<ul>
<li>An API goes down and nobody notices until a user complains.</li>
<li>Manual checks leave no history or incident trail.</li>
<li>Third-party uptime services require sending internal URLs out.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Who it is for</h4>
<ul>
<li>Teams that want a self-hosted availability check.</li>
<li>Developers who need check history and incident state.</li>
<li>Anyone who wants uptime ratios per period from their own data.</li>
</ul>
</td>
</tr>
</table>

<a id="en-key-features"></a>
### ✨ Key Features

<table>
<tr>
<td width="50%" valign="top">
<h4>Monitoring</h4>
<ul>
<li>CRUD for monitors via REST, protected by an <code>X-API-Key</code> header.</li>
<li>APScheduler runs each monitor on its own interval.</li>
<li>Manual check endpoint for on-demand verification.</li>
<li>Expected status and optional response-content and latency checks.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Incidents & metrics</h4>
<ul>
<li>Incident opened after <code>FAILURE_THRESHOLD</code> failures and closed after <code>RECOVERY_THRESHOLD</code> successes.</li>
<li>Optional webhook notification.</li>
<li>Metrics route with total, successful and failed checks, uptime and downtime ratios.</li>
<li>Check history per monitor.</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>Storage & deploy</h4>
<ul>
<li>SQLite by default; PostgreSQL when <code>BEACONOPS_DATABASE_URL</code> points to it.</li>
<li>No Redis, Celery or queue.</li>
<li><code>Dockerfile</code> and <code>docker-compose.yml</code> included.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Safety controls</h4>
<ul>
<li>Private networks blocked by default (<code>ALLOW_PRIVATE_TARGETS=false</code>).</li>
<li>Allowed ports limited (default <code>80,443</code>).</li>
<li>Redirect following is capped.</li>
</ul>
</td>
</tr>
</table>

<a id="en-technology-stack"></a>
### 🧰 Technology Stack

| Layer | Technology |
| --- | --- |
| Runtime | Python 3.11+ |
| API | FastAPI, uvicorn |
| Validation | pydantic |
| Scheduling | APScheduler |
| HTTP client | httpx |
| Database | SQLAlchemy, SQLite, PostgreSQL |
| Container | Docker |
| Quality | pytest, ruff, mypy (strict) |

<a id="en-architecture-flows"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart LR
    C[Client with X-API-Key] --> A[FastAPI routes]
    A --> MS[Monitor service]
    MS --> DB[(SQLite / PostgreSQL)]
    S[APScheduler] --> MC[Monitor core]
    MC --> H[httpx check]
    H --> DB
    MC --> ID[Incident identifier]
    ID --> DB
    ID -. optional .-> W[Webhook]
    A --> ME[Metrics endpoint]
    ME --> DB
```

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Failing: check failed
    Failing --> Failing: failures below threshold
    Failing --> Incident: failure threshold reached
    Incident --> Incident: still failing
    Incident --> Recovering: success
    Recovering --> Healthy: recovery threshold reached
    Recovering --> Incident: failure again
```

<a id="en-prerequisites-installation-configuration"></a>
### 🚀 Prerequisites, Installation & Configuration

<details>
<summary><strong>Installation</strong></summary>

```bash
git clone https://github.com/YohanVallier/BeaconOps.git
cd BeaconOps
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Put the generated value in `BEACONOPS_ADMIN_API_KEY` inside `.env`.
</details>

<details>
<summary><strong>Main configuration variables</strong></summary>

| Variable | Purpose |
| --- | --- |
| `BEACONOPS_ADMIN_API_KEY` | Key required by admin routes (`X-API-Key`) |
| `BEACONOPS_DATABASE_URL` | Database connection (SQLite by default) |
| `BEACONOPS_FAILURE_THRESHOLD` | Failures to open an incident (default `3`) |
| `BEACONOPS_RECOVERY_THRESHOLD` | Successes to close it (default `2`) |
| `BEACONOPS_DEFAULT_CHECK_INTERVAL_SECONDS` | Default interval (default `60`) |
| `BEACONOPS_ALLOW_PRIVATE_TARGETS` | Allow private networks (default `false`) |
| `BEACONOPS_ALLOWED_PORTS` | Allowed ports (default `80,443`) |
| `BEACONOPS_NOTIFICATIONS_ENABLED` / `BEACONOPS_DEFAULT_WEBHOOK_URL` | Webhook notifications |

Full list in `.env.example` and `src/beaconops/config/settings.py`.
</details>

<a id="en-usage-commands-examples"></a>
### 💻 Usage, Commands & Examples

```bash
uvicorn beaconops.api.routes:app --host 0.0.0.0 --port 8000
```

Interactive docs: `http://localhost:8000/docs`.

<details>
<summary><strong>Routes</strong></summary>

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Application health |
| `POST` | `/monitors` | Create monitor |
| `GET` | `/monitors` | List monitors |
| `GET` | `/monitors/{id}` | One monitor |
| `PATCH` | `/monitors/{id}` | Update |
| `DELETE` | `/monitors/{id}` | Remove |
| `POST` | `/monitors/{id}/check` | Manual check |
| `GET` | `/monitors/{id}/checks` | Check history |
| `GET` | `/incidents` | List incidents |
| `GET` | `/incidents/{id}` | One incident |
| `GET` | `/monitors/{id}/metrics` | Period metrics |
</details>

<details>
<summary><strong>Create a monitor with cURL</strong></summary>

```bash
curl -X POST http://localhost:8000/monitors \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $BEACONOPS_ADMIN_API_KEY" \
  -d '{
    "name": "Example",
    "url": "https://example.com",
    "method": "GET",
    "interval_seconds": 60,
    "timeout_seconds": 5,
    "expected_status": 200,
    "latency_threshold_ms": 800,
    "active": true
  }'
```
</details>

<details>
<summary><strong>Docker</strong></summary>

```bash
docker compose build
docker compose up -d
docker compose logs -f beaconops
```
</details>

<details>
<summary><strong>Tests</strong></summary>

```bash
pytest -v
```
</details>

<a id="en-security-limitations"></a>
### 🛡️ Security & Limitations

<table>
<tr>
<td width="50%" valign="top">
<h4>Security</h4>
<ul>
<li>Admin routes require the API key header.</li>
<li>Private targets and unusual ports are blocked by default.</li>
<li>Redirects are capped to reduce SSRF abuse.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitations</h4>
<ul>
<li>SSRF protection reduces risk but does not cover every case (DNS rebinding, bad proxy).</li>
<li>Incident and monitor state live in one database; no clustering or queue.</li>
<li>No dashboard UI; the surface is the REST API and its docs.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Demonstrable project in development, no real client so far, no business metric.

> [!TIP]
> Keep `BEACONOPS_ALLOW_PRIVATE_TARGETS=false` and restrict ports when exposing the service.

<a id="en-roadmap"></a>
### 🗺️ Roadmap

<table>
<tr>
<td width="33%" valign="top"><h4>Next</h4><ul><li>Docker hardening notes</li><li>More notification channels</li></ul></td>
<td width="33%" valign="top"><h4>Later</h4><ul><li>Retention policy for checks</li><li>Grouped monitors</li></ul></td>
<td width="33%" valign="top"><h4>Open</h4><ul><li>PostgreSQL migration guide</li></ul></td>
</tr>
</table>

<a id="en-license"></a>
### 📄 License

MIT — see [`LICENSE`](LICENSE). History in `CHANGELOG.md`; review notes in `AUDIT_REPORT.md`.

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)</p>

---

<a id="portugues"></a>

## 🇧🇷 Documentação em Português

> **Saiba quando um endpoint para de responder, antes do cliente reclamar.**

O BeaconOps é um serviço FastAPI pequeno que checa endereços HTTP por agendamento. Você cadastra um monitor com nome, URL, método, intervalo, timeout e status esperado. Cada checagem fica gravada, falhas repetidas abrem um incidente, sucessos repetidos fecham, e uma rota de indicadores resume o período. O banco padrão é SQLite.

> [!NOTE]
> **Projeto demonstrável em desenvolvimento**, sem cliente real até o momento e sem métrica de negócio.

<p align="center">
  <kbd><a href="#pt-overview">🎯 Visão Geral</a></kbd>
  <kbd><a href="#pt-features">✨ Funcionalidades</a></kbd>
  <kbd><a href="#pt-architecture">🏗️ Arquitetura</a></kbd>
  <kbd><a href="#pt-install">🚀 Instalação</a></kbd>
  <kbd><a href="#pt-usage">💻 API</a></kbd>
  <kbd><a href="#pt-security">🛡️ Segurança</a></kbd>
  <kbd><a href="#pt-license">📄 Licença</a></kbd>
</p>

<a id="pt-visão-geral"></a>
### 🎯 Visão Geral

<table>
<tr>
<td width="50%" valign="top">
<h4>Problema</h4>
<ul>
<li>A API cai e ninguém percebe até o usuário reclamar.</li>
<li>Checagem manual não deixa histórico nem trilha de incidente.</li>
<li>Serviço de terceiro exige enviar URL interna para fora.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Para quem é</h4>
<ul>
<li>Time que quer checagem de disponibilidade hospedada por conta própria.</li>
<li>Quem precisa de histórico de checagem e estado de incidente.</li>
<li>Quem quer razão de disponibilidade por período a partir dos próprios dados.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-principais-funcionalidades"></a>
### ✨ Principais Funcionalidades

<table>
<tr>
<td width="50%" valign="top">
<h4>Monitoramento</h4>
<ul>
<li>CRUD de monitor em REST, protegido por header <code>X-API-Key</code>.</li>
<li>APScheduler executa cada monitor no intervalo próprio.</li>
<li>Rota de checagem manual sob demanda.</li>
<li>Status esperado e checagem opcional de conteúdo e latência.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Incidentes e indicadores</h4>
<ul>
<li>Incidente aberto após <code>FAILURE_THRESHOLD</code> falhas e fechado após <code>RECOVERY_THRESHOLD</code> sucessos.</li>
<li>Notificação por webhook opcional.</li>
<li>Indicadores com total, sucesso e falha, razão de disponibilidade e de indisponibilidade.</li>
<li>Histórico de checagem por monitor.</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>Banco e deploy</h4>
<ul>
<li>SQLite por padrão; PostgreSQL quando <code>BEACONOPS_DATABASE_URL</code> aponta para ele.</li>
<li>Sem Redis, Celery ou fila.</li>
<li><code>Dockerfile</code> e <code>docker-compose.yml</code> incluídos.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Controles de segurança</h4>
<ul>
<li>Rede privada bloqueada por padrão (<code>ALLOW_PRIVATE_TARGETS=false</code>).</li>
<li>Portas permitidas limitadas (padrão <code>80,443</code>).</li>
<li>Redirecionamento limitado.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-stack-tecnológica"></a>
### 🧰 Stack Tecnológica

| Camada | Tecnologia |
| --- | --- |
| Runtime | Python 3.11+ |
| API | FastAPI, uvicorn |
| Validação | pydantic |
| Agendamento | APScheduler |
| Cliente HTTP | httpx |
| Banco | SQLAlchemy, SQLite, PostgreSQL |
| Container | Docker |
| Qualidade | pytest, ruff, mypy (estrito) |

<a id="pt-arquitetura-e-fluxos"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart LR
    C[Cliente com X-API-Key] --> A[Rotas FastAPI]
    A --> MS[Serviço de monitor]
    MS --> DB[(SQLite / PostgreSQL)]
    S[APScheduler] --> MC[Núcleo do monitor]
    MC --> H[Checagem httpx]
    H --> DB
    MC --> ID[Identificador de incidente]
    ID --> DB
    ID -. opcional .-> W[Webhook]
    A --> ME[Rota de indicadores]
    ME --> DB
```

```mermaid
stateDiagram-v2
    [*] --> Saudavel
    Saudavel --> Falhando: checagem falhou
    Falhando --> Falhando: falhas abaixo do limite
    Falhando --> Incidente: limite de falha atingido
    Incidente --> Incidente: continua falhando
    Incidente --> Recuperando: sucesso
    Recuperando --> Saudavel: limite de recuperação atingido
    Recuperando --> Incidente: falhou de novo
```

<a id="pt-pré-requisitos-instalação-e-configuração"></a>
### 🚀 Pré-requisitos, Instalação e Configuração

<details>
<summary><strong>Instalação</strong></summary>

```bash
git clone https://github.com/YohanVallier/BeaconOps.git
cd BeaconOps
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
cp .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Coloque o valor gerado em `BEACONOPS_ADMIN_API_KEY` dentro do `.env`.
</details>

<details>
<summary><strong>Principais variáveis de configuração</strong></summary>

| Variável | Para que serve |
| --- | --- |
| `BEACONOPS_ADMIN_API_KEY` | Chave exigida pelas rotas administrativas (`X-API-Key`) |
| `BEACONOPS_DATABASE_URL` | Conexão do banco (SQLite por padrão) |
| `BEACONOPS_FAILURE_THRESHOLD` | Falhas para abrir incidente (padrão `3`) |
| `BEACONOPS_RECOVERY_THRESHOLD` | Sucessos para fechar (padrão `2`) |
| `BEACONOPS_DEFAULT_CHECK_INTERVAL_SECONDS` | Intervalo padrão (padrão `60`) |
| `BEACONOPS_ALLOW_PRIVATE_TARGETS` | Permitir rede privada (padrão `false`) |
| `BEACONOPS_ALLOWED_PORTS` | Portas permitidas (padrão `80,443`) |
| `BEACONOPS_NOTIFICATIONS_ENABLED` / `BEACONOPS_DEFAULT_WEBHOOK_URL` | Notificação por webhook |

Lista completa no `.env.example` e em `src/beaconops/config/settings.py`.
</details>

<a id="pt-uso-comandos-e-exemplos"></a>
### 💻 Uso, Comandos e Exemplos

```bash
uvicorn beaconops.api.routes:app --host 0.0.0.0 --port 8000
```

Documentação interativa: `http://localhost:8000/docs`.

<details>
<summary><strong>Rotas</strong></summary>

| Método | Rota | Função |
| --- | --- | --- |
| `GET` | `/health` | Saúde da aplicação |
| `POST` | `/monitors` | Cria monitor |
| `GET` | `/monitors` | Lista |
| `GET` | `/monitors/{id}` | Um monitor |
| `PATCH` | `/monitors/{id}` | Atualiza |
| `DELETE` | `/monitors/{id}` | Remove |
| `POST` | `/monitors/{id}/check` | Checagem manual |
| `GET` | `/monitors/{id}/checks` | Histórico |
| `GET` | `/incidents` | Incidentes |
| `GET` | `/incidents/{id}` | Um incidente |
| `GET` | `/monitors/{id}/metrics` | Indicadores do período |
</details>

<details>
<summary><strong>Criar um monitor com cURL</strong></summary>

```bash
curl -X POST http://localhost:8000/monitors \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $BEACONOPS_ADMIN_API_KEY" \
  -d '{
    "name": "Exemplo",
    "url": "https://example.com",
    "method": "GET",
    "interval_seconds": 60,
    "timeout_seconds": 5,
    "expected_status": 200,
    "latency_threshold_ms": 800,
    "active": true
  }'
```
</details>

<details>
<summary><strong>Docker</strong></summary>

```bash
docker compose build
docker compose up -d
docker compose logs -f beaconops
```
</details>

<details>
<summary><strong>Testes</strong></summary>

```bash
pytest -v
```
</details>

<a id="pt-segurança-e-limitações"></a>
### 🛡️ Segurança e Limitações

<table>
<tr>
<td width="50%" valign="top">
<h4>Segurança</h4>
<ul>
<li>Rotas administrativas exigem o header de chave.</li>
<li>Alvo privado e porta incomum são bloqueados por padrão.</li>
<li>Redirecionamento limitado para reduzir abuso de SSRF.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitações</h4>
<ul>
<li>A proteção contra SSRF reduz risco, mas não cobre todo caso (DNS rebinding, proxy mal configurado).</li>
<li>Monitor e incidente ficam em um banco; sem cluster ou fila.</li>
<li>Sem interface visual; a superfície é a API REST e a documentação dela.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Projeto demonstrável em desenvolvimento, sem cliente real até o momento, sem métrica de negócio.

> [!TIP]
> Mantenha `BEACONOPS_ALLOW_PRIVATE_TARGETS=false` e restrinja as portas ao expor o serviço.

<a id="pt-roadmap"></a>
### 🗺️ Roadmap

<table>
<tr>
<td width="33%" valign="top"><h4>A seguir</h4><ul><li>Notas de endurecimento do Docker</li><li>Mais canais de notificação</li></ul></td>
<td width="33%" valign="top"><h4>Depois</h4><ul><li>Política de retenção de checagem</li><li>Monitor agrupado</li></ul></td>
<td width="33%" valign="top"><h4>Aberto</h4><ul><li>Guia de migração para PostgreSQL</li></ul></td>
</tr>
</table>

<a id="pt-licença"></a>
### 📄 Licença

MIT — veja [`LICENSE`](LICENSE). Histórico em `CHANGELOG.md`; notas de revisão em `AUDIT_REPORT.md`.

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)</p>
