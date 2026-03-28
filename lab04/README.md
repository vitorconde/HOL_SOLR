# Laboratório 04 - Processamento em Lote e Loop de Ingestão

## Objetivo
Este laboratório implementa um pipeline completo para processamento automatizado de múltiplos PDFs em lote, demonstrando um fluxo de ingestão escalável para produção.

## Conteúdo
- **Organização do código**: Estrutura modular com funções reutilizáveis
- **Processamento em lote**: Loop automático sobre todos os PDFs de um diretório
- **Pipeline integrado**: Combinação de extração direta + OCR + extração de entidades
- **Indexação em massa**: Envio de múltiplos documentos em uma única requisição
- **Gestão de erros**: Tratamento de falhas individuais sem interromper o processo
- **Limpeza de dados**: Remoção de documentos duplicados ou indesejados

## Aprendizados
- Design de pipelines de processamento escaláveis
- Boas práticas de organização de código
- Processamento em lote com gestão de erros
- Otimização de requisições ao Solr
- Manutenção e limpeza de índices

## Pré-requisitos
- Laboratórios 00, 01, 02 e 03 concluídos
- Múltiplos arquivos PDF na pasta `data/`
- Todas as dependências dos laboratórios anteriores

## 📚 Bibliotecas Utilizadas

### **requests** (v2.31.0+)
- **Uso**: Comunicação HTTP com a API REST do Apache Solr
- **Aplicação no laboratório**: Indexação em lote de documentos processados e consultas de verificação
- **Funções principais**: `requests.post()` para indexação em massa, `requests.get()` para consultas

### **pytesseract** (v0.3.10+)
- **Uso**: OCR (Optical Character Recognition) para extração de texto de imagens
- **Aplicação no laboratório**: Processamento de PDFs baseados em imagens no pipeline automatizado
- **Funções principais**: `pytesseract.image_to_string()` para converter imagens em texto

### **pdf2image** (v1.16.3+)
- **Uso**: Conversão de páginas PDF para imagens
- **Aplicação no laboratório**: Preparação de PDFs para OCR no pipeline de processamento
- **Funções principais**: `convert_from_path()` para transformar PDF em imagens

### **pdfminer.six** (v20231018+)
- **Uso**: Extração direta de texto de PDFs
- **Aplicação no laboratório**: Primeira tentativa de extração no pipeline automatizado
- **Funções principais**: `extract_text()` para extração nativa de texto

### **pathlib** (builtin)
- **Uso**: Manipulação de caminhos de arquivos
- **Aplicação no laboratório**: Navegação pela estrutura de diretórios e processamento em lote
- **Funções principais**: `Path().glob()` para encontrar arquivos, `Path().name/.stem` para nomes

### **re** (builtin)
- **Uso**: Expressões regulares para busca de padrões
- **Aplicação no laboratório**: Extração de entidades estruturadas dos textos processados
- **Funções principais**: `re.findall()` para identificar CNPJs, datas, valores

### **os, json** (builtin)
- **Uso**: Configuração e serialização
- **Aplicação no laboratório**: Configuração de conexão e preparação de documentos JSON
- **Funções principais**: `os.getenv()` para configuração, `json` para formatação

## Resultado Esperado
Ao final deste laboratório, você deverá ser capaz de:
- Implementar um pipeline completo de processamento
- Processar múltiplos documentos automaticamente
- Gerenciar erros e exceções no processamento
- Otimizar a indexação em lote
- Manter a qualidade e consistência dos dados

## Próximos Passos
Este laboratório conclui o ciclo básico de ingestão. Para aplicações em produção, considere:
- Agendamento automático do processamento
- Monitoramento e logging
- Validação de qualidade dos dados
- Integração com outras fontes de dados
