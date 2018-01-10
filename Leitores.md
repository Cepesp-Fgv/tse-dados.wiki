Dentro da pasta `storage` encontram-se os dados carregados do repositório de dados. Eles foram estruturados de forma a otimizar o processo da consulta. Os arquivos de leitura de cada repositório _**lib/{repositorio}/readers.py**_ são responsáveis por implementar a logica de acessos para esses arquivos bem como a sua leitura.

## Repositório Eleições por Cargo _([lib/tse/readers.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/tse/readers.py))_
Neste repositório estruturamos os arquivos da seguinte forma:
- `storage/micro/{ano}/{cargo}/000000_0.gz` Para agregações regionais maiores ou iguais a Micro-Região (Brasil, Macro, Meso e Micro)
- `storage/mun/{ano}/{cargo}/000000_0.gz` Para agregação regional Município
- `storage/munzona/{ano}/{cargo}/000000_0.gz` Para agregação regional Município-Zona ou Zona
- `storage/detalhe/{ano}/{cargo}/000000_0.gz` Para agregação política é Detalhes da Eleição

Quando selecionado votos brancos adicionamos ao pós-processamento os seguintes arquivos:
- `storage/micro/{ano}/{cargo}/brancos/000000_0.gz` Para agregações regionais maiores ou iguais a Micro-Região (Brasil, Macro, Meso e Micro)
- `storage/mun/{ano}/{cargo}/brancos/000000_0.gz` Para agregação regional Município
- `storage/munzona/{ano}/{cargo}/brancos/000000_0.gz` Para agregação regional Município-Zonaou Zona

Quando selecionado votos nulos adicionamos ao pós-processamento os seguintes arquivos:
- `storage/micro/{ano}/{cargo}/nulos/000000_0.gz` Para agregações regionais maiores ou iguais a Micro-Região (Brasil, Macro, Meso e Micro)
- `storage/mun/{ano}/{cargo}/nulos/000000_0.gz` Para agregação regional Município
- `storage/munzona/{ano}/{cargo}/nulos/000000_0.gz` Para agregação regional Município-Zona

## Repositório Resultados da Eleição _([lib/votos/readers.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/votos/readers.py))_
Neste repositório estruturamos os arquivos da seguinte forma:
- `storage/votos/micro/{ano}/{cargo}/000000_0.gz` Para agregações regionais maiores ou iguais a Micro-Região (Brasil, Macro, Meso e Micro)
- `storage/votos/mun/{ano}/{cargo}/000000_0.gz` Para agregação regional Município
- `storage/votos/munzona/{ano}/{cargo}/000000_0.gz` Para agregação regional Município-Zona ou Zona
- `storage/votos/vosec/{ano}/votacao_secao_{ano}_{uf}.gz` Para agregação regional 9 (Votação Seção)

No caso da agregação regional 9 (Votação Seção) foi necessário tornar o campo UF obrigatório na consulta da a estrutura em que os arquivos foi montada.

## Repositório Candidatos _([lib/candidatos/readers.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/candidatos/readers.py))_
Neste repositório estruturamos os arquivos da seguinte forma:
- `storage/candidatos/candidato_{ano}.csv.gz`

## Repositório Legendas _([lib/legendas/readers.py](https://github.com/Cepesp-Fgv/tse-dados/blob/master/CepespDataWeb/lib/legendas/readers.py))_
Neste repositório estruturamos os arquivos da seguinte forma:
- `storage/legendas/{ano}/legendas_{ano}.csv.gz`
- `storage/legendas/{ano}/legendas_{ano}_presidente.csv.gz` Quando o cargo selecionado é _Presidente_


