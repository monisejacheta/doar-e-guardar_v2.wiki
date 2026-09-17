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