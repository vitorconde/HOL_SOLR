# Laboratório 02 - Validação de PDFs e Extração de Texto

## Objetivo
Este laboratório explora diferentes métodos para extração de texto de arquivos PDF, identificando quando é necessário usar OCR (Optical Character Recognition) versus extração direta.

## Conteúdo
- **Instalação de dependências**: Configuração da biblioteca `pdfminer.six`
- **Extração direta de texto**: Tentativa de extração nativa do PDF
- **Validação de conteúdo**: Verificação se o texto extraído é suficiente
- **Identificação da necessidade de OCR**: Critérios para determinar quando usar OCR

## Aprendizados
- Diferença entre PDFs com texto selecionável e PDFs baseados em imagens
- Como validar a qualidade da extração de texto
- Quando e por que usar OCR
- Limitações da extração direta de PDFs

## Pré-requisitos
- Laboratório 01 concluído
- Arquivos PDF de teste na pasta `data/`
- Biblioteca `pdfminer.six` instalada

## 📚 Bibliotecas Utilizadas

### **pdfminer.six** (v20231018+)
- **Uso**: Extração direta de texto de arquivos PDF
- **Aplicação no laboratório**: Primeira tentativa de extração de texto de PDFs para verificar se possuem texto selecionável
- **Funções principais**: `extract_text()` para extração nativa de texto
- **Instalação**: `!pip install pdfminer.six`

### **charset-normalizer** (v3.3.2+)
- **Uso**: Detecção e normalização de codificação de caracteres
- **Aplicação no laboratório**: Dependência do pdfminer.six para processamento correto de caracteres
- **Funções principais**: Suporte ao pdfminer.six no tratamento de encoding

### **cryptography** (v43.0.0+)
- **Uso**: Operações criptográficas e segurança
- **Aplicação no laboratório**: Dependência do pdfminer.six para processamento de PDFs criptografados
- **Funções principais**: Suporte ao pdfminer.six em PDFs protegidos

## Resultado Esperado
Ao final deste laboratório, você deverá ser capaz de:
- Extrair texto diretamente de PDFs quando possível
- Identificar PDFs que necessitam de OCR
- Validar a qualidade do texto extraído
- Entender as limitações da extração direta
