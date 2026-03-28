# Laboratório 03 - Processamento OCR de PDFs

## Objetivo
Este laboratório demonstra o processo completo de OCR (Optical Character Recognition) para extração de texto de PDFs baseados em imagens, incluindo extração de entidades e indexação no Solr.

## Conteúdo
- **Configuração do OCR**: Setup das bibliotecas `pytesseract` e `pdf2image`
- **Processamento página por página**: Conversão de PDF para imagens e extração de texto
- **Fallback automático**: Função que tenta extração direta primeiro, depois OCR
- **Extração de entidades**: Identificação de CNPJs, CPFs, datas e valores usando regex
- **Preparação para Solr**: Estruturação do documento com metadados extraídos
- **Indexação completa**: Envio do documento processado para o Solr

## Aprendizados
- Configuração e uso do Tesseract OCR
- Processamento de PDFs página por página
- Extração de informações estruturadas com expressões regulares
- Enriquecimento de documentos com metadados
- Integração completa do pipeline OCR → Solr

## Pré-requisitos
- Laboratório 02 concluído
- Tesseract OCR instalado no sistema
- Bibliotecas: `pytesseract`, `pdf2image`, `PIL`
- Poppler-utils para conversão PDF→imagem

## 📚 Bibliotecas Utilizadas

### **pytesseract** (v0.3.10+)
- **Uso**: OCR (Optical Character Recognition) para extração de texto de imagens
- **Aplicação no laboratório**: Processamento de PDFs baseados em imagens que não possuem texto selecionável
- **Funções principais**: `pytesseract.image_to_string()` para converter imagens em texto
- **Dependência**: Tesseract OCR instalado no sistema

### **pdf2image** (v1.16.3+)
- **Uso**: Conversão de páginas PDF para imagens
- **Aplicação no laboratório**: Preparação de PDFs para processamento OCR quando extração direta falha
- **Funções principais**: `convert_from_path()` para transformar PDF em imagens
- **Dependência**: Poppler-utils instalado no sistema

### **pdfminer.six** (v20231018+)
- **Uso**: Extração direta de texto de PDFs
- **Aplicação no laboratório**: Primeira tentativa de extração de texto no fallback automático
- **Funções principais**: `extract_text()` para extração nativa de texto

### **re** (builtin)
- **Uso**: Expressões regulares para busca de padrões
- **Aplicação no laboratório**: Extração de entidades estruturadas (CNPJs, datas, valores) do texto
- **Funções principais**: `re.findall()` para identificar padrões específicos

### **pathlib** (builtin)
- **Uso**: Manipulação de caminhos de arquivos
- **Aplicação no laboratório**: Obtenção de nomes de arquivos para montagem de documentos
- **Funções principais**: `Path().name` para extrair nome do arquivo

### **requests, json, os** (builtin)
- **Uso**: Comunicação com Solr e configuração
- **Aplicação no laboratório**: Indexação dos documentos processados no Solr
- **Funções principais**: Envio de documentos e configuração de conexão

## Resultado Esperado
Ao final deste laboratório, você deverá ser capaz de:
- Processar PDFs usando OCR quando necessário
- Extrair entidades estruturadas do texto
- Criar documentos enriquecidos com metadados
- Indexar documentos processados no Solr
- Implementar um pipeline completo de processamento
