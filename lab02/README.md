# Laboratório 02 - Validação de PDFs e Extração de Texto

## Objetivo
Este laboratório valida diferentes estratégias para extrair texto de PDFs e identifica se o documento precisa de OCR ou se a extração direta já é suficiente.

## O que este laboratório faz
- Carrega arquivos PDF de exemplo
- Tenta extrair texto diretamente com `pdfminer.six`
- Valida se o texto extraído é legível e completo
- Decide quando aplicar OCR no próximo laboratório

## Passo a passo
1. Abra o notebook `lab02/02_validando-pdfs.ipynb`.
2. Verifique a presença dos arquivos PDF na pasta `data/`.
3. Importe `pdfminer.six` e execute a função de extração direta de texto.
4. Analise o resultado extraído para cada PDF.
5. Compare o texto extraído com o conteúdo esperado do documento.
6. Marque os PDFs que falharam na extração direta e que precisarão de OCR.
7. Registre observações sobre a qualidade do texto e as limitações encontradas.

## Por que cada etapa importa
- A extração direta é mais rápida e precisa quando o PDF contém texto selecionável.
- Nem todos os PDFs permitem isso; alguns são imagens ou estão digitalizados.
- Validar o resultado evita aplicar OCR desnecessariamente.
- A decisão correta orienta o fluxo do próximo laboratório.

## Bibliotecas utilizadas
- **pdfminer.six** para extrair texto diretamente de PDFs
- **charset-normalizer** e **cryptography** como dependências auxiliares

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Identificar PDFs com texto pesquisável
- Executar extração direta de texto
- Comparar o texto extraído com o documento original
- Determinar quando a extração direta não é suficiente

## Perguntas respondidas
1. **Quando uso extração direta em vez de OCR?**
   - Use extração direta quando o PDF contém texto selecionável e legível, pois é mais eficiente.
2. **Como sabemos se um PDF precisa de OCR?**
   - Quando o texto extraído está vazio, truncado ou contém caracteres incoerentes, o PDF provavelmente precisa de OCR.
3. **Qual biblioteca usamos para extração direta?**
   - Usamos `pdfminer.six` para extrair texto de PDFs nativos.
