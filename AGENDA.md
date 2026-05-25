# Agenda do Hands-on Lab Apache Solr

Este documento apresenta a agenda para os laboratórios do projeto HOL_SOLR, com um resumo rápido do que será feito em cada etapa, a duração estimada em minutos e as habilidades necessárias e adquiridas.

## Estrutura Geral

- **Introdução e preparação**
- **Laboratório 00 a 07**
- **Resumo de habilidades básicas necessárias**
- **Skills adquiridas ao final do Hands-on Lab**

---

## Agenda por laboratório

### Lab 00 — Teste de Conexão com Solr
- **Resumo**: Configuração da conexão com o servidor Solr, validação do ambiente e execução de consultas básicas para confirmar a resposta do core.
- **Atividades**:
  - Ajuste de variáveis de ambiente (`SOLR_HOST`, `SOLR_PORT`, `SOLR_CORE`)
  - Teste de acesso ao endpoint Solr
  - Consulta simples `*:*`
  - Inspeção do formato de resposta JSON
- **Duração**: 20 minutos

### Lab 01 — Indexação de Documentos
- **Resumo**: Preparação de documentos em JSON e envio para indexação no Solr usando a API REST. Verificação de resultados de indexação.
- **Atividades**:
  - Construção de payloads JSON para indexação
  - Envio de dados via endpoint `/update/json/docs`
  - Confirmação de indexação com consultas
  - Testes de busca específica
- **Duração**: 30 minutos

### Lab 02 — Validação de PDFs e Extração de Texto
- **Resumo**: Avaliação de arquivos PDF para identificar se é possível extrair texto diretamente ou se é necessário recorrer ao OCR.
- **Atividades**:
  - Extração de texto nativa com `pdfminer.six`
  - Validação do conteúdo extraído
  - Identificação de PDFs baseados em imagem
  - Decisão entre extração direta e OCR
- **Duração**: 25 minutos

### Lab 03 — Processamento OCR de PDFs
- **Resumo**: Implementação de OCR para PDFs que não permitem extração direta e extração de entidades importantes usando expressões regulares.
- **Atividades**:
  - Configuração de `pytesseract` e `pdf2image`
  - Conversão de páginas PDF em imagens
  - Extração de texto com OCR
  - Extração de CNPJs, datas, valores e outros dados estruturados
  - Preparação de documentos enriquecidos para Solr
- **Duração**: 40 minutos

### Lab 04 — Processamento em Lote e Loop de Ingestão
- **Resumo**: Criação de um pipeline automatizado para processar vários PDFs em lote e indexá-los de forma eficiente no Solr.
- **Atividades**:
  - Implementação de loop de ingestão de arquivos
  - Combinação de extração direta e OCR
  - Indexação em massa de documentos
  - Tratamento de erros e falhas individuais
  - Limpeza de dados e consistência do pipeline
- **Duração**: 35 minutos

### Lab 05 — Métricas e Visualização do Índice Solr
- **Resumo**: Extração de dados do índice para análise, cálculo de métricas principais e geração de visualizações.
- **Atividades**:
  - Consulta de dados do Solr para análise
  - Criação de DataFrames com `pandas`
  - Geração de gráficos e histogramas com `matplotlib`
  - Criação de nuvem de palavras e visualização de padrões
  - Interpretação de métricas de qualidade do índice
- **Duração**: 30 minutos

### Lab 06 — Consultas Investigativas no Solr
- **Resumo**: Uso de consultas avançadas para explorar dados indexados, incluindo filtros booleanos, wildcards, fuzzy search e highlight.
- **Atividades**:
  - Execução de buscas por termo e frase exata
  - Uso de operadores `AND` / `OR`
  - Aplicação de wildcards e busca fuzzy
  - Configuração de highlight
  - Combinação de filtros e critérios de ordenação
  - Análise de relevância de resultados
- **Duração**: 30 minutos

### Lab 07 — OCR de Notas Fiscais
- **Resumo**: Aplicação de OCR em imagens de notas fiscais e documentos fiscais eletrônicos (NFe), com extração de dados relevantes para indexação.
- **Atividades**:
  - Processamento de fotos de notas fiscais
  - Extração de campos essenciais de NF-e
  - Pré-processamento de imagem para melhorar leitura OCR
  - Validação dos dados extraídos
  - Preparação para indexação e uso em buscas
- **Duração**: 35 minutos

---

## Resumo de habilidades básicas necessárias

- Noções básicas de Python
- Entendimento de JSON e APIs REST
- Familiaridade com Jupyter Notebooks
- Conceitos introdutórios de OCR e processamento de PDFs
- Conhecimento de linha de comando para configurar ambiente e variáveis
- Entendimento básico de busca e indexação de texto

---

## Skills adquiridas neste Hands-on Lab

- Configuração e uso do Apache Solr
- Indexação de documentos via API REST
- Extração de texto de PDFs com `pdfminer.six`
- Aplicação de OCR com `pytesseract` e `pdf2image`
- Extração de entidades estruturadas (CNPJs, datas, valores)
- Criação de pipelines de ingestão em lote
- Tratamento de erros em processos automatizados
- Análise de dados indexados com `pandas` e `matplotlib`
- Construção de visualizações de métricas e nuvem de palavras
- Formulação de consultas avançadas no Solr
- Uso de `highlight`, wildcards e busca fuzzy
- Preparação de documentos fiscais para leitura OCR e indexação
- Integração de processamento de documentos com busca corporativa

---

## Recomendações de execução

- Siga os laboratórios na ordem sequencial para aproveitar o aprendizado incremental.
- Use o `lab00` como verificação inicial do ambiente antes de avançar.
- Guarde os notebooks de backup e variantes como referência para diferentes abordagens.
- Documente dúvidas e resultados à medida que avança, especialmente em `lab03`, `lab04` e `lab07`.
