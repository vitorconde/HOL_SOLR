# Laboratório 03 - Processamento OCR de PDFs

## Objetivo
Neste laboratório você aplica OCR para extrair texto de PDFs baseados em imagens, identifica entidades relevantes e prepara o documento para indexação no Solr.

## O que este laboratório faz
- Detecta quando um PDF não pode ser lido diretamente
- Converte páginas PDF em imagens
- Executa OCR para obter texto
- Extrai entidades como CNPJ, data e valores
- Cria um documento enriquecido para enviar ao Solr

## Passo a passo
1. Abra `lab03/03_rodando-ocr.ipynb`.
2. Verifique se as dependências estão instaladas: `pytesseract`, `pdf2image`, `PIL` e `poppler-utils`.
3. Carregue a função que tenta extração direta com `pdfminer.six`.
4. Para documentos que falham na extração direta, converta cada página em imagem com `pdf2image.convert_from_path()`.
5. Execute OCR em cada imagem usando `pytesseract.image_to_string()`.
6. Una os textos extraídos em um único corpo de texto.
7. Aplique expressões regulares (`re`) para capturar CNPJs, datas e valores.
8. Monte um dicionário com metadados do arquivo e os campos extraídos.
9. Envie o documento processado ao Solr e verifique se foi indexado.

## Por que cada etapa importa
- A extração direta é tentada primeiro para economizar tempo.
- A conversão para imagem é o passo necessário quando o PDF é apenas uma digitalização.
- O OCR transforma imagens em texto pesquisável.
- A extração de entidades enriquece os documentos e permite buscas estruturadas.
- A indexação final coloca o documento pronto no Solr.

## Bibliotecas utilizadas
- **pytesseract** para OCR em imagens
- **pdf2image** para gerar imagens de páginas PDF
- **pdfminer.six** para fallback de extração direta
- **re** para identificar padrões de CNPJ, data e valor
- **requests** para enviar documentos ao Solr
- **json** e **os** para configuração e serialização

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Usar OCR para ler PDFs baseados em imagem
- Extrair informações estruturadas de texto OCR
- Criar documentos enriquecidos com metadados e entidades
- Indexar documentos processados no Solr

## Perguntas respondidas
1. **Qual é a diferença entre extração direta e OCR?**
   - Extração direta lê o texto embutido no PDF; OCR lê texto de imagens convertidas a partir do PDF.
2. **Por que usamos `pdf2image` antes de OCR?**
   - Porque `pytesseract` trabalha em imagens, e `pdf2image` converte cada página do PDF para imagem.
3. **Que tipo de dados estruturados extraímos do texto?**
   - Extraímos CNPJs, datas e valores usando padrões de expressão regular.
