# Banco de Dados Doar e Guardar

## Diagrama Banco de Dados

<img width="1202" height="1202" alt="doarEguardarDBV2" src="https://github.com/user-attachments/assets/c3ece795-2be8-4a3e-ab48-c96387adfb88" />

***

## Tabelas e Atributos

### tb_produtos
* idProduto [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* codigoBarras [VARCHAR(15) NOT NULL]
* nomeProduto [VARCHAR(50) NOT NULL]
* fabricanteProduto [VARCHAR(50) NOT NULL]
* estoqueMinimo [INT NOT NULL]
* idCategoriaProduto [FOREIGN KEY tb_categoriasProdutos idCategoriaProduto INT NOT NULL]

***

### tb_categoriasProdutos
* idCategoriaProduto [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* categoriaProduto [VARCHAR(50) NOT NULL]
* subcategoriaProduto [VARCHAR(50) NOT NULL]
* descricaoCategria [VARCHAR(200) NOT NULL]

_categorias, subcategorias cadastradas por padrão com descrição_ <br>
_01) ALIMENTOS NÂO PERECIVEIS - GRÃOS E CEREAIS "Produtos como Arroz, Feijão, Milho, Trigo e Aveia"_ <br>
_02) ALIMENTOS NÂO PERECIVEIS - MASSAS E MACARRÃOS "Produtos como massas prontas e macarrão de diversos tipos"_ <br>
_03) ALIMENTOS NÂO PERECIVEIS - FARINHAS E FUBAS "Produtos como farinhas de diversos tipos e fubas"_ <br>
_04) ALIMENTOS NÂO PERECIVEIS - AÇUCARES E ADOÇANTES "Produtos como açucares de diversos tipos"_ <br>
_05) ALIMENTOS NÂO PERECIVEIS - SAL E TEMPEROS BÁSICOS "Produtos como sais e temperos de diversos tipos"_ <br>
_06) ALIMENTOS NÂO PERECIVEIS - OLÉOS E AZEITES "Produtos como oleos vegetal ou animal de diversos tipos e azeites"_ <br>
_07) ALIMENTOS PERECIVEIS- PROTEINAS "Produtos como carnes de diversos tipos, ovos e proteinas vegetais"_ <br>
_08) ALIMENTOS PERECIVEIS - HORTIFRUTI "Produtos como frutas, verduras e legumes"_ <br>
_09) ALIMENTOS PERECIVEIS - LATICINIOS E DERIVADOS "Produtos como leites, queijos, manteigas e margarinas, creme de leite e yogurtes"_ <br>
_10) ALIMENTOS PERECIVEIS - PADARIA E CONFEITARIA "Produtos como pães, bolos, tortas, bolachas e doces"_ <br>
_11) ALIMENTOS PERECIVEIS - CONGELADOS "Produtos como Sorvetes, refeições semiprontas e congelados de diversos tipos"_ <br>
_12) ALIMENTOS LIQUIDOS - BEBIDAS "Produtos como garrafas de agua, café, refrigerantes e sucos "_ <br>
_13) PRODUTOS DE LIMPEZA - SUPERFICIES E PISOS "Produtos como desinfetantes, agua sanitaria, multiusos"_ <br>
_14) PRODUTOS DE LIMPEZA - LOUÇA "Produtos como detergentes, buchas e sabão"_ <br>
_15) PRODUTOS DE LIMPEZA - UTILIDADES "Produtos como saco de lixos, papel toalha e guardanapos"_ <br>
_16) PRODUTOS DE HIGIENE PESSOAL - HIGIENE DIA A DIA "Produtos de higiene em geral"_ <br>
_17) PRODUTOS DE HIGIENE PESSOAL - HIGIENE INTIMA "Produtos de higiene intima em geral"_ <br>

***

### tb_movimentacoes

* idMovimentacao [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* idEstoqueAtual [FOREIGN KEY tb_estoqueAtual idEstoqueAtual INT NOT NULL]
* tipoMovimentacao [ENUM('entrada', 'saida') NOT NULL]
* dataMovimentacao [DATETIME NOT NULL]
* quantidadeMovimentacao [INT NOT NULL]
* justificativaMovimentacao [ENUM('saida para consumo', 'realocação', 'descarte', 'perca por validade', 'perca por embalagem danificada')]

***

### tb_estoqueAtual

* idEstoqueAtual [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* idProduto [FOREIGN KEY tb_produtos idProduto INT NOT NULL]
* loteProduto [VARCHAR(50)]
* quantidadeAtual [INT NOT NULL]
* dataValidade [DATE NOT NULL]
* idArmario [FOREIGN KEY tb_Armarios idArmario INT NOT NULL]
* idLocalizacao [FOREIGN KEY tb_localizacoes idLocalizacao INT NOT NULL]
* idDoador [FOREIGN KEY tb_doadores idDoador INT NOT NULL]

***

### tb_armarios

* idArmario [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* nomeArmario [VARCHAR(50) NOT NULL]
* tipoArmazenamento [ENUM('armazenamento seco', 'geladeira') NOT NULL]

***

### tb_localizacoes

* idLocalizacao [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* localizacao [VARCHAR(100) NOT NULL]
* idArmario [FOREIGN KEY tb_Armarios idArmario INT NOT NULL]

***

### tb_produtosCampanha

* idProdutoCampanha [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* idEstoqueAtual [FOREIGN KEY tb_estoqueAtual idEstoqueAtual INT NOT NULL]
* idCampanhaDoacao [FOREIGN KEY tb_campanhasDoacao idCampanhaDoacao INT NOT NULL]
* quantidadeNecessaria [INT NOT NULL]

***

### tb_campanhasDoacao

* idCampanhaDoacao [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* campanhaDoacao [VARCHAR(100) NOT NULL]
* descricaoCampanha [VARCHAR(255)]
* dataInicioCampanha [DATE NOT NULL]
* dataTerminoCampanha [DATE]

***

### tb_DoadoresCampanha

* idDoadorCampanha [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* idDoador [FOREIGN KEY tb_doadores idDoador INT NOT NULL]
* idCampanhaDoacao [FOREIGN KEY tb_campanhasDoacao idCampanhaDoacao INT NOT NULL]
* idProdutoCampanha [FOREIGN KEY tb_produtosCampanha idProdutoCampanha INT NOT NULL]
* quantidadeDoada [INT NOT NULL]

***

### tb_doadores

* idDoador [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* nomeDoador [VARCHAR(100) NOT NULL]
* sobrenomeDoador [VARCHAR(100) NOT NULL]
* telefoneDoador [VARCHAR(20)]
* emailDoador [VARCHAR(100)]
* cepDoador [VARCHAR(10)]
* logradouroDoador [VARCHAR(100)]
* numeroDoador [VARCHAR(10)]
* bairroDoador [VARCHAR(50)]
* cidadeDoador [VARCHAR(50)]
* ufDoador [CHAR(2)]
* idInstituicao [FOREIGN KEY tb_instituicoes idInstituicao INT NOT NULL]

***

### tb_instituicoes

* idInstituicao [PRIMARY KEY INT AUTO INCREMENT NOT NULL]
* nomeInstituicao [VARCHAR(100) NOT NULL]
* segmentoInstituicao [VARCHAR(50) NOT NULL]

***