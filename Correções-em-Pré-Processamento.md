## Adicionar Cargos Extras (2014)
* Anos afetados: 2014
* Bases afetadas: candidatos

```python
def apply(self, df):
    df = df.append(self.candidatos_extras, ignore_index=True, verify_integrity=True)

    return df
```

## Correção Descrição Eleição (2014)
* Anos afetados: 2014
* Bases afetadas: votos, candidatos, legendas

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

## Correção Descrição Eleição (2010)
* Anos afetados: 2010
* Bases afetadas: votos, candidatos, legendas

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

## Padronização do Código Situação Turno
* Anos afetados: 2014, 2010
* Bases afetadas: candidatos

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

```python
def apply(self, df: pd.DataFrame):
    df.loc[df['SEQUENCIA_COLIGACAO'] == '#NE#', 'SEQUENCIA_COLIGACAO'] = df['CODIGO_COLIGACAO']
    df.loc[df['TIPO_LEGENDA'] == 'PARTIDO ISOLADO', 'NOME_COLIGACAO'] = df['SIGLA_COLIGACAO']

    return df
```

## Corrigir Sequencia Coligação (2010)
* Anos afetados: 2010
* Bases afetadas: legendas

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

## Corrigir Código Cor Raça
Anos afetados: 1998, 2000, 2002, 2004, 2006, 2008, 2010, 2012
Bases afetadas: candidatos

```python
def apply(self, df: pd.DataFrame):
    df["CODIGO_COR_RACA"] = "-1"
    df["DESCRICAO_COR_RACA"] = "#NE#"

    return df
```

## Corrigir Email Candidato
* Anos afetados: 1998, 2000, 2002, 2004, 2006, 2008, 2010
* Bases afetadas: candidatos

```python
def apply(self, df: pd.DataFrame):
    df["EMAIL_CANDIDATO"] = "#NE#"

    return df
```

