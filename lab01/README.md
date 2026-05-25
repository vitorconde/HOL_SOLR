# Laboratório 01 - Indexação de Documentos no Solr

## Objetivo
Este laboratório mostra como enviar documentos ao Apache Solr usando a API REST e como verificar se a indexação foi concluída com sucesso.

## O que este laboratório faz
- Conecta ao Solr usando as variáveis de ambiente
- Cria documentos no formato JSON aceito pelo Solr
- Envia documentos para o endpoint de indexação
- Verifica se os documentos passaram a existir no índice

## Passo a passo
1. Abra o notebook `lab01/01_teste-indexacao.ipynb`.
2. Revise as configurações de `SOLR_HOST`, `SOLR_PORT` e `SOLR_CORE`.
3. Defina um ou mais documentos de exemplo em formato JSON.
4. Envie os documentos para o Solr via `/update/json/docs`.
5. Realize o commit ou aceite o commit implícito do Solr.
6. Execute uma consulta de verificação buscando os IDs dos documentos indexados.
7. Faça consultas específicas para testar filtros e campos de documento.

## Por que cada etapa importa
- A configuração garante que a requisição chegue ao core certo.
- A criação correta do JSON evita erros de schema no Solr.
- O envio ao endpoint `/update/json/docs` realiza a operação de escrita.
- A verificação confirma que a indexação foi bem sucedida.
- Consultas específicas ajudam a validar campos e valores.

## Bibliotecas utilizadas
- **requests** para enviar dados e consultar o Solr
- **json** para criar o payload no formato correto
- **os** para ler variáveis de ambiente

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Formatar documentos para indexação no Solr
- Enviar um payload JSON ao endpoint de update
- Confirmar a indexação através de consultas
- Entender como validar um documento indexado

## Perguntas respondidas
1. **Qual endpoint é usado para indexar documentos?**
   - O endpoint usado é `/update/json/docs` para enviar documentos em JSON.
2. **Como confirmamos que a indexação funcionou?**
   - Por meio de uma consulta ao Solr que busca os documentos inseridos e verifica seu retorno.
3. **Por que é importante revisar o JSON antes de enviar?**
   - Porque o formato JSON deve corresponder ao schema do Solr e evitar erros de validação.
