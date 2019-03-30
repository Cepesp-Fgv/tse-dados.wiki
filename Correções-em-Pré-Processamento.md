# Pré processamento
Antes exportar os arquivos para o AWS Athenas, os dados do TSE passam por um longo processo de tratamento onde são aplicadas diversas correções em vários arquivos. Cada correção visa resolver um único problema de cada vez e sempre focado no ano do problema. Na base de dados de candidatos, por exemplo, nos anos anteriores a 2014 não existia o campo CODIGO_COR_RACA. Afim de padronizar os arquivos adicionamos a coluna nos anos anteriores [(Veja a correção)](https://github.com/Cepesp-Fgv/tse-dados/wiki/Corre%C3%A7%C3%B5es-em-Pr%C3%A9-Processamento#corrigir-c%C3%B3digo-cor-ra%C3%A7a).
Abaixo, você poderá ver cada correção aplicada.

## Adicionar Cargos Extras (2014)
* Anos afetados: 2014
* Bases afetadas: candidatos

**Correção**: Para corrigir os candidatos faltantes, geramos uma base separada a combinamos no arquivo principal
```python
def apply(self, df):
    df = df.append(self.candidatos_extras, ignore_index=True, verify_integrity=True)

    return df
```

**Teste**: Procuramos pelos novos candidatos e realizamos consultas. Esse número deve ser maior que zero.
```python
def test(self, client):
    df_2 = client.get_candidates(year=2014, job=2)
    df_4 = client.get_candidates(year=2014, job=4)
    df_9 = client.get_candidates(year=2014, job=9)
    df_10 = client.get_candidates(year=2014, job=10)

    assert len(df_2) > 0, "empty vice-president"
    assert len(df_4) > 0, "empty vice-governor"
    assert len(df_9) > 0, "empty 1st substitute"
    assert len(df_10) > 0, "empty 2st substitute"
```

## Correção Descrição Eleição (2014)
* Anos afetados: 2014
* Bases afetadas: votos, candidatos, legendas

**Correção**: Substituímos todas as versões encontradas de descrição por uma nova e padronizada
```python
descriptions = [
     "ELEIÇÕES GERAIS 2014",
     "Eleições Gerais 2014",
     "ELEICOES"
]

def apply(self, df: pd.DataFrame):
    for desc in self.descriptions:
        df.at[df["DESCRICAO_ELEICAO"] == desc, "DESCRICAO_ELEICAO"] = "Eleicoes Gerais 2014"

    return df
```

**Teste**: Procuramos se existe resultado com a nova descrição eleição em todas as bases
```python
def _count_df(self, df):
    total = 0
    for desc in self.descriptions:
        total += len(df[df['DESCRICAO_ELEICAO'] == desc])

    return total

def test(self, client):
    for j in [1, 3, 5, 6, 7, 8]:
        cand_df = client.get_candidates(year=2014, job=j)
        legendas_df = client.get_coalitions(year=2014, job=j)
        votos_df = client.get_votes(year=2014, job=j, regional_aggregation=0,
                                    columns=['DESCRICAO_ELEICAO', 'QTDE_VOTOS'])

        assert self._count_df(cand_df) == 0, "candidatos, 2014, job %d" % j
        assert self._count_df(legendas_df) == 0, "legendas, 2014, job %d" % j
        assert self._count_df(votos_df) == 0, "votos, 2014, job %d" % j

    for j in [2, 4, 9, 10]:
        cand_df = client.get_candidates(year=2014, job=j)
        legendas_df = client.get_coalitions(year=2014, job=j)

        assert self._count_df(cand_df) == 0, "candidatos, 2014, job %d" % j
        assert self._count_df(legendas_df) == 0, "legendas, 2014, job %d" % j
```

## Correção SEQUENCIA_COLIGACAO 2014
* Anos afetados: 2014
* Bases afetadas: legendas (NOT legendas_presidente)

**Correção**: SEQUENCIA_COLIGACAO deve ser igual ao CODIGO_COLIGACAO e TIPO_LEGENDA ao SIGLA_COLIGACAO
```python
def apply(self, df: pd.DataFrame):
    df.loc[df['SEQUENCIA_COLIGACAO'] == '#NE#', 'SEQUENCIA_COLIGACAO'] = df['CODIGO_COLIGACAO']
    df.loc[df['TIPO_LEGENDA'] == 'PARTIDO ISOLADO', 'NOME_COLIGACAO'] = df['SIGLA_COLIGACAO']

    return df
```

**Teste**: Procuramos se ainda existe algum NOME_COLIGACAO ou SEQUENCIA_COLIGACAO vazio
```python
    def test(self, client):
        df = client.get_legendas(year=2014, job=3, columns=['SEQUENCIAL_COLIGACAO'])
        df = df[df['TIPO_LEGENDA'] == 'PARTIDO ISOLADO']

        assert len(df[df['NOME_COLIGACAO'] == '#NE#']) == 0, "wrong NOME_COLIGACAO"
        assert len(df[df['SEQUENCIA_COLIGACAO'] == '#NE#']) == 0, "wrong SEQUENCIAL_COLIGACAO"
```

## Corrigir Código Cor Raça
Anos afetados: 2012, 2010, 2008, 2006, 2004, 2002, 2000, 1998
Bases afetadas: candidatos

**Correção**: Nos anos anteriores a 2014, não existiam as colunas CODIGO_COR_RACA e DESCRICAO_COR_RACA. A correção visa padronizar as colunas no decorrer dos anos.
```python
def apply(self, df: pd.DataFrame):
    df["CODIGO_COR_RACA"] = "-1"
    df["DESCRICAO_COR_RACA"] = "#NE#"

    return df
```

## Corrigir Email Candidato
* Anos afetados: 2010, 2008, 2006, 2004, 2002, 2000, 1998
* Bases afetadas: candidatos

**Correção**: Nos anos anteriores a 2012, não existia a coluna EMAIL_CANDIDATO. A correção visa padronizar as colunas no decorrer dos anos.
```python
def apply(self, df: pd.DataFrame):
    df["EMAIL_CANDIDATO"] = "#NE#"

    return df
```

## Correção Descrição Eleição (2010)
* Anos afetados: 2010
* Bases afetadas: votos, candidatos, legendas

**Correção**: Substituímos todas as versões encontradas de descrição por uma nova e padronizada
```python
descriptions = [
     "ELEIÇÕES 2010",
     "ELEICOES"
]

def apply(self, df: pd.DataFrame):
    for desc in self.descriptions:
        df.at[df["DESCRICAO_ELEICAO"] == desc, "DESCRICAO_ELEICAO"] = "Eleicoes Gerais 2010"

    return df
```

**Teste**: Procuramos se existe resultado com a nova descrição eleição em todas as bases
```python
def _count_df(self, df):
    total = 0
    for desc in self.descriptions:
        total += len(df[df['DESCRICAO_ELEICAO'] == desc])

    return total

def test(self, client):
    for j in [1, 3, 5, 6, 7, 8]:
        cand_df = client.get_candidates(year=2010, job=j)
        legendas_df = client.get_coalitions(year=2010, job=j)
        votos_df = client.get_votes(year=2010, job=j, regional_aggregation=0,
                                    columns=['DESCRICAO_ELEICAO', 'QTDE_VOTOS'])

        assert self._count_df(cand_df) == 0, "candidatos, 2010, job %d" % j
        assert self._count_df(legendas_df) == 0, "legendas, 2010, job %d" % j
        assert self._count_df(votos_df) == 0, "votos, 2010, job %d" % j

    for j in [2, 4, 9, 10]:
        cand_df = client.get_candidates(year=2010, job=j)
        legendas_df = client.get_coalitions(year=2010, job=j)

        assert self._count_df(cand_df) == 0, "candidatos, 2010, job %d" % j
        assert self._count_df(legendas_df) == 0, "legendas, 2010, job %d" % j
```

## Correção SEQUENCIA_COLIGACAO 2010
* Anos afetados: 2010
* Bases afetadas: legendas

**Correção**: Usamos a base de candidatos para padronizar a base de legendas
```python
def apply(self, df: pd.DataFrame):
    if len(df[df['CODIGO_CARGO'] == '1']) > 0:
        cand = pd.read_csv(self.cand_2010_path, sep=';', dtype=str).set_index(self.idx)

        before = len(df)

        df = df.set_index(self.idx)
        df = df.merge(cand, left_index=True, right_index=True).reset_index()
        df = resolve_conflicts(df)
        df['SEQUENCIA_COLIGACAO'] = df['CODIGO_LEGENDA']
        df = df[self.columns]

        if len(df) > before:
            raise Exception('Duplicating values')

    return df
```

**Teste**: Procuramos se ainda existe algum NOME_COLIGACAO ou SEQUENCIA_COLIGACAO vazio
```python
def test(self, client):
    df = client.get_legendas(year=2010, job=1, columns=['SEQUENCIAL_COLIGACAO'])
    df.SEQUENCIAL_COLIGACAO = pd.to_numeric(df['SEQUENCIAL_COLIGACAO'], errors='coerce')

    assert len(df[df['SEQUENCIAL_COLIGACAO'] > 0][df['SEQUENCIAL_COLIGACAO'] < 10000]) == 0, "wrong SEQUENCIAL_COLIGACAO"
```

## Correção Título de Eleitor e CPF
* Anos afetados: 2018, 2016, 2014, 2012, 2010, 2008, 2006, 2004, 2002, 2000, 1998
* Bases afetadas: candidatos

**Correção**: Padronizamos o número de dígitos do título de eleitor e CPF
```python
titulo = 'NUM_TITULO_ELEITORAL_CANDIDATO'
cpf = 'CPF_CANDIDATO'

def apply(self, df: pd.DataFrame):
    df.at[df[self.titulo] != '#NULO#', self.titulo] = df[self.titulo].str.zfill(12)
    df.at[df[self.cpf] != '#NULO#', self.cpf] = df[self.cpf].str.zfill(11)

    return df
```

## Correção COD_MUN_TSE
* Anos afetados: 2018, 2016, 2014, 2012, 2010, 2008, 2006, 2004, 2002, 2000, 1998
* Bases afetadas: votos

**Correção**: Padronizamos o número de dígitos do COD_MUN_TSE
```python
def apply(self, df: pd.DataFrame):
    df['COD_MUN_TSE'] = df['COD_MUN_TSE'].str.zfill(5)

    return df
```

## Corrigir Sequencia Coligação (2014)
* Anos afetados: 2014
* Bases afetadas: legendas

**Correção**: No ano 2014 existe uma coluna chamada CODIGO_COLIGACAO que já possui o sequencial correto nos casos de partido isolados. Nesse caso, para corrigir, bastou somente fundir os dados das colunas SEQUENCIA_COLIGACAO e CODIGO_COLIGACAO.
```python
def apply(self, df: pd.DataFrame):
    df.loc[df['SEQUENCIA_COLIGACAO'] == '#NE#', 'SEQUENCIA_COLIGACAO'] = df['CODIGO_COLIGACAO']
    df.loc[df['TIPO_LEGENDA'] == 'PARTIDO ISOLADO', 'NOME_COLIGACAO'] = df['SIGLA_COLIGACAO']

    return df
```

**Teste**: Checamos se ainda existe NOME_COLIGACAO ou SEQUENCIAL_COLIGACAO com valor #NE#
```python
def test(self, client):
    df = client.get_coalitions(year=2014, job=3, columns=['SEQUENCIAL_COLIGACAO'])
    df = df[df['TIPO_LEGENDA'] == 'PARTIDO ISOLADO']

    assert len(df[df['NOME_COLIGACAO'] == '#NE#']) == 0, "wrong NOME_COLIGACAO"
    assert len(df[df['SEQUENCIAL_COLIGACAO'] == '#NE#']) == 0, "wrong SEQUENCIAL_COLIGACAO"
```

## Corrigir Sequencia Coligação (2010)
* Anos afetados: 2010
* Bases afetadas: legendas

**Correção**: No ano 2010, não existia coluna CODIGO_COLIGACAO. Nesse caso, a única solução possível é aplicar um join da legenda com os candidatos e extrair o CODIGO_LEGENDA para o SEQUENCIA_COLIGACAO

```python
idx = ['ANO_ELEICAO', 'NUM_TURNO', 'CODIGO_CARGO', 'NUMERO_PARTIDO']

def apply(self, df: pd.DataFrame):
    if len(df[df['CODIGO_CARGO'] == '1']) > 0:
        cand = pd.read_csv(self.cand_2010_path, sep=';', dtype=str).set_index(self.idx)
        df = df.set_index(self.idx)
        df = df.merge(cand, left_index=True, right_index=True).reset_index()
        df = resolve_conflicts(df)
        df['SEQUENCIA_COLIGACAO'] = df['CODIGO_LEGENDA']
        df = df[self.columns]

        return df
```

**Teste**: Checamos se existe SEQUENCIAL_COLIGACAO entre 0 e 10000, pois as SEQUENCIAL_COLIGACAO devem ser números acima de 6 dígitos.
```python
def test(self, client):
    df = client.get_coalitions(year=2010, job=1, columns=['SEQUENCIAL_COLIGACAO'])
    df.SEQUENCIAL_COLIGACAO = pd.to_numeric(df['SEQUENCIAL_COLIGACAO'], errors='coerce')

    assert len(df[df['SEQUENCIAL_COLIGACAO'] > 0][df['SEQUENCIAL_COLIGACAO'] < 10000]) == 0, "wrong SEQUENCIAL_COLIGACAO"
```

## Corrigir COMPOSICAO_LEGENDA (2006)
* Anos afetados: 2006
* Bases afetadas: candidatos

**Correção**: A correção visa padronizar o COMPOSICAO_LEGENDA da base de candidatos usando a base de legendas
```python
def apply(self, df):
    leg = pd.read_csv(self.leg_path, sep=';', dtype=str, low_memory=False)\
        .append(pd.read_csv(self.leg_presidente_path, sep=';', dtype=str, low_memory=False))

    idx = ["ANO_ELEICAO", "CODIGO_CARGO", "NUMERO_PARTIDO", "SIGLA_UE"]
    columns = df.columns.tolist()
    
    leg = leg.drop_duplicates(idx)

    before = len(df)
    df = df.set_index(idx)
    df = df.merge(leg.set_index(idx), how='left', left_index=True, right_index=True).reset_index()

    df['COMPOSICAO_LEGENDA'] = df['COMPOSICAO_COLIGACAO']
    df['CODIGO_LEGENDA'] = df['SEQUENCIA_COLIGACAO']
    df['SIGLA_LEGENDA'] = df['SIGLA_PARTIDO_y']
    df['SIGLA_PARTIDO_x'] = df['SIGLA_PARTIDO_y']
    df['NOME_COLIGACAO_x'] = df['NOME_COLIGACAO_y']
    df = resolve_conflicts(df)

    after = len(df)
    if after > before:
        raise Exception(f'Duplicating Values {after - before}')

    return df[columns]
```

## Padronizar COD_SIT_TOT_TURNO (1998)
* Anos afetados: 1998
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '206'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '309'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '502'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7', 'COD_SIT_TOT_TURNO'] = '7010'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8', 'COD_SIT_TOT_TURNO'] = '8011'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'COD_SIT_TOT_TURNO'] = '9012'  # 9 -> 12

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '206', 'COD_SIT_TOT_TURNO'] = '6'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '309', 'COD_SIT_TOT_TURNO'] = '9'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '502', 'COD_SIT_TOT_TURNO'] = '2'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7010', 'COD_SIT_TOT_TURNO'] = '10'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8011', 'COD_SIT_TOT_TURNO'] = '11'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9012', 'COD_SIT_TOT_TURNO'] = '12'  # 9 -> 12

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2000)
* Anos afetados: 2000
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '206'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '309'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '502'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7', 'COD_SIT_TOT_TURNO'] = '7010'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8', 'COD_SIT_TOT_TURNO'] = '8011'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'COD_SIT_TOT_TURNO'] = '9012'  # 9 -> 12
    df.loc[df['COD_SIT_TOT_TURNO'] == '10', 'COD_SIT_TOT_TURNO'] = '1016'  # 10 -> 16

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '206', 'COD_SIT_TOT_TURNO'] = '6'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '309', 'COD_SIT_TOT_TURNO'] = '9'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '502', 'COD_SIT_TOT_TURNO'] = '2'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7010', 'COD_SIT_TOT_TURNO'] = '10'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8011', 'COD_SIT_TOT_TURNO'] = '11'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9012', 'COD_SIT_TOT_TURNO'] = '12'  # 9 -> 12
    df.loc[df['COD_SIT_TOT_TURNO'] == '1016', 'COD_SIT_TOT_TURNO'] = '16'  # 10 -> 16

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2002)
* Anos afetados: 2002
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    df.loc[df['COD_SIT_TOT_TURNO'] == '-3', 'COD_SIT_TOT_TURNO'] = '-1'  # -3 -> -1

    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '206'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '309'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '502'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7', 'COD_SIT_TOT_TURNO'] = '7010'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8', 'COD_SIT_TOT_TURNO'] = '8011'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'COD_SIT_TOT_TURNO'] = '9012'  # 9 -> 12

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '206', 'COD_SIT_TOT_TURNO'] = '6'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '309', 'COD_SIT_TOT_TURNO'] = '9'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '502', 'COD_SIT_TOT_TURNO'] = '2'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7010', 'COD_SIT_TOT_TURNO'] = '10'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8011', 'COD_SIT_TOT_TURNO'] = '11'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9012', 'COD_SIT_TOT_TURNO'] = '12'  # 9 -> 12

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2004)
* Anos afetados: 2004
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    df.loc[df['COD_SIT_TOT_TURNO'] == '-3', 'COD_SIT_TOT_TURNO'] = '-1'  # -3 -> -1

    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '206'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '309'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '502'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7', 'COD_SIT_TOT_TURNO'] = '7010'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8', 'COD_SIT_TOT_TURNO'] = '8011'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'COD_SIT_TOT_TURNO'] = '9012'  # 9 -> 12

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '206', 'COD_SIT_TOT_TURNO'] = '6'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '309', 'COD_SIT_TOT_TURNO'] = '9'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '502', 'COD_SIT_TOT_TURNO'] = '2'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7010', 'COD_SIT_TOT_TURNO'] = '10'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8011', 'COD_SIT_TOT_TURNO'] = '11'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9012', 'COD_SIT_TOT_TURNO'] = '12'  # 9 -> 12

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2006)
* Anos afetados: 2006
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '206'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '309'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '502'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7', 'COD_SIT_TOT_TURNO'] = '7010'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8', 'COD_SIT_TOT_TURNO'] = '8011'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'COD_SIT_TOT_TURNO'] = '9012'  # 9 -> 12

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '206', 'COD_SIT_TOT_TURNO'] = '6'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '309', 'COD_SIT_TOT_TURNO'] = '9'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '502', 'COD_SIT_TOT_TURNO'] = '2'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7010', 'COD_SIT_TOT_TURNO'] = '10'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8011', 'COD_SIT_TOT_TURNO'] = '11'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9012', 'COD_SIT_TOT_TURNO'] = '12'  # 9 -> 12

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2008)
* Anos afetados: 2008
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '206'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '309'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '502'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7', 'COD_SIT_TOT_TURNO'] = '7010'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8', 'COD_SIT_TOT_TURNO'] = '8011'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'COD_SIT_TOT_TURNO'] = '9012'  # 9 -> 12
    df.loc[df['COD_SIT_TOT_TURNO'] == '10', 'COD_SIT_TOT_TURNO'] = '1015'  # 10 -> 15

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '206', 'COD_SIT_TOT_TURNO'] = '6'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '309', 'COD_SIT_TOT_TURNO'] = '9'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '502', 'COD_SIT_TOT_TURNO'] = '2'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7010', 'COD_SIT_TOT_TURNO'] = '10'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8011', 'COD_SIT_TOT_TURNO'] = '11'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9012', 'COD_SIT_TOT_TURNO'] = '12'  # 9 -> 12
    df.loc[df['COD_SIT_TOT_TURNO'] == '1015', 'COD_SIT_TOT_TURNO'] = '15'  # 10 -> 15

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2010)
* Anos afetados: 2010
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '206'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '309'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '502'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7', 'COD_SIT_TOT_TURNO'] = '7010'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8', 'COD_SIT_TOT_TURNO'] = '8011'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'COD_SIT_TOT_TURNO'] = '9012'  # 9 -> 12
    df.loc[df['COD_SIT_TOT_TURNO'] == '10', 'COD_SIT_TOT_TURNO'] = '1015'  # 10 -> 15
    df.loc[df['COD_SIT_TOT_TURNO'] == '11', 'COD_SIT_TOT_TURNO'] = '1113'  # 11 -> 13
    df.loc[df['COD_SIT_TOT_TURNO'] == '12', 'COD_SIT_TOT_TURNO'] = '1214'  # 12 -> 14

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '206', 'COD_SIT_TOT_TURNO'] = '6'  # 2 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '309', 'COD_SIT_TOT_TURNO'] = '9'  # 3 -> 9
    df.loc[df['COD_SIT_TOT_TURNO'] == '502', 'COD_SIT_TOT_TURNO'] = '2'  # 5 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5
    df.loc[df['COD_SIT_TOT_TURNO'] == '7010', 'COD_SIT_TOT_TURNO'] = '10'  # 7 -> 10
    df.loc[df['COD_SIT_TOT_TURNO'] == '8011', 'COD_SIT_TOT_TURNO'] = '11'  # 8 -> 11
    df.loc[df['COD_SIT_TOT_TURNO'] == '9012', 'COD_SIT_TOT_TURNO'] = '12'  # 9 -> 12
    df.loc[df['COD_SIT_TOT_TURNO'] == '1015', 'COD_SIT_TOT_TURNO'] = '15'  # 10 -> 15
    df.loc[df['COD_SIT_TOT_TURNO'] == '1113', 'COD_SIT_TOT_TURNO'] = '13'  # 11 -> 13
    df.loc[df['COD_SIT_TOT_TURNO'] == '1214', 'COD_SIT_TOT_TURNO'] = '14'  # 12 -> 14

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2012)
* Anos afetados: 2012
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '203'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '302'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '506'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '203', 'COD_SIT_TOT_TURNO'] = '3'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '302', 'COD_SIT_TOT_TURNO'] = '2'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '506', 'COD_SIT_TOT_TURNO'] = '6'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2014)
* Anos afetados: 2014
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '203'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '302'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '506'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '203', 'COD_SIT_TOT_TURNO'] = '3'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '302', 'COD_SIT_TOT_TURNO'] = '2'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '506', 'COD_SIT_TOT_TURNO'] = '6'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2016)
* Anos afetados: 2016
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '203'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '302'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '506'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '203', 'COD_SIT_TOT_TURNO'] = '3'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '302', 'COD_SIT_TOT_TURNO'] = '2'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '506', 'COD_SIT_TOT_TURNO'] = '6'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5

    return apply_description(df)
```

## Padronizar COD_SIT_TOT_TURNO (2018)
* Anos afetados: 2018
* Bases afetadas: candidatos

**Correção**: Padronizar o COD_SIT_TOT_TURNO
```python
def apply(self, df: pd.DataFrame):
    # Move all COD to AUX
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'COD_SIT_TOT_TURNO'] = '203'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'COD_SIT_TOT_TURNO'] = '302'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'COD_SIT_TOT_TURNO'] = '506'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'COD_SIT_TOT_TURNO'] = '605'  # 6 -> 5

    # Apply COD changes
    df.loc[df['COD_SIT_TOT_TURNO'] == '203', 'COD_SIT_TOT_TURNO'] = '3'  # 2 -> 3
    df.loc[df['COD_SIT_TOT_TURNO'] == '302', 'COD_SIT_TOT_TURNO'] = '2'  # 3 -> 2
    df.loc[df['COD_SIT_TOT_TURNO'] == '506', 'COD_SIT_TOT_TURNO'] = '6'  # 5 -> 6
    df.loc[df['COD_SIT_TOT_TURNO'] == '605', 'COD_SIT_TOT_TURNO'] = '5'  # 6 -> 5

    return apply_description(df)
```

## Padronizar DESC_SIT_TOT_TURNO
* Anos afetados: 2018, 2016, 2014, 2012, 2010, 2008, 2006, 2004, 2002, 2000, 1998
* Bases afetadas: candidatos

**Correção**: Padronizar o DESC_SIT_TOT_TURNO
```python
def apply_description(df: pd.DataFrame):
    df.loc[df['COD_SIT_TOT_TURNO'].isnull(), 'COD_SIT_TOT_TURNO'] = '-1'
    df.loc[df['COD_SIT_TOT_TURNO'] == '-1', 'DESC_SIT_TOT_TURNO'] = '#NULO#'
    df.loc[df['COD_SIT_TOT_TURNO'] == '1', 'DESC_SIT_TOT_TURNO'] = 'ELEITO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '2', 'DESC_SIT_TOT_TURNO'] = 'ELEITO POR MEDIA'
    df.loc[df['COD_SIT_TOT_TURNO'] == '3', 'DESC_SIT_TOT_TURNO'] = 'ELEITO POR QP'
    df.loc[df['COD_SIT_TOT_TURNO'] == '4', 'DESC_SIT_TOT_TURNO'] = 'NÃO ELEITO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '5', 'DESC_SIT_TOT_TURNO'] = '2º TURNO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '6', 'DESC_SIT_TOT_TURNO'] = 'SUPLENTE'
    df.loc[df['COD_SIT_TOT_TURNO'] == '9', 'DESC_SIT_TOT_TURNO'] = 'RENÚNCIA/FALECIMENTO/CASSAÇÃO ANTES A ELEIÇÃO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '10', 'DESC_SIT_TOT_TURNO'] = 'RENÚNCIA/FALECIMENTO/CASSAÇÃO APÓS A ELEIÇÃO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '11', 'DESC_SIT_TOT_TURNO'] = 'REGISTRO NEGADO ANTES DA ELEIÇÃO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '12', 'DESC_SIT_TOT_TURNO'] = 'REGISTRO NEGADO APÓS A ELEIÇÃO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '13', 'DESC_SIT_TOT_TURNO'] = 'INDEFERIDO COM RECURSO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '14', 'DESC_SIT_TOT_TURNO'] = 'CASSADO COM RECURSO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '15', 'DESC_SIT_TOT_TURNO'] = 'SUBSTITUÍDO'
    df.loc[df['COD_SIT_TOT_TURNO'] == '16', 'DESC_SIT_TOT_TURNO'] = 'RENÚNCIA/FALECIMENTO COM SUBSTITUIÇÃO'

    return df
```


## Padronizar SIGLA_UE
* Anos afetados: 2018, 2016, 2014, 2012, 2010, 2008, 2006, 2004, 2002, 2000, 1998
* Bases afetadas: votos (exceto ZZ), candidatos, legendas

**Correção**: Padronizar o SIGLA_UE
```python
def apply(self, df):
    df.loc[df.CODIGO_CARGO == '1', 'SIGLA_UE'] = 'BR'
    df.loc[df.CODIGO_CARGO == '3', 'SIGLA_UE'] = df['SIGLA_UF']
    df.loc[df.CODIGO_CARGO == '5', 'SIGLA_UE'] = df['SIGLA_UF']
    df.loc[df.CODIGO_CARGO == '6', 'SIGLA_UE'] = df['SIGLA_UF']
    df.loc[df.CODIGO_CARGO == '7', 'SIGLA_UE'] = df['SIGLA_UF']

    return df
```