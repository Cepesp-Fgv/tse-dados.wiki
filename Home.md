## Estrutura Principal do Projeto

- lib/
    - candidatos/ 
    - legendas/
    - tse/
    - votos/

O projeto foi dividido em quatro pastas principais: candidatos, legendas, tse, votos; onde cada uma é responsável por consultar o seu repositório específico de dados.

Cada pasta tem 4 arquivos principais:
- *columns.py* - _Cada repositório possui uma lógica diferente para informar quais colunas determinada consulta deve retornar, esse script implementa esta lógica_
- *options.py* - _Como cada consulta possui parâmetros diferentes, nesse script implementamos como utilizaremos essas opções_
- *processors.py* - 
- *readers.py* - 




