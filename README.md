<a id="top"></a>
<div align="center">

# 🚨 BeaconOps
### HTTP Uptime Monitor · Monitor de disponibilidade HTTP

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=Monitor+HTTP+checks+in+one+place;Create+incidents+when+services+fail;Webhook+alerts+and+metrics;Local+first+and+easy+to+run" alt="Project Typing Banner" />

<p>
  <kbd>🐍 Python 3.11+</kbd>&nbsp;
  <kbd>🛰️ HTTP monitoring</kbd>&nbsp;
  <kbd>🔐 API-key protected admin routes</kbd>&nbsp;
  <kbd>📄 MIT License</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,sqlalchemy,sqlite,docker,git,github&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>
## 🇺🇸 English Documentation

> **A small uptime service with scheduled checks, incidents, and webhook notifications.**

`BeaconOps` is a local HTTP monitor built with FastAPI. It stores monitor definitions, runs checks on a schedule, opens incidents after repeated failures, closes them after recovery, and exposes metrics for the selected period.

<p align="center">
  <a href="#en-overview">Overview</a> ·
  <a href="#en-features">Features</a> ·
  <a href="#en-stack">Stack</a> ·
  <a href="#en-architecture">Architecture</a> ·
  <a href="#en-setup">Setup</a> ·
  <a href="#en-usage">Usage</a> ·
  <a href="#en-testing">Testing</a> ·
  <a href="#en-security">Security</a> ·
  <a href="#en-license">License</a>
</p>

<a id="en-overview"></a>
### 🎯 Overview

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>What it solves</h4>
      <ul>
        <li>Checks whether an HTTP endpoint is reachable and returns the expected status.</li>
        <li>Records checks so the operator can inspect history and incidents later.</li>
        <li>Keeps the app simple enough to run locally or inside Docker.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Who it's for</h4>
      <ul>
        <li>People who want a lightweight uptime monitor without a queue or a separate worker service.</li>
        <li>Teams that need webhook alerts and a small admin API for monitors.</li>
        <li>Operators who prefer a local-first service with explicit SSRF guards.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-features"></a>
### ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Monitoring behavior</h4>
      <ul>
        <li>CRUD endpoints for monitors, checks, incidents, and metrics.</li>
        <li>APScheduler runs checks on the configured interval.</li>
        <li>Repeated failures open incidents; recovery successes close them.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Platform behavior</h4>
      <ul>
        <li>Webhook notifications can be enabled per monitor or globally.</li>
        <li>SQLite is the default database and PostgreSQL is supported when configured.</li>
        <li>Private-network, port, and redirect guards reduce SSRF risk.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-stack"></a>
### 🧰 Technology Stack

| Area | What is used |
| --- | --- |
| API | FastAPI, pydantic |
| Scheduler | APScheduler |
| HTTP client | httpx |
| Persistence | SQLAlchemy, SQLite, optional PostgreSQL |
| Runtime | Python 3.11+ |
| Delivery | Docker and Docker Compose |
| Quality | pytest |

<a id="en-architecture"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart LR
  A[Admin client] --> B[FastAPI routes]
  B --> C[Monitor core]
  C --> D[httpx checks]
  C --> E[Incident rules]
  E --> F[(Database)]
  C --> G[Webhook notifications]
  H[APScheduler] --> C
  B --> F
```

<a id="en-setup"></a>
### 🚀 Prerequisites, Installation & Configuration

> [!IMPORTANT]
> Keep `BEACONOPS_ALLOW_PRIVATE_TARGETS=false` unless you fully understand the SSRF risk. The defaults in `.env.example` are intentionally conservative.

<details>
<summary><strong>Local setup</strong></summary>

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

Put the generated value into `BEACONOPS_ADMIN_API_KEY`.

```bash
uvicorn beaconops.api.routes:app --host 0.0.0.0 --port 8000
```

The interactive docs are available at `http://localhost:8000/docs`.

</details>

<details>
<summary><strong>Important environment variables</strong></summary>

| Variable | Purpose |
| --- | --- |
| `BEACONOPS_ADMIN_API_KEY` | Required for administrative endpoints via `X-API-Key`. |
| `BEACONOPS_DATABASE_URL` | SQLAlchemy database URL. SQLite is the local default. |
| `BEACONOPS_FAILURE_THRESHOLD` | Number of consecutive failures required to open an incident. |
| `BEACONOPS_RECOVERY_THRESHOLD` | Number of consecutive successes required to close an incident. |
| `BEACONOPS_ALLOW_PRIVATE_TARGETS` | Enables private or reserved targets when set to `true`. |
| `BEACONOPS_ALLOWED_PORTS` | Comma-separated list of allowed ports, such as `80,443`. |

</details>

<a id="en-usage"></a>
### 💻 Usage, Commands & Examples

```bash
docker compose build
docker compose up -d
docker compose logs -f beaconops
pytest -v
```

<details>
<summary><strong>Core routes</strong></summary>

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Application health |
| `POST` | `/monitors` | Create a monitor |
| `GET` | `/monitors` | List monitors |
| `GET` | `/monitors/{id}` | Read one monitor |
| `PATCH` | `/monitors/{id}` | Update a monitor |
| `DELETE` | `/monitors/{id}` | Delete a monitor |
| `POST` | `/monitors/{id}/check` | Run a manual check |
| `GET` | `/monitors/{id}/checks` | Check history |
| `GET` | `/incidents` | List incidents |
| `GET` | `/incidents/{id}` | Read one incident |
| `GET` | `/monitors/{id}/metrics` | Period metrics |

</details>

Example request:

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

<a id="en-testing"></a>
### 🧪 Testing & Quality

`pytest -v` is the main test command. The repository also ships Docker files for local validation and a dedicated test suite under `tests/`.

<a id="en-security"></a>
### 🛡️ Security & Limitations

> [!WARNING]
> The SSRF protections are deliberate but not magical. The monitor blocks private networks, limits allowed ports, and caps redirects, but a misconfigured proxy or a DNS rebinding scenario can still create risk.

- The scheduler runs inside the application process; there is no Redis or Celery worker in this repository.
- The monitor checks HTTP reachability and status codes, not business transactions inside the target system.
- The repository keeps the service local-first and simple to deploy, but it is not a complete enterprise observability stack.

<a id="en-license"></a>
### 📄 License

MIT License (`LICENSE`).

[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)

---

<a id="portugues"></a>
## 🇧🇷 Documentação em Português

> **Um serviço pequeno de disponibilidade com checagens agendadas, incidentes e notificações por webhook.**

`BeaconOps` é um monitor HTTP local feito com FastAPI. Ele salva definições de monitores, executa checagens em agenda, abre incidentes após falhas repetidas, fecha após recuperação e expõe indicadores do período escolhido.

<p align="center">
  <a href="#pt-visao-geral">Visão Geral</a> ·
  <a href="#pt-funcionalidades">Funcionalidades</a> ·
  <a href="#pt-stack">Stack</a> ·
  <a href="#pt-arquitetura">Arquitetura</a> ·
  <a href="#pt-configuracao">Pré-requisitos e Configuração</a> ·
  <a href="#pt-uso">Uso</a> ·
  <a href="#pt-testes">Testes</a> ·
  <a href="#pt-seguranca">Segurança</a> ·
  <a href="#pt-licenca">Licença</a>
</p>

<a id="pt-visao-geral"></a>
### 🎯 Visão Geral

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>O que resolve</h4>
      <ul>
        <li>Verifica se um endpoint HTTP responde e devolve o status esperado.</li>
        <li>Registra as checagens para consulta posterior de histórico e incidentes.</li>
        <li>Mantém a aplicação simples o bastante para rodar localmente ou em Docker.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Para quem é</h4>
      <ul>
        <li>Pessoas que querem um monitor de disponibilidade leve, sem fila e sem worker separado.</li>
        <li>Times que precisam de alertas por webhook e de uma API administrativa curta.</li>
        <li>Operadores que preferem um serviço local-first com guardas explícitos contra SSRF.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-funcionalidades"></a>
### ✨ Principais Funcionalidades

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Comportamento de monitoramento</h4>
      <ul>
        <li>Endpoints de CRUD para monitores, checagens, incidentes e métricas.</li>
        <li>APScheduler executa as checagens no intervalo configurado.</li>
        <li>Falhas repetidas abrem incidentes; sucessos de recuperação fecham o incidente.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Comportamento da plataforma</h4>
      <ul>
        <li>Notificações por webhook podem ser habilitadas por monitor ou globalmente.</li>
        <li>SQLite é o banco padrão e PostgreSQL é suportado quando configurado.</li>
        <li>As guardas de rede privada, porta e redirecionamento reduzem o risco de SSRF.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-stack"></a>
### 🧰 Stack Tecnológica

| Área | O que é usado |
| --- | --- |
| API | FastAPI, pydantic |
| Agendamento | APScheduler |
| Cliente HTTP | httpx |
| Persistência | SQLAlchemy, SQLite, PostgreSQL opcional |
| Runtime | Python 3.11+ |
| Entrega | Docker e Docker Compose |
| Qualidade | pytest |

<a id="pt-arquitetura"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart LR
  A[Cliente administrativo] --> B[Rotas FastAPI]
  B --> C[Nucleo de monitoramento]
  C --> D[Checagens com httpx]
  C --> E[Regras de incidentes]
  E --> F[(Banco de dados)]
  C --> G[Notificacoes por webhook]
  H[APScheduler] --> C
  B --> F
```

<a id="pt-configuracao"></a>
### 🚀 Pré-requisitos, Instalação & Configuração

> [!IMPORTANT]
> Mantenha `BEACONOPS_ALLOW_PRIVATE_TARGETS=false` a menos que você entenda completamente o risco de SSRF. Os padrões em `.env.example` são propositalmente conservadores.

<details>
<summary><strong>Configuração local</strong></summary>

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

Coloque o valor gerado em `BEACONOPS_ADMIN_API_KEY`.

```bash
uvicorn beaconops.api.routes:app --host 0.0.0.0 --port 8000
```

A documentação interativa fica em `http://localhost:8000/docs`.

</details>

<details>
<summary><strong>Variáveis de ambiente mais importantes</strong></summary>

| Variável | Finalidade |
| --- | --- |
| `BEACONOPS_ADMIN_API_KEY` | Exigida nas rotas administrativas via `X-API-Key`. |
| `BEACONOPS_DATABASE_URL` | URL do banco para SQLAlchemy. SQLite é o padrão local. |
| `BEACONOPS_FAILURE_THRESHOLD` | Número de falhas consecutivas para abrir um incidente. |
| `BEACONOPS_RECOVERY_THRESHOLD` | Número de sucessos consecutivos para fechar um incidente. |
| `BEACONOPS_ALLOW_PRIVATE_TARGETS` | Permite destinos privados ou reservados quando está `true`. |
| `BEACONOPS_ALLOWED_PORTS` | Lista separada por vírgula com portas permitidas, como `80,443`. |

</details>

<a id="pt-uso"></a>
### 💻 Uso, Comandos & Exemplos

```bash
docker compose build
docker compose up -d
docker compose logs -f beaconops
pytest -v
```

<details>
<summary><strong>Rotas principais</strong></summary>

| Método | Rota | Finalidade |
| --- | --- | --- |
| `GET` | `/health` | Saúde da aplicação |
| `POST` | `/monitors` | Criar monitor |
| `GET` | `/monitors` | Listar monitores |
| `GET` | `/monitors/{id}` | Ler um monitor |
| `PATCH` | `/monitors/{id}` | Atualizar monitor |
| `DELETE` | `/monitors/{id}` | Excluir monitor |
| `POST` | `/monitors/{id}/check` | Executar checagem manual |
| `GET` | `/monitors/{id}/checks` | Histórico de checagens |
| `GET` | `/incidents` | Listar incidentes |
| `GET` | `/incidents/{id}` | Ler um incidente |
| `GET` | `/monitors/{id}/metrics` | Métricas do período |

</details>

Exemplo de requisição:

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

<a id="pt-testes"></a>
### 🧪 Testes e Qualidade

`pytest -v` é o comando principal de testes. O repositório também inclui arquivos Docker para validação local e uma suíte dedicada em `tests/`.

<a id="pt-seguranca"></a>
### 🛡️ Segurança & Limitações

> [!WARNING]
> As proteções contra SSRF são intencionais, mas não mágicas. O monitor bloqueia redes privadas, limita portas permitidas e restringe redirecionamentos, mas um proxy mal configurado ou um cenário de DNS rebinding ainda pode gerar risco.

- O agendador roda dentro do próprio processo; não há Redis nem Celery neste repositório.
- O monitor verifica alcançabilidade HTTP e código de status, não transações de negócio dentro do sistema alvo.
- O projeto é local-first e simples de implantar, mas não é uma stack completa de observabilidade corporativa.

<a id="pt-licenca"></a>
### 📄 Licença

Licença MIT (`LICENSE`).

[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)
