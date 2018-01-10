Após os arquivos dos repositórios serem lidos e reunidos num único _DataFrame_. Os arquivos de pós-processamento de cada repositório _**lib/{repositorio}/processors.py**_ são responsáveis por agregar, filtrar, ordernar e retornar esses dados no formato solicitado pela aplicação.

Existem 3 formatos de retorno:
 - CSV - Formato de retorno padrão da API Rest
 - Json - Formato de retorno utilizado na pré-visualização da aplicação web
 - Gzip - Uma extensão do formato CSV com o resultado zipado (utilizado pelas APIs internas R e python)

Estes 3 formatos são controlados por 3 classes diferentes que estendem de uma classe principal que implementa os métodos de agregação, filtragem e ordenamento.

### Pipeline Geral de Pós-processamento
Cada consulta neste repositório segue o processo `agregação > filtragem > ordenamento`. Este processo foi propositalmente montado desta forma para otimizar o retorno.
#### Agregação dos Dados
O processador recebe a lista de colunas que devem ser exibidas, remove dessa lista os valores que não serão agregados (na maioria dos casos a coluna QTDE_VOTOS) e aplica um algoritmo de agrumento no _DataFrame_
#### Filtragem de Dados
O processador pega da consulta as colunas que devem ser filtradas e aplica o algoritmo de filtragem em cada uma delas.
#### Ordenamento
O processador pega da consulta as colunas que devem ser ordenadas e aplica o algoritmo de ordenamento em cada uma delas.

## Repositório Eleições por Cargo _([lib/tse/processors.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/tse/processors.py))_
- `StepOutputProcessor` implementa os algoritmos de agregação, filtragem e ordenamento
- `CsvOutputProcessor` estende `StepOutputProcessor` e implementa o retorno no formato CSV
- `DataTableOutputProcessor` estende `StepOutputProcessor` e implementa o retorno no formato JSON
- `GzipOutputProcessor` estende `CsvOutputProcessor` e implementa o retorno no formato Gzip
### Tratamento de Dados
No caso do cargo presidente foi necessário sobrescrever a coluna _NUMERO_PARTIDO_ com o valor da _NUMERO_CANDIDATO_, pois dentro do repositório este valor estava incoerente.

## Repositório Resultados da Eleição _([lib/votos/processors.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/votos/processors.py))_
- `VotosMunOutputProcessor` implementa os algoritmos de agregação, filtragem e ordenamento
- `VotosMunCsvOutputProcessor` estende `VotosMunOutputProcessor` e implementa o retorno no formato CSV
- `VotosMunDataTableOutputProcessor` estende `VotosMunOutputProcessor` e implementa o retorno no formato JSON
- `VotosMunGzipOutputProcessor` estende `VotosMunCsvOutputProcessor` e implementa o retorno no formato Gzip
### Agregação Regional - Votação Seção
Para esta agregação ser implementada, o pipeline teve que ser alterado para: 

`join com tabela de regiões > filtragem > ordenamento`

Como os dados lidos do repositório não continham os dados das regiões (Código-Macro, Nome-Macro, etc), foi necessário efetuar o processo de join dessas duas tabelas. Este passo substitui o passo padrão de agregação.

## Repositório Candidatos _([lib/candidatos/processors.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/candidatos/processors.py))_
- `CandidatosStepProcessor` implementa os algoritmos de agregação, filtragem e ordenamento
- `CandidatosCsvProcessor` estende `CandidatosStepProcessor` e implementa o retorno no formato CSV
- `CandidatosDataTableProcessor` estende `CandidatosStepProcessor` e implementa o retorno no formato JSON
- `CandidatosGzipProcessor` estende `CandidatosCsvProcessor` e implementa o retorno no formato Gzip

## Repositório Legendas _([lib/legendas/processors.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/legendas/processors.py))_
- `LegendasStepProcessor` implementa os algoritmos de agregação, filtragem e ordenamento
- `LegendasCsvProcessor` estende `LegendasStepProcessor` e implementa o retorno no formato CSV
- `LegendasDataTableProcessor` estende `LegendasStepProcessor` e implementa o retorno no formato JSON
- `LegendasGzipProcessor` estende `LegendasCsvProcessor` e implementa o retorno no formato Gzip

