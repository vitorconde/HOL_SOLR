# Laboratório 07 - OCR de Notas Fiscais

## Objetivo
Este laboratório aplica OCR em imagens de notas fiscais e documentos fiscais eletrônicos (NFe), extraindo campos relevantes para análise e indexação.

## O que este laboratório faz
- Processa imagens de notas fiscais ou arquivos de NF-e
- Realiza pré-processamento de imagem para melhorar a leitura
- Executa OCR para extrair texto
- Identifica campos fiscais importantes
- Prepara os dados extraídos para uso em busca e indexação

## Passo a passo
1. Abra `lab07/07_ocr_notas_fiscais.ipynb`.
2. Verifique se você possui imagens de notas fiscais ou arquivos de NF-e disponíveis.
3. Importe as bibliotecas necessárias para processamento de imagens e OCR.
4. Carregue as imagens e aplique ajustes de pré-processamento, como conversão para escala de cinza e binarização.
5. Use `pytesseract` para extrair texto de cada imagem.
6. Analise o texto extraído e identifique campos como CNPJ, valor, data, série e número da nota.
7. Estruture esses campos em um documento para indexação.
8. Opcional: envie o documento ao Solr ou salve os resultados para validação posterior.

## Por que cada etapa importa
- O pré-processamento melhora a qualidade do OCR e reduz erros.
- A extração de texto transforma imagens em dados pesquisáveis.
- A identificação de campos fiscais permite usar as notas fiscais em consultas e análises.
- A preparação dos dados garante que o resultado seja adequado para indexação no Solr.

## Bibliotecas utilizadas
- **pytesseract** para OCR em imagens
- **Pillow (PIL)** para manipulação de imagens
- **os** e **pathlib** para acessar arquivos locais
- **re** para extrair campos específicos do texto

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Realizar OCR em notas fiscais e NF-e
- Pré-processar imagens para melhorar a extração de texto
- Identificar campos fiscais importantes no texto extraído
- Preparar documentos estruturados para análise e indexação

## Perguntas respondidas
1. **Por que é necessário pré-processar imagens antes do OCR?**
   - Porque o pré-processamento reduz ruído e melhora a legibilidade, aumentando a precisão do OCR.
2. **Que tipo de campos fiscais devemos extrair?**
   - Campos como CNPJ, data de emissão, valor total, série e número da nota fiscal.
3. **Como os resultados do OCR são usados após a extração?**
   - Eles são estruturados em documentos que podem ser indexados ou usados em consultas e análises.
