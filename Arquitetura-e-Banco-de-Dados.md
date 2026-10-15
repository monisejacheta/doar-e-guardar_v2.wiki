# Arquitetura Serverless AWS e Modelagem de Dados Híbrida

## 1. Visão Arquitetural (100% Serverless)
- **Frontend Mobile:** React Native (Android 10+ e iOS 15+), exclusivo para operadores e voluntários da Casa da Criança.
- **Frontend Web:** HTML5, CSS3 e Bootstrap 5 (Grid de 12 colunas), voltado para transparência de estoque e campanhas de doação.
- **Backend:** Funções atômicas em Python 3.11+ hospedadas no **AWS Lambda** e expostas via **AWS API Gateway** e **Amazon CloudFront**.

## 2. Persistência Híbrida
### A. Banco Não Relacional (Amazon DynamoDB)
- **Tabela:** `tb_sessoesUsuarios` (PK: `identificadorUsuarioGoogle`, SK: `idSessao`) para tokens JWT validados via Firebase Auth / Google Identity.

### B. Banco Relacional (Amazon RDS PostgreSQL 15+ / SQLAlchemy 2.0)
Convenção estrita: 13 tabelas no plural com prefixo `tb_` e colunas em `camelCase` no singular:
1. `tb_categoriasAlimentos` (`idCategoriaAlimento`, `nomeCategoria`, `descricaoCategoria`)
2. `tb_subcategoriasAlimentos` (`idSubcategoriaAlimento`, `idCategoriaAlimento`, `nomeSubcategoria`, `descricaoSubcategoria`)
3. `tb_produtos` (`idProduto`, `idSubcategoriaAlimento`, `codigoBarras`, `nomeProduto`, `descricaoProduto`, `estoqueMinimo`, `urlFoto`)
4. `tb_locaisArmazenamentos` (`idLocalArmazenamento`, `nomeLocal`, `tipoLocal`, `posicaoLocalizacao`)
5. `tb_lotes` (`idLote`, `idProduto`, `idLocalArmazenamento`, `codigoLote`, `quantidadePacote`, `dataValidade`, `dataEntrada`)
6. `tb_motivosSaidas` (`idMotivoSaida`, `nomeMotivo`, `descricaoMotivo`)
7. `tb_usuariosOperadores` (`idUsuarioOperador`, `identificadorUsuarioGoogle`, `nomeUsuario`, `emailUsuario`, `nivelAcesso`)
8. `tb_movimentacoesEstoques` (`idMovimentacaoEstoque`, `idLote`, `idUsuarioOperador`, `idMotivoSaida`, `tipoMovimentacao`, `quantidadeMovimentada`, `dataMovimentacao`)
9. `tb_doadores` (`idDoador`, `nomeDoador`, `emailDoador`, `telefoneDoador`, `canalPreferido`)
10. `tb_instituicoes` (`idInstituicao`, `nomeInstituicao`, `documentoInstituicao`, `telefoneInstituicao`)
11. `tb_doadoresInstituicoes` (`idDoador`, `idInstituicao`, `cargoRepresentante`)
12. `tb_campanhasDoacoes` (`idCampanhaDoacao`, `idDoador`, `tituloCampanha`, `descricaoCampanha`, `metaPacote`, `statusCampanha`, `dataInicio`, `dataFim`)
13. `tb_logsAuditorias` (`idLogAuditoria`, `idUsuarioOperador`, `acaoExecutada`, `tabelaAfetada`, `dadoAnterior`, `dadoNovo`, `dataHoraRegistro`)
