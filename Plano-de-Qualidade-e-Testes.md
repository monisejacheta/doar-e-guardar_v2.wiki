# Plano de Qualidade e Testes (Modelo Fatec 2026 — IQS004)

## 1. Suíte de Testes Automatizados (Caixa Branca)
- **PyTest (Backend):** 15 testes automatizados validando as 13 tabelas `tb_` e colunas `camelCase`, bloqueio de saldo negativo, alerta FEFO, trava `"PERDA"`, cascata de 3 APIs com timeout de 3s, par atômico de transferência, receitas da Dora, PDF e conformidade WCAG mobile.
- **Artillery & Postman (Integração e Carga):** Scripts em `qa/artillery_load_test.yml` para aferir latência `p95`/`p99`.

## 2. Cronograma Oficial (19/10/2026 a 20/11/2026)
- **Fase 1 — Planejamento:** 19/10/2026 a 23/10/2026
- **Fase 2 — Projeto de Testes:** 24/10/2026 a 30/10/2026
- **Fase 3 — Implementação:** 31/10/2026 a 06/11/2026
- **Fase 4 — Execução e Teste Beta Presencial na Casa da Criança:** 07/11/2026 a 16/11/2026
- **Fase 5 — Avaliação Final e Consolidação SUS (Meta >= 75 pontos):** 17/11/2026 a 20/11/2026
