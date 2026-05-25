# Laboratório 04 - Processamento em Lote e Loop de Ingestão

## Objetivo
Este laboratório constrói um pipeline automatizado de ingestão para processar múltiplos PDFs e enviar documentos em lote ao Solr.

## O que este laboratório faz
- Percorre arquivos PDF em um diretório
- Executa extração direta e usa OCR como fallback
- Extrai entidades importantes de cada documento
- Envia vários documentos juntos para indexação
- Registra e trata erros de forma resiliente

## Passo a passo
1. Abra `lab04/04_ingestao-loop.ipynb`.
2. Liste os arquivos PDF na pasta `data/` usando `Path().glob()`.
3. Para cada arquivo, tente extrair texto diretamente com `pdfminer.six`.
4. Se a extração direta falhar, converta as páginas para imagens e aplique OCR.
5. Extraia entidades estruturadas (CNPJ, datas, valores) do texto resultante.
6. Agrupe os dados em um payload JSON para cada documento.
7. Envie os documentos ao Solr em uma única requisição de indexação em massa.
8. Capture erros individuais e continue o processamento dos demais arquivos.
9. Verifique os documentos indexados após a execução do pipeline.

## Por que cada etapa importa
- Processar em lote aumenta a eficiência quando há muitos arquivos.
- O fallback direto/OCR maximiza a taxa de extração correta.
- Extrações de entidade tornam o índice mais útil para buscas avançadas.
- Indexação em massa reduz overhead de chamadas ao Solr.
- Tratamento de erros mantém o pipeline estável e auditável.

## Bibliotecas utilizadas
- **requests** para indexar documentos em lote
- **pdfminer.six** para extração direta de texto
- **pdf2image** e **pytesseract** para OCR no fallback
- **pathlib** para navegar pelos arquivos
- **re** para extrair entidades do texto
- **os**, **json** para configuração e serialização

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Construir um pipeline de ingestão em lote
- Processar vários PDFs automaticamente
- Usar OCR apenas quando necessário
- Enviar múltiplos documentos ao Solr de forma eficiente
- Garantir resiliência em caso de erros pontuais

## Perguntas respondidas
1. **Por que fazemos processamento em lote?**
   - Para aumentar a eficiência e reduzir chamadas repetidas ao Solr quando existem muitos arquivos.
2. **O que acontece se um arquivo falhar no processamento?**
   - O pipeline registra o erro e continua processando os demais arquivos.
3. **Qual é o objetivo do fallback direto/OCR?**
   - Tentar a extração mais eficiente primeiro e usar OCR apenas quando necessário.
