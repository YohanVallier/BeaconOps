# BeaconOps

API local que verifica, de tempos em tempos, se um endereço HTTP responde.

**Status:** em desenvolvimento, para eu aprender.  
**Quem faz:** Yohan Vallier, desenvolvedor full stack iniciante (front-end e back-end). O código foi escrito com o Cursor.  
**Cliente:** nenhum. Ninguém usa isto em produção. É exploração: fica nas bordas do full stack, enquanto minhas frentes principais do momento são planilha e automação Python do dia a dia.

## O que o código faz

Com a aplicação ligada, dá para cadastrar um monitor (nome, URL, método, intervalo, timeout, status esperado). Um agendador (APScheduler) dispara as checagens. Cada resultado fica gravado. Depois de várias falhas seguidas, abre um incidente. Depois de alguns sucessos, fecha. Se houver URL de webhook, o programa tenta avisar. Há também uma rota de indicadores calculados a partir do que foi gravado.

Banco padrão: SQLite. PostgreSQL só entra se `BEACONOPS_DATABASE_URL` apontar para ele e o driver existir no ambiente. Não há Redis, Celery nem fila. O MVP não precisa disso.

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

Coloque o valor gerado em `BEACONOPS_ADMIN_API_KEY` dentro do `.env`. As rotas administrativas exigem o header `X-API-Key` com essa chave.

```bash
uvicorn beaconops.api.routes:app --host 0.0.0.0 --port 8000
```

Documentação interativa: `http://localhost:8000/docs`.

Com Docker:

```bash
docker compose build
docker compose up -d
docker compose logs -f beaconops
```

Testes:

```bash
pytest -v
```

## Rotas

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

## Cuidado ao apontar o monitor para um endereço

O programa tenta barrar alvo em rede privada, limita porta e segue poucos redirecionamentos. Isso reduz risco de o servidor ser usado para alcançar máquinas internas (SSRF). Não cobre tudo: DNS rebinding e proxy mal configurado continuam possíveis. Deixe `BEACONOPS_ALLOW_PRIVATE_TARGETS=false`, restrinja as portas e não cadastre URL que você não confia. Eu estou estudando esse ponto. Não ofereço monitoramento de API como serviço.

## Mapa do meu estudo

| Repositório | Função agora |
| --- | --- |
| [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline) | Frente principal: juntar planilhas de vendas e estoque em um Excel |
| [DataForge](https://github.com/YohanVallier/DataForge) | Frente principal: praticar limpeza, ETL e um modelo simples |
| [BeaconOps](https://github.com/YohanVallier/BeaconOps) | Este repositório. Exploração |
| [Fábrica n8n de dados](https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science) | Exploração. O JSON publicado não executa |
| [Fábrica n8n full stack](https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory) | Desenho de fluxo multiagente full stack. O JSON publicado não executa |
| [VALLIERFLUX](https://github.com/YohanVallier/VALLIERFLUX) | Site de estudo |
| [freelance_hunter](https://github.com/YohanVallier/freelance_hunter) | Ferramenta pessoal: guardar só o que eu declarar |
| [linux-terminal-vim-setup](https://github.com/YohanVallier/linux-terminal-vim-setup) | Ambiente de terminal para estudar no Ubuntu |

Licença: MIT (`LICENSE`).

## English summary

Study project: a local FastAPI app that checks HTTP endpoints on a schedule, stores results, opens and closes incidents, and can call a webhook. Author: Yohan Vallier, a beginner using Cursor. Not in production and not a service. Keep `BEACONOPS_ALLOW_PRIVATE_TARGETS=false`. Setup is documented in Portuguese above.
