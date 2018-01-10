Cada tipo consulta retorna colunas diferentes. Para que esta funcionalidade fosse implementada foi necessário mapear todos os casos em que as colunas se diferem nos diferentes anos, cargos e agregações.

Esta lógica é implementada para cada repositório no arquivo _**lib/{repositorio}/columns.py**_
Para mais informações da estrutura básica leia [Estrutura do Projeto](Estrutura)

## Repositório Eleições por Cargo _([lib/tse/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/tse/columns.py))_
Neste caso a padronização das colunas foi feita no pre-processamento dos arquivos. 
Logo só foi necessário dividir as colunas por agregação política e agregação regional

## Repositório Resultados da Eleição _([lib/votos/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/votos/columns.py))_
Neste caso a padronização das colunas foi feita no pre-processamento dos arquivos. Logo só foi necessário dividir as colunas por agregação regional.

## Repositório Candidatos _([lib/candidatos/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/candidatos/columns.py))_
Neste caso a padronização das colunas foi feita no pre-processamento dos arquivos. Logo só existe uma única lista de colunas.

## Repositório Legendas _([lib/legendas/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/legendas/columns.py))_
Neste caso a padronização das colunas foi feita no pre-processamento dos arquivos. Logo só existe uma única lista de colunas.

### Ordem das colunas
A ordem em que as colunas são especificadas influencia na ordem do arquivo final, elas foram organizadas de modo em que o ano da eleição é o primeiro dado, logo em seguida exibimos as colunas com os dados da agregação regional e/ou política quando disponíveis e por fim os dados da votação, candidato ou legenda selecionada.