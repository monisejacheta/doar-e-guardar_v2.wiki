# Catálogo de Funções Serverless (AWS Lambda - Python 3.11+)

- **Autenticação e Sessões:** `autenticarUsuarioGoogle`, `encerrarSessaoUsuario`, `consultarPerfilUsuario`, `atualizarPerfilUsuario`, `atualizarPreferenciasUsuario`.
- **Estoque e Lotes:** `consultarProdutosEstoque`, `consultarDetalhesProduto`, `consultarCodigoBarrasCascata` (3 APIs com timeout de 3s e fallback manual), `cadastrarProduto`, `cadastrarLoteProduto`, `validarSaidaEstoque`, `registrarSaidaEstoque`, `confirmarDescartePerda`, `fracionarLoteEstoque`, `transferirLocalizacaoLote`.
- **Assistente Dora e Relatórios PDF:** `interpretarIntencaoUsuario`, `executarConsultaLinguagemNatural`, `sugerirReceitasAproveitamento` (itens com vencimento < 7 dias), `detectarAnomaliasEstoque`, `preverConsumoProximosDias`, `obterRelatorioValidades`, `exportarDocumentoPdf`, `enviarRelatorioEmail`.
- **Cadastros, Campanhas e Disparo (WhatsApp & E-mail):** `cadastrarDoador`, `cadastrarInstituicao` (exige representante), `submeterCampanhaDoacao`, `avaliarCampanhaDoacao`, `notificarDoadoresNecessidadeEstoque`, `divulgarCampanhaAtivaDoadores`.
- **Auditoria e Disponibilidade (Tela 09):** `registrarLogAuditoria`, `consultarLogsAuditoria`, `verificarServicosAws`, `verificarBancosDados`, `testarDisponibilidadeApisProdutos`.
