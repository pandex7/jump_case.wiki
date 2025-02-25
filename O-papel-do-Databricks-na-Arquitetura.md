## O que é o Databricks
Mas antes, o que seria o Databricks eim? O Databricks desenvolve uma plataforma baseada na web para trabalhar com o Spark, que fornece gerenciamento automatizado de cluster e notebooks no estilo IPython

Ele permite que com o uso do Hive (um banco de dados diferentão) e os arquivos armazenados no lake, permite que eu crie grupos de databases e tabelas, Com base nos arquivos armazenados de diversos formatos no Lake. Esse uso visa integrar diversas fontes de dados realizando análises extremamente performáticas E com gerenciamento simples através de consultas sparkSQL ou Python.

## Como ele é dividido

O Databricks é dividido em duas camadas, a primeira delas é o chamado control plane, Que fica por total responsabilidade do fornecedor. Trata-se de uma interface web por onde gerencio aplicação, todo o controle de acesso E gerenciamento de funções é realizado por lá. Existe uma segunda camada chamada data Plan, essa é por nossa conta, nela configuro o local onde serão armazenados os dados e os clusters, que serão usados no processo computacional de análise dos dados.

O Databricks somente cobra pela segunda parte, mais especificamente pelo poder computacional. Existe também a cobrança pela licença a qual eu contrato, que pode ser standard ou premium, mas seriam somente essas as cobranças, ou seja, você paga pelo uso.

## O que é o Unity Catalog?

O Unity Catalog do Databricks é um recurso que permite que você gerencie e descubra dados e metadados em seus projetos de big data. Ele funciona como uma espécie de catálogo de dados, que permite que você navegue e pesquise através dos dados armazenados no Databricks. Com o Unity Catalog, você pode criar e gerenciar tabelas, visualizar as dependências entre tabelas e visualizar estatísticas de dados. Ele também ajuda a manter os dados consistentes em diferentes projetos e equipes, permitindo que você mantenha uma visão única e compartilhada de seus dados. Em resumo, o Unity Catalog do Databricks é uma ferramenta útil que ajuda a gerenciar e manter seus dados de big data organizados e acessíveis.