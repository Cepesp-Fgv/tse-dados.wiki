Cada tipo consulta retorna colunas diferentes. Para que esta funcionalidade fosse implementada foi necessário mapear todos os casos em que as colunas se diferem nos diferentes anos, cargos e agregações.

Esta lógica é implementada para cada repositório no arquivo _**lib/{repositorio}/columns.py**_.
(Para mais informações da estrutura básica leia [Estrutura do Projeto](Estrutura))

## Repositório Eleições por Cargo _([lib/tse/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/tse/columns.py))_
Neste caso a padronização das colunas foi feita no pré-processamento dos arquivos. 
Logo só foi necessário dividir as colunas por agregação política e agregação regional

### Agregação Política - Candidato
_Base Padrão_
 - ANO_ELEICAO
 - NUM_TURNO
 - DESCRICAO_ELEICAO
 - SIGLA_UE
 - DESCRICAO_UE
 - CODIGO_CARGO
 - DESCRICAO_CARGO
 - NOME_CANDIDATO
 - NUMERO_CANDIDATO
 - CPF_CANDIDATO
 - NOME_URNA_CANDIDATO
 - COD_SITUACAO_CANDIDATURA
 - DES_SITUACAO_CANDIDATURA
 - NUMERO_PARTIDO
 - SIGLA_PARTIDO
 - NOME_PARTIDO
 - CODIGO_LEGENDA
 - SIGLA_LEGENDA
 - COMPOSICAO_LEGENDA
 - NOME_LEGENDA
 - CODIGO_OCUPACAO
 - DESCRICAO_OCUPACAO
 - DATA_NASCIMENTO
 - NUM_TITULO_ELEITORAL_CANDIDATO
 - IDADE_DATA_ELEICAO
 - CODIGO_SEXO
 - DESCRICAO_SEXO
 - COD_GRAU_INSTRUCAO
 - DESCRICAO_GRAU_INSTRUCAO
 - CODIGO_ESTADO_CIVIL
 - DESCRICAO_ESTADO_CIVIL
 - CODIGO_COR_RACA
 - DESCRICAO_COR_RACA
 - CODIGO_NACIONALIDADE
 - DESCRICAO_NACIONALIDADE
 - SIGLA_UF_NASCIMENTO
 - COD_MUN_TSE_NASCIMENTO
 - NOME_MUNICIPIO_NASCIMENTO
 - DESPESA_MAX_CAMPANHA
 - COD_SIT_TOT_TURNO
 - DESC_SIT_TOT_TURNO
 - NM_EMAIL
 - TIPO_LEGENDA
 - SIGLA_COLIGACAO
 - NOME_COLIGACAO
 - COMPOSICAO_COLIGACAO
 - QTDE_VOTOS



### Agregação Política - Legenda
_Base Padrão_
 - ANO_ELEICAO
 - NUM_TURNO
 - DESCRICAO_ELEICAO
 - SIGLA_UE
 - DESCRICAO_UE
 - CODIGO_CARGO
 - DESCRICAO_CARGO
 - NUMERO_PARTIDO
 - SIGLA_PARTIDO
 - NOME_PARTIDO
 - QTDE_VOTOS

### Agregação Política - Coligação
_Base Padrão_
 - ANO_ELEICAO
 - NUM_TURNO
 - DESCRICAO_ELEICAO
 - SIGLA_UE
 - DESCRICAO_UE
 - CODIGO_CARGO
 - DESCRICAO_CARGO
 - SIGLA_COLIGACAO
 - NOME_COLIGACAO
 - COMPOSICAO_COLIGACAO
 - QTDE_VOTOS

### Agregação Política - Detalhes da Eleição
_Base Padrão_
 - ANO_ELEICAO
 - NUM_TURNO
 - DESCRICAO_ELEICAO
 - SIGLA_UE
 - DESCRICAO_UE
 - CODIGO_CARGO
 - DESCRICAO_CARGO
 - SIGLA_COLIGACAO
 - NOME_COLIGACAO
 - COMPOSICAO_COLIGACAO
 - QTDE_VOTOS

### Agregações Regionais
Para agregar em determinada agregação regional, só é necessário _**Adicionar**_ ou _**Remover**_ algumas colunas da _**Base Padrão**_ (Agregação Regional - Brasil)

#### Agregação Regional - Macro-Região
_Adicionar_
- CODIGO_MACRO
- NOME_MACRO
#### Agregação Regional - UF
_Adicionar_
- UF
- NOME_UF
#### Agregação Regional - Meso Região
_Adicionar_
- CODIGO_MESO
- NOME_MESO

#### Agregação Regional - Micro Região
_Adicionar_
- CODIGO_MICRO
- NOME_MICRO

#### Agregação Regional - Município
_Adicionar_
- COD_MUN_TSE
- COD_MUN_IBGE
- NOME_MUNICIPIO

#### Agregação Regional - Município-Zona
_Adicionar_
- NUM_ZONA

#### Agregação Regional - Zona
_Remover_
- COD_MUN_TSE
- COD_MUN_IBGE
- NOME_MUNICIPIO

_Adicionar_
- NUM_ZONA

### Sobre as Agregações Regionais Zona e Município-Zona
A coluna NUM_ZONA é um número inteiro e não único para cada zona. Uma Zona pode conter muitos ou nenhum município e um Município pode conter muitas ou nenhuma Zona. São Paulo, por exemplo, possui 35 zonas; enquanto no Acre existem zonas agregando 4 municípios. Esse relacionamento complexo foi o que tornou essas agregações mais difíceis de se organizar.

## Repositório Resultados da Eleição _([lib/votos/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/votos/columns.py))_
Neste caso a padronização das colunas foi feita no pré-processamento dos arquivos. Logo só foi necessário dividir as colunas por agregação regional.

Como não existe agregação política nessa consulta, só existe uma _**Base Padrão**_ para as colunas. O processo para as [Agregações Regionais](#agrega%C3%A7%C3%B5es-regionais) se repete.

_Base Padrão_
 - DATA_GERACAO
 - HORA_GERACAO
 - ANO_ELEICAO
 - SIGLA_UE
 - NUM_TURNO
 - DESCRICAO_ELEICAO
 - CODIGO_CARGO
 - DESCRICAO_CARGO
 - NUMERO_CANDIDATO
 - QTDE_VOTOS

## Repositório Candidatos _([lib/candidatos/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/candidatos/columns.py))_
Neste caso a padronização das colunas foi feita no pré-processamento dos arquivos. Logo só existe uma única lista de colunas.

 - DATA_GERACAO
 - HORA_GERACAO
 - ANO_ELEICAO
 - NUM_TURNO
 - DESCRICAO_ELEICAO
 - SIGLA_UF
 - SIGLA_UE
 - DESCRICAO_UE
 - CODIGO_CARGO
 - DESCRICAO_CARGO
 - NUMERO_PARTIDO
 - SIGLA_PARTIDO
 - NOME_CANDIDATO
 - NUMERO_CANDIDATO
 - CPF_CANDIDATO
 - NOME_URNA_CANDIDATO
 - COD_SITUACAO_CANDIDATURA
 - DES_SITUACAO_CANDIDATURA
 - NOME_PARTIDO
 - CODIGO_LEGENDA
 - SIGLA_LEGENDA
 - COMPOSICAO_LEGENDA
 - NOME_COLIGACAO
 - CODIGO_OCUPACAO
 - DESCRICAO_OCUPACAO
 - DATA_NASCIMENTO
 - NUM_TITULO_ELEITORAL_CANDIDATO
 - IDADE_DATA_ELEICAO
 - CODIGO_SEXO
 - DESCRICAO_SEXO
 - COD_GRAU_INSTRUCAO
 - DESCRICAO_GRAU_INSTRUCAO
 - CODIGO_ESTADO_CIVIL
 - DESCRICAO_ESTADO_CIVIL
 - CODIGO_COR_RACA*
 - DESCRICAO_COR_RACA*
 - CODIGO_NACIONALIDADE
 - DESCRICAO_NACIONALIDADE
 - SIGLA_UF_NASCIMENTO
 - CODIGO_MUNICIPIO_NASCIMENTO
 - NOME_MUNICIPIO_NASCIMENTO
 - DESPESA_MAX_CAMPANHA
 - COD_SIT_TOT_TURNO
 - DESC_SIT_TOT_TURNO
 - EMAIL_CANDIDATO*


*Foi aplicada uma [correção](https://github.com/Cepesp-Fgv/tse-dados/blob/5ed7b2248ac22cf3a029cb2068e793933342b427/CepespDataWeb/lib/candidatos/readers.py#L46) para garantir a padronização das colunas no decorrer dos anos. As colunas CODIGO_COR_RACA e DESCRICAO_COR_RACA só passam a existir nos anos posteriores à 2014 e a coluna EMAIL_CANDIDATO só passa a existir a partir de 2010

## Repositório Legendas _([lib/legendas/columns.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/legendas/columns.py))_
Neste caso a padronização das colunas foi feita no pré-processamento dos arquivos. Logo só existe uma única lista de colunas.

 - DATA_GERACAO
 - HORA_GERACAO
 - ANO_ELEICAO
 - NUM_TURNO
 - DESCRICAO_ELEICAO
 - SIGLA_UF
 - SIGLA_UE
 - CODIGO_CARGO
 - DESCRICAO_CARGO
 - TIPO_LEGENDA
 - NUMERO_PARTIDO
 - SIGLA_PARTIDO
 - NOME_PARTIDO
 - SIGLA_COLIGACAO
 - NOME_COLIGACAO
 - COMPOSICAO_COLIGACAO
 - SEQUENCIAL_COLIGACAO*

*Uma [correção](https://github.com/Cepesp-Fgv/tse-dados/blob/5ed7b2248ac22cf3a029cb2068e793933342b427/CepespDataWeb/lib/legendas/readers.py#L34) foi aplicada para padronizar a coluna SEQUENCIAL_COLIGACAO, pois ela está presente nos arquivos do repositório como SEQUENCIA_COLIGACAO (faltando um L na palavra SEQUENCIAL)

### Ordem das colunas
A ordem em que as colunas são especificadas influencia na ordem do arquivo final, elas foram organizadas de modo em que o ano da eleição é o primeiro dado, logo em seguida exibimos as colunas com os dados da agregação regional e/ou política quando disponíveis e por fim os dados da votação, candidato ou legenda selecionada.