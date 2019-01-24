## Adicionar Cargos Extras (2014)
* Anos afetados: 2014
* Bases afetadas: candidatos

**Correção**: Para corrigir os candidatos faltantes, geramos uma base separada a combinamos no arquivo principal
```python
def apply(self, df):
    df = df.append(self.candidatos_extras, ignore_index=True, verify_integrity=True)

    return df
```

**Teste**: Procuramos pelos novos candidatos realizamos consultas. Esse número deve ser maior que zero.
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

## Correção Titulo de Eleitor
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

## Padronização do Código Situação Turno
* Anos afetados: 2014, 2010
* Bases afetadas: candidatos

**Correção**: Substituímos todas os códigos pesquisando pela descrição do código situação turno
```python
def apply(self, df: pd.DataFrame):
    df.at[df["COD_SIT_TOT_TURNO"] == "-1", "DESC_SIT_TOT_TURNO"] = "#NULO#"

    df.at[df["DESC_SIT_TOT_TURNO"] == "ELEITO", "COD_SIT_TOT_TURNO"] = "1"
    df.at[df["COD_SIT_TOT_TURNO"] == "ELEITO POR QP", "COD_SIT_TOT_TURNO"] = "2"
    df.at[df["COD_SIT_TOT_TURNO"] == "ELEITO POR MÉDIA", "COD_SIT_TOT_TURNO"] = "3"
    df.at[df["COD_SIT_TOT_TURNO"] == "NÃO ELEITO", "COD_SIT_TOT_TURNO"] = "4"
    df.at[df["COD_SIT_TOT_TURNO"] == "SUPLENTE", "COD_SIT_TOT_TURNO"] = "5"
    df.at[df["COD_SIT_TOT_TURNO"] == "2º TURNO", "COD_SIT_TOT_TURNO"] = "6"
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

**Correção**: No ano 2010, não existia coluna CODIGO_COLIGACAO, nesse caso a única solução possível é aplica um join da legenda com os candidatos e extrair o CODIGO_LEGENDA para o SEQUENCIA_COLIGACAO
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

