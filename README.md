# HOL SOLR - Hands-on Lab de Apache Solr Teste

Este projeto é uma coleção de notebooks Jupyter desenvolvidos para ensinar o uso prático do Apache Solr para indexação e busca de documentos. O objetivo é proporcionar uma experiência educacional completa, desde a configuração básica até pipelines avançados de processamento de documentos.

O projeto utiliza técnicas modernas de processamento de documentos, incluindo OCR (Optical Character Recognition), extração de entidades e indexação em lote, com foco em aplicações práticas para gestão de documentos e busca de informação.

## 🎯 Objetivos de Aprendizagem

- Configurar e operar um servidor Apache Solr
- Implementar pipelines de indexação de documentos
- Processar PDFs usando extração direta e OCR
- Extrair entidades estruturadas (CNPJs, datas, valores)
- Desenvolver soluções escaláveis de ingestão de dados
- Compreender melhores práticas de busca e recuperação

## Primeiros passos no Cloudera Data Services - CAI

### Login
![Login Data Services](img/login01.png)

### Workbench utilizado

### Começar os Labs

## Estrutura do Projeto

```
HOL_SOLR/
├── lab00/                     # Conexão básica com Solr
│   ├── 00_teste-solr.ipynb
│   └── README.md
├── lab01/                     # Indexação de documentos
│   ├── 01_teste-indexacao.ipynb
│   └── README.md
├── lab02/                     # Validação de PDFs
│   ├── 02_validando-pdfs.ipynb
│   └── README.md
├── lab03/                     # Processamento OCR
│   ├── 03_rodando-ocr.ipynb
│   └── README.md
├── lab04/                     # Processamento em lote
│   ├── 04_ingestao-loop.ipynb
│   └── README.md
├── lab05/                     # Métricas e visualização
│   ├── 05_metricas-visualizacoes.ipynb
│   └── README.md
├── lab06/                     # Consultas investigativas
│   ├── 06_consultas-investigativas.ipynb
│   └── README.md
├── lab07/                     # OCR de notas fiscais
│   └── 07_ocr_notas_fiscais.ipynb
├── data/                      # Arquivos de exemplo
│   ├── edital1.pdf
│   ├── edital2.pdf
│   └── edital3.pdf
└── README.md                  # Este arquivo
```

### Laboratórios de SOLR

1. **Lab 00**: Teste de conexão com Solr
2. **Lab 01**: Indexação básica de documentos
3. **Lab 02**: Validação e extração de PDFs
4. **Lab 03**: Processamento OCR avançado
5. **Lab 04**: Pipeline completo em lote
6. **Lab 05**: Métricas e visualização do índice
7. **Lab 06**: Consultas investigativas avançadas
8. **Lab 07**: OCR de notas fiscais (fotos e NFe)

## Laboratórios

### [Lab 00 - Teste de Conexão](lab00/README.md)
*Verificação da conectividade básica com o servidor Solr*

- Configuração de conexão
- Consultas simples
- Validação de resposta

### [Lab 01 - Indexação de Documentos](lab01/README.md)
*Aprenda a indexar documentos no Solr usando a API REST*

- Preparação de documentos
- Envio para indexação
- Verificação de resultados

### [Lab 02 - Validação de PDFs](lab02/README.md)
*Explore métodos de extração de texto de PDFs*

- Extração direta vs OCR
- Validação de conteúdo
- Identificação de necessidades

### [Lab 03 - Processamento OCR](lab03/README.md)
*Implemente OCR completo com extração de entidades*

- Configuração do Tesseract
- Extração de CNPJs, datas, valores
- Enriquecimento de documentos

### [Lab 04 - Processamento em Lote](lab04/README.md)
*Construa um pipeline escalável de ingestão*

- Processamento automatizado
- Gestão de erros
- Otimização de performance

### [Lab 05 - Métricas e Visualização](lab05/README.md)
*Análise visual do índice Solr*

- Extração de dados para análise
- Visualizações com matplotlib
- Métricas de qualidade
- Nuvens de palavras

### [Lab 06 - Consultas Investigativas](lab06/README.md)
*Técnicas avançadas de busca no Solr*

- Operadores booleanos e wildcards
- Busca fuzzy para OCR
- Highlight de resultados
- Consultas combinadas complexas

### [Lab 07 - OCR de Notas Fiscais](lab07/07_ocr_notas_fiscais.ipynb)
*Processamento de imagens e documentos fiscais para extração de dados*

- OCR em fotos de notas fiscais
- Extração de dados de NFe
- Tratamento de imagens e pré-processamento
- Enriquecimento de dados para busca
- Integração com pipeline de ingestão

## Tecnologias Utilizadas

- **Apache Solr**: Motor de busca e indexação
- **Python**: Linguagem principal
- **Jupyter Notebook**: Ambiente de desenvolvimento
- **Tesseract OCR**: Reconhecimento de texto
- **pdfminer.six**: Extração de PDFs
- **Docker**: Containerização

## 📊 Variáveis de Ambiente

```bash
SOLR_HOST=solr          # Host do servidor Solr
SOLR_PORT=8983          # Porta do servidor Solr
SOLR_CORE=documentos    # Nome do core/collection
```

## 🔧 Dependências

```bash
pip install requests pytesseract pdf2image pdfminer.six pillow
```

## � Bibliotecas Utilizadas no Projeto

### **requests** (v2.31.0+)
- **Uso**: Comunicação HTTP com a API REST do Apache Solr
- **Aplicação no case**: Envio de documentos para indexação e execuções de consultas de busca
- **Funções principais**: `requests.get()` para consultas, `requests.post()` para indexação

### **pytesseract** (v0.3.10+)
- **Uso**: OCR (Optical Character Recognition) para extração de texto de imagens
- **Aplicação no case**: Processamento de PDFs baseados em imagens que não possuem texto selecionável
- **Funções principais**: `pytesseract.image_to_string()` para converter imagens em texto

### **pdf2image** (v1.16.3+)
- **Uso**: Conversão de páginas PDF para imagens
- **Aplicação no case**: Preparação de PDFs para processamento OCR quando extração direta falha
- **Funções principais**: `convert_from_path()` para transformar PDF em imagens

### **pdfminer.six** (v20231018+)
- **Uso**: Extração direta de texto de PDFs
- **Aplicação no case**: Primeira tentativa de extração de texto, mais eficiente que OCR para PDFs com texto selecionável
- **Funções principais**: `extract_text()` para extração nativa de texto

### **Pillow** (PIL) (v10.0.0+)
- **Uso**: Processamento de imagens
- **Aplicação no case**: Manipulação de imagens convertidas de PDFs para otimização do OCR
- **Funções principais**: Conversão para escala de cinza, redimensionamento, otimização

### **os** (builtin)
- **Uso**: Acesso a variáveis de ambiente e operações de sistema
- **Aplicação no case**: Configuração de conexão com Solr via variáveis de ambiente

### **json** (builtin)
- **Uso**: Serialização/desserialização de dados
- **Aplicação no case**: Preparação de documentos para envio ao Solr e processamento de respostas

### **pathlib** (builtin)
- **Uso**: Manipulação de caminhos de arquivos
- **Aplicação no case**: Navegação pela estrutura de diretórios e processamento em lote

### **re** (builtin)
- **Uso**: Expressões regulares
- **Aplicação no case**: Extração de entidades estruturadas (CNPJs, datas, valores) do texto dos PDFs

## �📖 Material de Apoio

- [Documentação oficial do Apache Solr](https://solr.apache.org/guide/)
- [Guia de API REST do Solr](https://solr.apache.org/guide/solr/latest/indexing-and-basic-data-operations/indexing-with-update-handlers.html)
- [Documentação do Tesseract OCR](https://github.com/tesseract-ocr/tesseract)

## 🎓 Para Educadores

Este material foi projetado para ser utilizado em:

- Cursos de Engenharia de Dados
- Workshops de busca e recuperação
- Treinamentos corporativos
- Autoestudo guiado

Cada laboratório é independente mas constrói sobre o conhecimento dos anteriores, permitindo flexibilidade no ensino.

## Outros Notebooks

Alguns laboratórios possuem variantes adicionais que podem ser úteis para estudos e comparações:

- `lab03/old_03_rodando-ocr.ipynb` — versão antiga do laboratório de OCR
- `lab04/bkp_funcionando_04_ingestao-loop.ipynb` — backup funcional do pipeline de ingestão
- `lab06/06_consultas-investigativas-ajustado-v6.ipynb` — versão ajustada de consultas investigativas

## 📄 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 📞 Suporte

Para dúvidas e suporte:

- Abra uma *Issue* no GitHub
- Consulte os READMEs de cada laboratório
- Verifique a documentação oficial