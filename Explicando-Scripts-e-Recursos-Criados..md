Agora que temos tudo que precisamos pra começar, vamos dar uma recaptulada em todos os recursos que criamos e vamos falar sobre os scripts.


## Infra Local

A infra local são os recursos que criamos na nossa maquina, básicamente instalamos:

- Git - Controle de versão do nosso código, usamos em passos anteriores pra baixar nosso repositório de scripts do projeto.

- VSCode - Nossa ferramenta de edição de código, no meu caso tenho umas extensões a mais configuradas, como copilot, GenieIA, Airflow, mas não são obrigatórias, basicamente as que instalamos nos passos anteriores já servem

- Docker - A ferramenta de administração de containers que vai ser a base do nosso Airflow. Depois de configurado não vamos mais mexer, mas deixa ele ai eim.

- Astro CLI - A ferramenta da astronomer que instala o Airflow de forma simples, depois do Airflow instalado não usaremos mais no projeto, mas deixa ela ae.

Pra continuidade do projeto, dessa lista vamos usar basicamente o Airflow acessando pelo navegador e o VSCode pra editarmos nosso código. 


# Ingestão de Dados com Astro Python SDK e Integração com Databricks

Para realizar a ingestão de dados no Data Warehouse, utilizarei o Astro Python SDK, uma ferramenta desenvolvida para o Apache Airflow que simplifica a construção de pipelines de ETL/ELT. Essa biblioteca permite escrever processos de forma mais intuitiva e oferece integração nativa com o Databricks, facilitando o carregamento e transformação dos dados.

**Configuração e Processo**:

-Definir a conexão com o Data Warehouse, garantindo a compatibilidade com SQL.

-Configurar um Job Cluster no Databricks para executar os processos de ingestão e transformação.

-Utilizar comandos simplificados para carregar arquivos diretamente no Delta Lake, aproveitando técnicas como:
 - **Autoloader**: Processamento contínuo e incremental dos arquivos.
 - **COPY INTO**: Carregamento otimizado para tabelas Delta.

Com apenas três linhas de código, é possível ingerir arquivos diretamente para o formato Delta Lake, garantindo eficiência e escalabilidade.

⚠ Importante: Para essa integração funcionar corretamente, o Unity Catalog precisa estar habilitado no ambiente Databricks.


# Processo no Apache Airflow
![3](https://github.com/pandex7/jump_case/blob/main/assets/case_henrique3.png)


Na primeira DAG, realizamos a configuração da conexão e organizamos o fluxo em três grupos de atividades. O código é simples e eficiente, contendo apenas três linhas para carregar os arquivos.

 **Como funciona?**

A DAG inicia a execução configurando a conexão necessária.

Em seguida, os dados são processados em grupos de tarefas, organizados como:
 - **Users**
 - **Rides**
 - **Payments**

Todo o fluxo é gerenciado dentro do grupo de tarefas chamado test_groups.
Essa estrutura permite uma ingestão organizada e escalável dentro do Airflow. 


## O que aconteceu?

![4](https://github.com/pandex7/jump_case/blob/main/assets/case_henrique4.png)

O fluxo executado buscou os arquivos de origem e os carregou diretamente no Databricks SQL, mais especificamente dentro do SQL Warehouses.

Esse processo garante que os dados estejam disponíveis para consulta e análise de forma eficiente dentro do ambiente do Databricks.



## Dados Carregados com Sucesso!

![5](https://github.com/pandex7/jump_case/blob/main/assets/case_henrique5.png)

Utilizamos apenas três linhas de código para carregar os dados no formato Delta. Inicialmente, trabalhamos com arquivos CSV, mas o processo também suporta outros formatos, como JSON, Parquet, entre outros.

Agora que concluímos a fase de ingestão e os dados já estão disponíveis no Data Warehouse, podemos avançar para a próxima etapa do projeto: a modelagem e transformação dos dados utilizando o DBT

# Configuração e Execução do dbt no Projeto

Para garantir uma implementação eficiente do dbt (Data Build Tool) no projeto, precisamos instalar o dbt-core e configurar corretamente os arquivos essenciais.

![6](https://github.com/pandex7/jump_case/blob/main/assets/case_henrique6.png)

## Requisitos mínimos para rodar o dbt

Arquivo profiles.yml:

 - Esse arquivo contém as configurações do adapter que utilizaremos para conectar ao Databricks SQL Warehouse
 - Definimos parâmetros como host, cluster, token de autenticação e schema padrão

Arquivo dbt_project.yml:

- Responsável por indicar onde está o profile configurado no profiles.yml.
- No nosso caso, utilizamos o perfil default, permitindo que o dbt saiba onde realizar ações como limpeza (dbt clean) e reconstrução (dbt run) do projeto.

Pasta models/ e sources.yml:

- Dentro do diretório models/, criamos um arquivo sources.yml para definir as fontes de dados.
- Esse arquivo nos permite organizar e navegar entre diferentes ambientes, esquemas e domínios de dados dentro do Data Warehouse.

Modelos de dados: Stage e Trusted:
Implementamos a estrutura Stage e Trusted, duas das camadas mais comuns no dbt:

- Stage: Responsável pela ingestão bruta dos dados.
- Trusted: Aplica regras de qualidade e padronização para garantir consistência.

No Databricks, essas camadas são materializadas como tabelas otimizadas em Delta Lake, garantindo performance e escalabilidade.
Com essa estrutura, conseguimos organizar nossos dados de forma eficiente, garantindo maior controle e qualidade no fluxo de transformação


![7](https://github.com/pandex7/jump_case/blob/main/assets/case_henrique7.png)

Acredite ou não, a DAG no Airflow, utilizando o Cosmo do Astro Python SDK, gerou automaticamente as dependências entre as tabelas derivadas da camada Stage, como Users, Payments e Rides.

Isso significa que o Cosmo organizou o fluxo de execução das tarefas de forma inteligente, agrupando-as dentro de test_groups, sem que fosse necessário definir manualmente as relações entre elas.

No entanto, em projetos mais avançados, é possível configurar explicitamente a ordem de execução dentro da DAG, garantindo maior controle sobre a sequência de processamento e otimizando o desempenho do pipeline de dados.

