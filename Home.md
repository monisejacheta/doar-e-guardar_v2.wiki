# Bem-vindo à Wiki Oficial do Doar&Guardar 2.0 🏠📦

O **Doar&Guardar 2.0** é um ecossistema integrado de gestão física de estoque (App Mobile em React Native) e captação transparente de doações (Portal Web em Bootstrap 5), desenvolvido para a ONG escolar **Casa da Criança** (Fatec Itapira — DSM 6º Semestre).

## Índice da Documentação
1. [[Arquitetura-e-Banco-de-Dados]] — Infraestrutura 100% Serverless AWS, PostgreSQL (13 tabelas `tb_`) e DynamoDB (`tb_sessoesUsuarios`).
2. [[Regras-de-Negocio-e-Telas]] — Regra de validade (usar primeiro o que vence antes), trava `"PERDA"`, modos Cards/Lista e Matriz de Telas (01 a 09).
3. [[Catalogo-de-Funcoes-Serverless]] — Inventário completo de funções atômicas em Python 3.11+ (`camelCase`).
4. [[Orquestracao-de-Agentes-IA]] — Pipeline Multiagente com Google GenAI SDK (`specs/` e `orchestrator.py`).
5. [[Plano-de-Qualidade-e-Testes]] — Estratégia Caixa Branca/Preta, PyTest, Artillery, Teste Beta na Casa da Criança e Escala SUS.
