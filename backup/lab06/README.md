# Laboratório 06 - Consultas Investigativas no Solr

## Objetivo
Este laboratório demonstra técnicas avançadas de busca e filtragem no Apache Solr, incluindo operadores booleanos, busca fuzzy, wildcards, highlight e consultas combinadas para investigações documentais.

## Conteúdo
- **Busca textual livre**: Consultas simples por termos no conteúdo
- **Busca por frase exata**: Localização de expressões completas
- **Operadores booleanos**: Combinação de critérios com AND, OR
- **Busca por campo específico**: Filtros em campos determinados
- **Wildcards**: Busca por prefixos e padrões
- **Busca fuzzy**: Correspondência aproximada para OCR imperfeito
- **Highlight**: Destaque dos termos encontrados nos resultados
- **Filtros combinados**: Consultas complexas com múltiplos critérios
- **Ordenação por score**: Relevância dos resultados
- **Facet**: Análise de distribuição por categorias

## Aprendizados
- Sintaxe avançada de consultas Solr
- Uso de operadores booleanos e wildcards
- Técnicas de busca fuzzy para OCR
- Configuração de highlight
- Combinação de filtros e consultas
- Análise de relevância e score
- Criação de interfaces de busca parametrizadas

## Pré-requisitos
- Laboratórios 00, 01, 02, 03 e 04 concluídos
- Documentos indexados no Solr com entidades extraídas
- Conhecimento básico de sintaxe de busca

## 📚 Bibliotecas Utilizadas

### **requests** (v2.31.0+)
- **Uso**: Comunicação HTTP com a API REST do Apache Solr
- **Aplicação no laboratório**: Execução de consultas investigativas e filtros
- **Funções principais**: `requests.get()` para buscas com diversos parâmetros

### **pandas** (v2.0.0+)
- **Uso**: Manipulação e análise de dados
- **Aplicação no laboratório**: Organização dos resultados em DataFrames para análise
- **Funções principais**: Criação de DataFrames a partir das respostas JSON

### **json** (builtin)
- **Uso**: Serialização/desserialização de dados
- **Aplicação no laboratório**: Processamento das respostas JSON do Solr
- **Funções principais**: Manipulação de estruturas JSON das consultas

### **urllib.parse** (builtin)
- **Uso**: Codificação de URLs e parâmetros
- **Aplicação no laboratório**: Preparação de parâmetros para consultas complexas
- **Funções principais**: `quote_plus()`, `urlencode()` para formatação de URLs

### **os** (builtin)
- **Uso**: Acesso a variáveis de ambiente
- **Aplicação no laboratório**: Configuração dos parâmetros de conexão com Solr
- **Funções principais**: `os.getenv()` para obter configurações

## Resultado Esperado
Ao final deste laboratório, você deverá ser capaz de:
- Executar consultas complexas no Solr
- Utilizar operadores booleanos e wildcards
- Implementar busca fuzzy para OCR imperfeito
- Configurar highlight nos resultados
- Combinar múltiplos filtros e critérios
- Analisar a relevância dos resultados
- Criar interfaces de busca parametrizadas
