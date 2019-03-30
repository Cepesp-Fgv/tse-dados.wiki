# Estrutura Principal do Projeto

- etl/
- web/

O cepesp data é subdividido em 2 projetos. Um é o ETL, responsável pelo script de extração, processamento e exportação dos dados do TSE. A outra pasta faz referência ao servidor web que utiliza o framework Flask.

Dentro da pasta `etl` o projeto é subdivido em mais partes:

- etl/
   - crawler (Contém os scripts necessários para extração)
   - fixes (Contém os scripts de correção utilizados no pré-processamento)
   - process (Contém a implementação de todos os processos)
   - config.py (Utilizado para configurar quais arquivos o pipeline deve processar)
   - run.py (O ponto de partida do ETL)

Dentro da pasta `web` vemos outras subpastas:

- web/
   - cepesp/
       - athena/ (Sistema para conexão e consulta com o AWS Athena)
       - columns/ (Contém as definições de colunas que aparecem para consulta)
       - routes/ (Contém as rotas de acesso da api e páginas)
       - utils/ (Algumas funções utilitárias)
   - static/ (arquivos estáticos)
   - templates/ (arquivos de layout)
   - tests/ (script de testes simples)
   - translations/ (arquivos de traduções do pybabel)
   - application.py (ponto de partida do web)
   - migrate.py (script para criação de pastas do banco de dados relacional usado para cache)






