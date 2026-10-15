# Regras de Negócio e Inventário de Telas

## 1. Regras Críticas de Operação
- **Unidade Padrão em Pacotes:** Todo controle de entrada, transferência e saída utiliza unidades de pacotes (`quantidadePacote`).
- **Prioridade por Validade (FEFO/PVPS):** O sistema sugere sempre retirar primeiro do lote que vence mais cedo e emite alerta em Âmbar (`#F59E0B`) caso outro lote seja selecionado.
- **Bloqueio de Saldo Negativo:** Proibida qualquer baixa com valor `<= 0` ou maior que o saldo disponível no lote.
- **Trava de Descarte `"PERDA"`:** Baixas por vencimento ou avaria exigem a digitação literal da palavra `"PERDA"` em maiúsculas.
- **Visualização Dupla (Cards e Lista):** Disponível no Mobile e na Web com alternador instantâneo, placeholders 2D coloridos por categoria e Modal Detalhado de Lotes em tela cheia.
- **Acessibilidade Universal (WCAG 2.1 AA/AAA):** Áreas de toque mínimas de `48px x 48px`, ampliação de fonte até 200%, alto contraste, modo escuro e navegação por voz (sem dependência de leitor de tela nativo).
