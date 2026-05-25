# Laboratório 06 - Consultas Investigativas no Solr

## Objetivo
Este laboratório ensina técnicas avançadas de busca no Solr para investigar documentos, usando filtros, wildcards, fuzzy search e highlight.

## O que este laboratório faz
- Executa consultas simples e avançadas no Solr
- Usa operadores booleanos para combinar critérios
- Emprega wildcards e busca fuzzy para resultados aproximados
- Configura highlight para mostrar termos encontrados
- Analisa scores e facet counts

## Passo a passo
1. Abra `lab06/06_consultas-investigativas.ipynb`.
2. Verifique as variáveis de conexão com o Solr.
3. Execute consultas básicas por termo livre para entender a busca padrão.
4. Teste buscas por frase exata e observe como o Solr trata aspas.
5. Monte expressões booleanas com `AND` e `OR` para combinar filtros.
6. Use wildcards (`*`) para buscas por prefixos e padrões.
7. Teste a busca fuzzy para encontrar correspondências com erros de OCR.
8. Ative o destaque (`highlight`) para ver os termos encontrados nos resultados.
9. Analise o score e a ordenação de resultados para entender relevância.
10. Opcional: explore facets para agrupar resultados por categoria.

## Por que cada etapa importa
- Buscas simples validam o endpoint e o esquema de campos.
- Frases exatas garantem precisão em termos compostos.
- Operadores booleanos permitem consultas investigativas mais sofisticadas.
- Wildcards e fuzzy search são úteis quando o texto pode ter variações ou erros.
- Highlight facilita a interpretação dos resultados.
- Facets ajudam a entender distribuição de dados no índice.

## Bibliotecas utilizadas
- **requests** para enviar consultas ao Solr
- **pandas** para organizar resultados de análise
- **json** para manipular as respostas do Solr
- **urllib.parse** para codificar parâmetros de URL
- **os** para ler variáveis de ambiente

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Criar consultas avançadas no Solr
- Usar operadores booleanos e wildcards
- Aplicar busca fuzzy para textos imprecisos
- Habilitar highlight para resultados
- Interpretar scores e facetas na busca

## Perguntas respondidas
1. **O que é busca fuzzy?**
   - É uma técnica que encontra termos semelhantes a partir de pequenas variações ou erros, ideal para textos OCR.
2. **Para que serve highlight no Solr?**
   - Ele destaca os trechos do documento onde os termos da consulta foram encontrados.
3. **Como combinamos múltiplos critérios de busca?**
   - Usando operadores booleanos como `AND` e `OR` nas consultas.
