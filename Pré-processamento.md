# Hadoop
O pré-processamento dos dados do respositório do tse foi feito utilizando um conjunto de ferramentas chamada [Apache Hadoop](http://hadoop.apache.org/).

O projeto teve enfase em uma ferramenta do Hadoop chamada [Hive](http://hive.apache.org/). Nela foi possível tratar os dados dos repositórios como tabelas de um banco de dados relacional sem a necessidade de um banco de dados relacional como MySQL, pois os dados ainda estavam na forma de texto.

#### Porque os arquivos se chamam **000000_0.gz**?
Como o Hive gerava outputs com esse nome de arquivo, mantivemos essa nomenclatura para facilitar a estruturação dos resultados, pois uma determinada sql já substituiria o arquivo correto na pasta de saída.