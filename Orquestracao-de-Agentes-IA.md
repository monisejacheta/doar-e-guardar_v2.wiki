# Orquestração Multiagente com Gemini (Google GenAI SDK)

O projeto utiliza 4 agentes especializados configurados na pasta `specs/` e coordenados pelo script `orchestrator.py`:
1. **DatabaseAgent (`specs/database_agent_spec.json`):** Gera os modelos SQLAlchemy 2.0 das 13 tabelas relacionais e o schema do DynamoDB.
2. **CoreLambdaAgent (`specs/lambda_core_agent_spec.json`):** Gera os handlers atômicos de estoque, cascata de 3 APIs e engajamento de doadores.
3. **DoraAnalyticsAgent (`specs/dora_analytics_agent_spec.json`):** Implementa o motor NLP da Dora, receitas contra desperdício e relatórios PDF com ReportLab.
4. **QAValidationAgent (`specs/qa_validation_agent_spec.json`):** Gera e valida a suíte de testes unitários automatizados em `pytest`.
