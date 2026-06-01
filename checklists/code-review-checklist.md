# Code Review Checklist — RPA

Use este checklist em **toda PR** antes de aprovar merge para `main`.

## Naming

- [ ] Workflows/módulos seguem padrão (PascalCase em UiPath, snake_case em Python)
- [ ] Variáveis com escopo claro no prefixo (`in_`, `out_`, `io_`)
- [ ] Constantes em SCREAMING_SNAKE_CASE
- [ ] Nada de variável em português + inglês misturados

## Arquitetura

- [ ] Bot não tem estado local persistente (Excel/JSON na máquina)
- [ ] Estado vai pra Queue Orchestrator / Redis / Postgres
- [ ] Configuração via env / Asset, não hardcoded
- [ ] Activities reutilizáveis foram pra library, não duplicadas

## Error handling

- [ ] Exceções classificadas como BusinessRule vs System
- [ ] BusinessRuleException NÃO faz retry
- [ ] SystemException tem retry policy explícita
- [ ] Não existe `except:` ou `except Exception: pass` que silencia
- [ ] Mensagens de erro incluem contexto (transaction_id, step)

## Logging

- [ ] Logs estruturados (JSON), não `print()` solto
- [ ] Log fields padrão presentes (bot_name, bot_version, env, run_id, transaction_id, step)
- [ ] Não loga credencial, CPF cliente em PROD, ou dado sensível
- [ ] Nível de log adequado (info/warn/error/critical)

## Selectors / UI

- [ ] Selectors específicos (não dependem de coords absolutas)
- [ ] Selectors críticos têm fallback / healing
- [ ] Não usa `Thread.sleep` / `time.sleep` pra esperar elemento — só wait explícito

## Segurança

- [ ] Nada de credencial hardcoded
- [ ] Credencial vem de Orchestrator Asset / Key Vault / env
- [ ] PII (CPF, email, telefone) não vai pro log em PROD
- [ ] Endpoints HTTPS sempre
- [ ] Certificados não-versionados (`.gitignore` cobre)

## Testes

- [ ] Smoke test passa em headless
- [ ] Se mexeu numa activity reutilizável, library republicada com bump de versão
- [ ] Teste manual em UAT antes de merge

## Documentação

- [ ] README do repo atualizado se mudou contrato
- [ ] CHANGELOG.md atualizado se houve bump de versão
- [ ] Runbook atualizado se mudou comportamento operacional
- [ ] PDD/SDD revisados se mudou regra de negócio

## Performance (quando aplicável)

- [ ] Loops grandes têm batch / paginação
- [ ] Sem `SELECT *` em query SQL com tabela grande
- [ ] Sem leitura de planilha gigante em memória — usa streaming
- [ ] Timeouts explícitos em chamadas HTTP

## Git hygiene

- [ ] Commits têm mensagens descritivas (não "fix" / "ajuste")
- [ ] Branch protected: PR review obrigatório, CI verde, sem force push
- [ ] Sem credenciais no histórico (`git log -p | grep senha`)

## Aprovação

- [ ] CI passou (build + lint + testes automatizados)
- [ ] Pelo menos 1 reviewer do time RPA aprovou
- [ ] Se mudou library compartilhada, +1 reviewer da arquitetura
