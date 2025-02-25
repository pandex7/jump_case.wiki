# Introdução: 

 A área de Cartões tem um enorme volume de dados gerados diariamente, mas esses dados precisam ser estruturados antes de se tornarem insights acionáveis. Hoje, um analista de BI teria dificuldades para acessar as informações e criar um painel com indicadores relevantes. Nosso projeto resolve esse problema.

Desenvolvemos uma abordagem baseada em boas práticas de engenharia de dados e no conceito de Modern Data Stack, permitindo que os dados fluam de forma otimizada até o analista de BI.


# Desenho de Arquitetura

Segue abaixo um desenho que explica as integrações e ferramentas que sugerimos nesse projeto.
![1](https://github.com/pandex7/jump_case/blob/main/assets/case_henrique1.png)

# Explicando o projeto

No passado recente , os dados eram extraídos de diferentes fontes e armazenados primeiramente em Data Lakes. Isso era uma prática comum, pois armazenar grandes volumes de dados nesses ambientes era mais barato do que diretamente em um Data Warehouse,  que possuía custos elevados. Posteriormente, os dados eram processados, sumarizados e apenas as informações mais relevantes eram movidas para o Data Warehouse, otimizando espaço e custos.

# O que mudou?

Com a evolução da tecnologia, os Data Warehouses se tornaram mais acessíveis e eficientes, reduzindo significativamente os custos de armazenamento e processamento. Dessa forma, muitos projetos passaram a eliminar a necessidade de armazenar dados brutos em um Data Lake, priorizando a movimentação direta das informações para o Data Warehouse

Essa mudança de paradigma deu origem ao conceito de Modern Data Stack, onde as tecnologias modernas possibilitam ingestão, transformação e análise de dados de forma mais rápida e eficiente.

Hoje, vivemos em um cenário onde as fontes de dados são diversas e continuamente alimentam os Data Lakes. Esse modelo ainda é uma realidade para muitas empresas, onde os dados brutos são primeiro armazenados em S3, GCS ou ADLS2, para depois serem ingeridos no Data Warehouse.

O grande desafio é como tornar essa movimentação de dados mais eficiente, reduzindo latência e otimizando os processos. A ideia central do projeto é acelerar a chegada dos dados ao Data Warehouse, permitindo que as transformações e análises ocorram o mais rápido possível.

É nesse ponto que o dbt (Data Build Tool) entra como peça-chave. Ele possibilita transformações diretas dentro do Data Warehouse, eliminando a necessidade de processamentos pesados antes da carga.

vamos fazer os tratamentos adequados e criação de tabelas fato e dimensão via DBT, documentando todo processo e fazendo um controle de versão. Outra vantagem desse step é o uso do Databricks SQL Analytics e armazenamento dos dados das tabelas no formato Delta, trazendo menor uso de espaço e melhor performance nas consultas analíticas.