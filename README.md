# BeaconOps

API local que verifica, de tempos em tempos, se um endereço HTTP responde — e avisa quando deixa de responder.

Aplicação pequena de backend para acompanhar se um site, uma API ou um serviço interno está no ar, com histórico, incidente automático e indicadores por período.

## O que já funciona hoje

- Cadastro de monitor com nome, URL, método, intervalo, timeout e status esperado.
- Agendador (APScheduler) que dispara as checagens sozinho; cada resultado fica gravado.
- Várias falhas seguidas abrem um incidente; alguns sucessos seguidos fecham.
- Aviso por webhook, quando a URL de webhook está configurada.
- Rota de indicadores calculados a partir do que foi gravado no período.
- Banco SQLite por padrão; PostgreSQL se `BEACONOPS_DATABASE_URL` apontar para ele e o driver existir.
- Proteção contra alcançar rede privada, limite de porta e de redirecionamento.
- Empacotamento em Docker e suíte de testes com pytest.

## Stack

Python, FastAPI, pydantic, APScheduler, httpx, SQLAlchemy, Docker e pytest.

## Como rodar

Python 3.11 ou mais novo. Docker é opcional.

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

Coloque o valor gerado em `BEACONOPS_ADMIN_API_KEY` no `.env`. As rotas administrativas exigem o header `X-API-Key` com essa chave.

```bash
uvicorn beaconops.api.routes:app --host 0.0.0.0 --port 8000
```

Documentação interativa em `http://localhost:8000/docs`. Com Docker:

```bash
docker compose build
docker compose up -d
docker compose logs -f beaconops
```

Testes: `pytest -v`.

### Rotas

| Método | Rota | Função |
| --- | --- | --- |
| `GET` | `/health` | Saúde da aplicação |
| `POST` | `/monitors` | Cria monitor |
| `GET` | `/monitors` | Lista monitores |
| `GET` | `/monitors/{id}` | Um monitor |
| `PATCH` | `/monitors/{id}` | Atualiza |
| `DELETE` | `/monitors/{id}` | Remove |
| `POST` | `/monitors/{id}/check` | Checagem manual |
| `GET` | `/monitors/{id}/checks` | Histórico de checagens |
| `GET` | `/incidents` | Incidentes |
| `GET` | `/incidents/{id}` | Um incidente |
| `GET` | `/monitors/{id}/metrics` | Indicadores do período |

Exemplo:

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

Variáveis que importam no começo: `BEACONOPS_ADMIN_API_KEY`, `BEACONOPS_DATABASE_URL`, `BEACONOPS_FAILURE_THRESHOLD` (padrão 3), `BEACONOPS_RECOVERY_THRESHOLD` (padrão 2), `BEACONOPS_ALLOW_PRIVATE_TARGETS` (padrão `false`), `BEACONOPS_ALLOWED_PORTS` (padrão `80,443`). A lista completa está em `.env.example` e em `src/beaconops/config/settings.py`.

## Como isso se aplica ao seu caso

| Se o seu caso é | O que usar |
| --- | --- |
| Saber que o site saiu do ar antes do cliente reclamar | Monitor com intervalo curto e webhook apontando para o seu canal |
| Acompanhar a latência de uma API parceira | `latency_threshold_ms` e a rota de indicadores |
| Registrar indisponibilidade por período | Histórico de checagens e incidentes com abertura e fechamento |

O código já traz contrato de API, autenticação por chave, agendamento e persistência. Ligar ao seu ambiente é configuração e escopo, não reescrita.

## Limites e estado atual

- Projeto demonstrável em desenvolvimento, sem cliente real até o momento.
- Sem métrica de negócio para citar; não há uso em produção de empresa.
- Não há Redis, Celery nem fila: o agendador roda dentro do processo.
- Só verifica resposta HTTP; não faz teste de transação de negócio nem acesso a banco.
- **Cuidado ao apontar o monitor:** o programa barra rede privada, limita porta e segue poucos redirecionamentos para reduzir risco de SSRF. Não cobre tudo — DNS rebinding e proxy mal configurado continuam possíveis. Deixe `BEACONOPS_ALLOW_PRIVATE_TARGETS=false`, restrinja as portas e não cadastre URL em que você não confia.

## Contato

- E-mail: yohanvallier01@gmail.com
- LinkedIn: https://www.linkedin.com/in/yohan-vallier-895a342b7
- Site: https://yohanvallier.github.io/VALLIERFLUX/

Licença: MIT (`LICENSE`).
