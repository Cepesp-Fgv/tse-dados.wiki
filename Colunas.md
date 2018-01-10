Cada tipo consulta retorna colunas diferentes. Para que esta funcionalidade fosse implementada foi necessário mapear todos os casos em que as colunas se diferem nos diferentes anos, cargos e agregações.

Esta lógica é implementada para cada repositório no arquivo _**lib/{repositorio}/columns.py**_
Para mais informações da estrutura básica leia [Estrutura do Projeto](Estrutura)

## Repositório Eleições por Cargo _([lib/tse/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/tse/columns.py))_
Neste caso a padronização das colunas foi feita no pré-processamento dos arquivos. 
Logo só foi necessário dividir as colunas por agregação política e agregação regional

## Repositório Resultados da Eleição _([lib/votos/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/votos/columns.py))_
Neste caso a padronização das colunas foi feita no pré-processamento dos arquivos. Logo só foi necessário dividir as colunas por agregação regional.

## Repositório Candidatos _([lib/candidatos/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/candidatos/columns.py))_
Foi aplicada uma [correção](https://github.com/Cepesp-Fgv/tse-dados/blob/5ed7b2248ac22cf3a029cb2068e793933342b427/CepespDataWeb/lib/candidatos/readers.py#L46) para garantir a padronização das colunas no decorrer dos anos. Como o processo de leitura e padronização ocorre antes do processo de seleção de colunas, então só foi necessário construir uma única lista de colunas.

A [correção](https://github.com/Cepesp-Fgv/tse-dados/blob/5ed7b2248ac22cf3a029cb2068e793933342b427/CepespDataWeb/lib/candidatos/readers.py#L46) foi necessária pois as colunas CODIGO_COR_RACA e DESCRICAO_COR_RACA só passam a existir nos anos posteriores à 2014
e a coluna EMAIL_CANDIDATO só passa a existir a partir de 2010

## Repositório Legendas _([lib/legendas/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/legendas/columns.py))_
Neste caso a padronização das colunas foi feita no pré-processamento dos arquivos. Logo só existe uma única lista de colunas.

Uma [correção](https://github.com/Cepesp-Fgv/tse-dados/blob/5ed7b2248ac22cf3a029cb2068e793933342b427/CepespDataWeb/lib/legendas/readers.py#L34) foi aplicada para padronizar a coluna SEQUENCIAL_COLIGACAO, pois ela está presente nos arquivos do repositório como SEQUENCIA_COLIGACAO (faltando um L na palavra SEQUENCIAL)

### Ordem das colunas
A ordem em que as colunas são especificadas influencia na ordem do arquivo final, elas foram organizadas de modo em que o ano da eleição é o primeiro dado, logo em seguida exibimos as colunas com os dados da agregação regional e/ou política quando disponíveis e por fim os dados da votação, candidato ou legenda selecionada.