# Laboratório 05 - Métricas e Visualização do Índice Solr

## Objetivo
Este laboratório demonstra como criar visualizações e métricas a partir dos dados indexados no Apache Solr, fornecendo insights sobre a qualidade e composição do índice de documentos.

## Conteúdo
- **Carregamento de dados**: Extração de documentos do Solr para análise
- **Métricas básicas**: Total de documentos, cobertura de entidades, métodos de extração
- **Visualizações**: Gráficos de barras, histogramas e distribuições
- **Análise de entidades**: CNPJs e CPFs mais recorrentes
- **Nuvem de palavras**: Visualização de termos mais frequentes
- **Métricas executivas**: Sumário para apresentações e demos

## Aprendizados
- Como extrair dados do Solr para análise
- Criação de visualizações com matplotlib
- Análise de qualidade do índice
- Identificação de padrões nos documentos
- Geração de insights para negócio

## Pré-requisitos
- Laboratórios 00, 01, 02, 03 e 04 concluídos
- Documentos indexados no Solr
- Bibliotecas de visualização instaladas

## 📚 Bibliotecas Utilizadas

### **requests** (v2.31.0+)
- **Uso**: Comunicação HTTP com a API REST do Apache Solr
- **Aplicação no laboratório**: Extração de dados do índice para análise
- **Funções principais**: `requests.get()` para consultas ao Solr

### **pandas** (v2.0.0+)
- **Uso**: Manipulação e análise de dados
- **Aplicação no laboratório**: Organização dos documentos extraídos do Solr em DataFrames
- **Funções principais**: Criação de DataFrames, manipulação de colunas, cálculos

### **matplotlib** (v3.7.0+)
- **Uso**: Criação de visualizações e gráficos
- **Aplicação no laboratório**: Geração de gráficos de barras, histogramas e visualizações
- **Funções principais**: `plt.bar()`, `plt.hist()`, `plt.figure()`

### **wordcloud** (v1.9.6+)
- **Uso**: Geração de nuvens de palavras
- **Aplicação no laboratório**: Criação de visualização de termos mais frequentes
- **Funções principais**: `WordCloud().generate()` para nuvem de palavras
- **Instalação**: `!pip install wordcloud`

### **os** (builtin)
- **Uso**: Acesso a variáveis de ambiente
- **Aplicação no laboratório**: Configuração dos parâmetros de conexão com Solr
- **Funções principais**: `os.getenv()` para obter configurações

## Resultado Esperado
Ao final deste laboratório, você deverá ser capaz de:
- Extrair dados do Solr para análise
- Criar visualizações informativas
- Calcular métricas de qualidade do índice
- Identificar padrões e insights nos documentos
- Gerar relatórios executivos
