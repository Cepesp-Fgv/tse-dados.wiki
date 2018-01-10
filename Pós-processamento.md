Após os arquivos dos repositórios serem lidos e reunidos num único _DataFrame_, é trabalho do pós-processamento agregar filtrar e retornar esses dados no formato solicitado pela aplicação.

Existem 3 formatos de retorno:
 - CSV - Formato de retorno padrão da API Rest
 - Json - Formato de retorno utilizado na pré-visualização da aplicação web
 - Gzip - Uma extensão do formato CSV com o resultado zipado (utilizado pelas APIs internas R e python)