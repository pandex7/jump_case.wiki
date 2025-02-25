O dbt (Data Build Tool) é uma ferramenta de transformação de dados focada em engenheiros e analistas de dados, permitindo a construção de pipelines modulares, versionados e escaláveis diretamente no Data Warehouse.

Na arquitetura, o dbt entra depois que os dados são ingeridos e armazenados no Databricks, ajudando a transformar os dados brutos em tabelas mais organizadas e otimizadas para análise, ele também pode testar e documentar os dados de forma automatizada, garantindo que os processos sejam confiáveis e fáceis de manter.

Com os dados dentro do databricks ele faz as transformações usando SQL aplicando limpezas, junções e agregações para gerar tabelas mais refinadas.

Como o dbt usa SQL puro, é mais acessível para quem já trabalha com dados, facilidade para engenheiro e analistas.


![2](https://github.com/pandex7/jump_case/blob/main/assets/case_henrique2.png)

[Trusted Adapters](https://docs.getdbt.com/docs/trusted-adapters)

Além disso, o dbt pode ser integrado com ferramentas como BigQuery, Snowflake, Redshift, Databricks e muitas outras, facilitando a gestão dos modelos de dados de forma colaborativa.
