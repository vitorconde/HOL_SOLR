# Laboratório 00 - Teste de Conexão com Solr

## Objetivo
Este laboratório verifica a conectividade básica com o servidor Apache Solr e confirma se o core está acessível por meio das consultas REST.

## O que este laboratório faz
- Configura os parâmetros de conexão com Solr
- Testa o endpoint de status
- Executa consultas simples para validar a resposta JSON
- Explica cada etapa do processo de diagnóstico

## Passo a passo
1. Abra o notebook `lab00/00_teste-solr.ipynb`.
2. Confirme as variáveis de ambiente usadas na conexão: `SOLR_HOST`, `SOLR_PORT` e `SOLR_CORE`.
3. Carregue as bibliotecas `requests` e `os`.
4. Envie uma requisição de teste ao Solr para verificar se o servidor responde corretamente.
5. Execute a consulta `*:*` para listar todos os documentos do core.
6. Analise a resposta JSON do Solr, incluindo campos como `response.numFound`, `docs` e `status`.
7. Valide que a resposta contém os dados esperados e que não há erro de conexão.

## Por que cada etapa importa
- A configuração correta evita erros de conexão simples.
- O teste de `ping` ou status confirma que o serviço Solr está rodando.
- A consulta `*:*` é o primeiro passo para verificar se o core responde e retorna dados.
- A inspeção do JSON ajuda a entender o formato dos resultados do Solr.

## Bibliotecas utilizadas
- **requests** para comunicação HTTP com a API REST do Solr
- **os** para ler variáveis de ambiente

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Verificar se o Solr está ativo e acessível
- Executar consultas simples no core
- Interpretar os elementos principais do JSON de resposta
- Diagnosticar problemas básicos de conexão

## Perguntas respondidas
1. **O que este laboratório testa?**
   - Ele testa se o servidor Apache Solr está acessível e se o core configurado responde a consultas.
2. **Qual consulta é usada para validar o core?**
   - Uma consulta genérica `*:*` é usada para retornar todos os documentos e confirmar a resposta do Solr.
3. **Como confirmamos que a conexão está correta?**
   - Confirmamos analisando a resposta JSON e verificando campos como `status` e `response.numFound`.
