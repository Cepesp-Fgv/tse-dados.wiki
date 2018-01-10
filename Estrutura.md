_Última atualização: 09/01/2018_

## Estrutura Principal do Projeto

- lib/
    - candidatos/ 
    - legendas/
    - tse/
    - votos/

O projeto foi dividido em quatro pastas principais: candidatos, legendas, tse, votos; onde cada uma é responsável por consultar o seu repositório específico de dados.

Cada pasta tem 4 arquivos principais:
- **columns.py** - _Informa quais colunas uma dada consulta deve retornar_
- **options.py** - _Especifica parâmetros da consulta api/web_
- **readers.py** - _Responsável por encontrar o arquivo(s) fonte da consulta e retornar num DataFrame_
- **processors.py** - _Responsável por pós-processar o DataFrame retornado pelor readers.py_





