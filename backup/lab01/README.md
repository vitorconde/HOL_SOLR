# Laboratório 01 - Indexação de Documentos no Solr

## Objetivo
Este laboratório demonstra como indexar documentos no Apache Solr usando a API REST, permitindo que os documentos fiquem disponíveis para consultas posteriores.

## Conteúdo
- **Configuração da conexão**: Setup das variáveis de ambiente e URLs do Solr
- **Preparação de documentos**: Criação de documentos em formato JSON para indexação
- **Indexação via API**: Uso do endpoint `/update/json/docs` para enviar documentos
- **Verificação da indexação**: Consulta para confirmar que os documentos foram indexados corretamente
- **Consultas específicas**: Exemplos de buscas usando diferentes critérios

## Aprendizados
- Estrutura de documentos para indexação no Solr
- Uso da API REST para operações de escrita
- Diferença entre consulta total e consulta específica
- Formato de requisições POST para indexação

## Pré-requisitos
- Laboratório 00 concluído (conexão com Solr funcionando)
- Bibliotecas: `requests`, `json`, `os`
- Conhecimento básico de estrutura JSON

## 📚 Bibliotecas Utilizadas

### **requests** (v2.31.0+)
- **Uso**: Comunicação HTTP com a API REST do Apache Solr
- **Aplicação no laboratório**: Envio de documentos para indexação e consultas de verificação
- **Funções principais**: `requests.post()` para indexação, `requests.get()` para consultas

### **json** (builtin)
- **Uso**: Serialização/desserialização de dados
- **Aplicação no laboratório**: Preparação de documentos no formato JSON para envio ao Solr
- **Funções principais**: `json.dumps()` para converter objetos Python em JSON

### **os** (builtin)
- **Uso**: Acesso a variáveis de ambiente
- **Aplicação no laboratório**: Configuração dos parâmetros de conexão com o servidor Solr
- **Funções principais**: `os.getenv()` para obter configurações de ambiente

## Resultado Esperado
Ao final deste laboratório, você deverá ser capaz de:
- Criar documentos no formato esperado pelo Solr
- Enviar documentos para indexação via API REST
- Verificar que documentos foram indexados
- Realizar consultas específicas nos documentos indexados
