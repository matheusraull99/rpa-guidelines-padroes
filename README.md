# RPA Guidelines, Padrões e Frameworks

Repositório-doc de **padrões, frameworks e guidelines** para projetos de RPA. Pensado como **fonte única de verdade** que o time consulta antes de começar qualquer bot novo.

Não tem código rodável. É **documentação opinionada**, com exemplos do que é "good" e "bad".

## Estrutura

```
guidelines/
├── 01-naming.md              Naming conventions (workflows, variáveis, packages)
├── 02-arquitetura.md         Dispatcher/Performer/Reporter, REFramework
├── 03-error-handling.md      BRE vs SystemException, retry policy
├── 04-logging.md             Log structured + log fields
├── 05-observability.md       Métricas, dashboards, alertas
├── 06-security.md            Credentials, secrets, RBAC
├── 07-testing.md             Smoke, regressão, e2e
└── 08-versionamento.md       SemVer, branches, releases

templates/
├── PDD-template.md           Process Definition Document
├── SDD-template.md           Solution Design Document
├── README-bot-template.md    README padrão de cada repo de bot
└── runbook-template.md       Runbook de incidente

checklists/
├── code-review-checklist.md
├── go-live-checklist.md
└── handover-checklist.md     Quando bot vai de squad pra ops

examples/
├── good/                     Snippets bem feitos com explicação
└── bad/                      Anti-padrões com explicação do "por quê não"
```

## Princípios (a partir dos quais tudo deriva)

1. **Bot é software, não macro**. Tem versionamento, testes, code review, monitoring.
2. **Estado fora do bot, não dentro**. Queue do Orchestrator / Redis / Postgres — não Excel local.
3. **Falha visível > falha silenciosa**. Alerta agora vale mais do que dashboard bonito amanhã.
4. **Configuração externa**. Mesma .xaml/.py roda em DEV e PROD trocando 1 env var.
5. **Idempotência sempre que possível**. Rodar 10× = rodar 1×.

## Naming — destaque

`guidelines/01-naming.md` resumo:

| Item | Padrão | Exemplo |
|---|---|---|
| Workflow (UiPath) | `PascalCase` + área | `LoginSAP.xaml`, `ExtrairRelatorioVendas.xaml` |
| Variável | `camelCase` + escopo | `io_TransactionItem`, `in_Config` |
| Constante | `SCREAMING_SNAKE_CASE` | `MAX_RETRY_NUMBER` |
| Repo Git | `kebab-case` + prefixo | `rpa-consulta-inss`, `rpa-receita-cnpj` |
| Branch | `tipo/short-description` | `feat/captcha-fallback`, `fix/timeout-login` |
| Tag (release) | SemVer | `v1.2.0`, `v2.0.0-rc.1` |
| Bot Python module | `snake_case` | `rpa_consulta_inss` |

## Error handling — a regra de ouro

`guidelines/03-error-handling.md`:

```
Toda exceção precisa ser classificada antes do catch:

  BusinessRuleException  → não é falha técnica. Bot reporta e segue.
  SystemException        → falha técnica. Tem retry policy.
  Unknown                → tratada como SystemException, com alerta crítico.

NUNCA fazer:
  try:
      faz_coisa()
  except:                # pega tudo
      log("erro")
      pass              # silencia
```

Padrão correto em Python:

```python
class BusinessRuleException(Exception): ...
class SystemException(Exception): ...

def validar(cpf: str):
    if not cpf.isdigit() or len(cpf) != 11:
        raise BusinessRuleException(f"CPF invalido: {cpf}")

try:
    validar(cpf)
    consultar_inss(cpf)
except BusinessRuleException as e:
    log.warning("regra_negocio", erro=str(e), cpf=cpf)
    marcar_queue_item("FAIL_BUSINESS", motivo=str(e))
except (TimeoutError, ConnectionError) as e:
    log.error("falha_tecnica_retry", erro=str(e))
    raise   # deixa o retry policy externa pegar
except Exception as e:
    log.critical("falha_desconhecida", erro=str(e))
    alertar_pagerduty(e)
    raise
```

## Logging — log fields obrigatórios

`guidelines/04-logging.md` define os fields que **todo** log do bot precisa carregar:

| Field | Tipo | Origem |
|---|---|---|
| `bot_name` | string | Config |
| `bot_version` | string | `pyproject.toml` ou Config UiPath |
| `env` | string | env var (DEV/UAT/PROD) |
| `run_id` | UUID | uuid4 no início do run |
| `transaction_id` | string | queue item id |
| `step` | string | nome do passo atual ("login", "captcha", "consulta") |

Com isso, o Kibana/Loki/Datadog consegue:

```
bot_name:consulta_inss AND bot_version:1.2.3 AND step:captcha AND level:error
```

## Observability checklist

Pra um bot ir pra PROD, precisa expor pelo menos:

- [ ] Métrica de **taxa de sucesso** (%) última 1h e 24h
- [ ] Métrica de **duração p95** por transaction
- [ ] **Alerta** quando taxa de sucesso < 85% por > 10min
- [ ] **Alerta** quando duração p95 > 2x do baseline
- [ ] **Dashboard** Grafana/PowerBI versionado no repo
- [ ] **Runbook** apontando o que fazer quando cada alerta dispara

## Code Review Checklist (resumo)

`checklists/code-review-checklist.md`:

- [ ] Naming segue guia
- [ ] Erros classificados (BRE vs System)
- [ ] Nada de credencial hardcoded
- [ ] Logs estruturados com fields padrão
- [ ] Configuração via env/Asset, não constante
- [ ] Selectors com healing onde for crítico
- [ ] Smoke test passa em headless
- [ ] README do repo atualizado (versão + as-is)
- [ ] CHANGELOG.md atualizado se houver bump de versão

## Go-Live Checklist

Antes de soltar em PROD:

- [ ] PDD e SDD revisados pelos stakeholders
- [ ] Queue Orchestrator criada no env PROD
- [ ] Credenciais cadastradas como Asset PROD
- [ ] Schedule configurado (cron / trigger)
- [ ] Alertas ativos no Slack do time
- [ ] Dashboard visível no canal #rpa-status
- [ ] Runbook com lista de problemas conhecidos
- [ ] Pelo menos 1 backup-person sabe operar o bot

## Examples — good vs bad

`examples/bad/01_sem_retry.py`:

```python
# RUIM: 1 falha de rede = bot parado o dia todo
response = requests.get(url)
response.raise_for_status()
```

`examples/good/01_com_retry.py`:

```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(5), wait=wait_exponential(min=2, max=30),
       retry=retry_if_exception_type((TimeoutError, ConnectionError)))
def get_com_retry(url: str) -> dict:
    r = requests.get(url, timeout=30)
    r.raise_for_status()
    return r.json()
```

`examples/bad/02_credencial_hardcoded.py`:

```python
# RUIM: vaza no git
SENHA = "MinhaSenh@123"
```

`examples/good/02_credencial_via_secret.py`:

```python
# BOM: lê do env (CI injeta), ou Asset (Orchestrator)
import os
SENHA = os.environ["SAP_PASSWORD"]
```

## Versionamento (Semver + branches)

`guidelines/08-versionamento.md`:

- **`main`**: sempre deployável em PROD
- **`develop`**: integração de feature branches (alguns times pulam)
- **`feat/*`**: feature em desenvolvimento
- **`fix/*`**: bugfix
- **Tags**: `vMAJOR.MINOR.PATCH`
  - MAJOR: breaking change (mudou contrato de queue, removeu suporte a algo)
  - MINOR: nova funcionalidade backward-compat
  - PATCH: bugfix
- **CHANGELOG.md**: manter atualizado (Keep a Changelog style)

## Como contribuir com este repo

Se você descobrir um padrão útil:

1. Crie branch `add/<tema>`
2. Adicione documento + exemplo good/bad
3. PR pro `main` com pelo menos 1 reviewer do time RPA
4. Após merge, comunique no #rpa-knowledge
