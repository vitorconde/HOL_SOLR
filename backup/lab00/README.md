# Laboratório 00 - Teste de Conexão com Solr

## Objetivo
Este laboratório tem como objetivo verificar a conectividade básica com o servidor Apache Solr e realizar consultas simples para validar que o serviço está funcionando corretamente.

## Conteúdo
- **Conexão com Solr**: Configuração de conexão usando variáveis de ambiente (SOLR_HOST, SOLR_PORT, SOLR_CORE)
- **Consulta básica**: Execução de query `*:*` para retornar todos os documentos
- **Validação de resposta**: Verificação do formato JSON retornado pelo Solr

## Aprendizados
- Como configurar a conexão com um servidor Solr
- Estrutura básica de uma resposta do Solr
- Uso de parâmetros de query simples

## Pré-requisitos
- Servidor Solr rodando em container Docker
- Biblioteca `requests` instalada
- Variáveis de ambiente configuradas (ou valores padrão)

## 📚 Bibliotecas Utilizadas

### **requests** (v2.31.0+)
- **Uso**: Comunicação HTTP com a API REST do Apache Solr
- **Aplicação no laboratório**: Execução de consultas básicas para testar conectividade
- **Funções principais**: `requests.get()` para consultas ao Solr

### **os** (builtin)
- **Uso**: Acesso a variáveis de ambiente
- **Aplicação no laboratório**: Configuração dos parâmetros de conexão (host, port, core)
- **Funções principais**: `os.getenv()` para obter variáveis de ambiente

## Resultado Esperado
Ao final deste laboratório, você deverá ser capaz de:
- Conectar-se ao servidor Solr
- Executar consultas básicas
- Interpretar a estrutura de resposta do Solr
