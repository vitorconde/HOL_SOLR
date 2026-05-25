# Laboratório 05 - Métricas e Visualização do Índice Solr

## Objetivo
Este laboratório cria análises e visualizações a partir dos dados indexados no Solr, mostrando como transformar resultados de busca em insights úteis.

## O que este laboratório faz
- Extrai dados do Solr para análise
- Converte resultados em DataFrames
- Calcula métricas de cobertura e qualidade
- Cria gráficos e nuvens de palavras
- Interpreta o índice para descobrir padrões

## Passo a passo
1. Abra `lab05/05_metricas-visualizacoes.ipynb`.
2. Conecte-se ao Solr com as variáveis de ambiente configuradas.
3. Execute consultas para extrair documentos e campos relevantes.
4. Converta os resultados JSON em um DataFrame do `pandas`.
5. Limpe e prepare os dados para análise (preencher valores ausentes, normalizar campos).
6. Calcule métricas como total de documentos, frequência de entidades e cobertura de campos.
7. Crie visualizações com `matplotlib`: gráficos de barras, histogramas, distribuições.
8. Gere uma nuvem de palavras para entender os termos mais frequentes no índice.
9. Revise as conclusões e compare métricas entre diferentes documentos ou tipos de extração.

## Por que cada etapa importa
- Extrair dados permite analisar o índice além da busca direta.
- DataFrames tornam mais fácil calcular métricas e filtrar resultados.
- Visualizações ajudam a identificar padrões que não são óbvios em JSON bruto.
- A nuvem de palavras destaca termos relevantes para classificação e análise.
- A interpretação dos dados revela a qualidade do índice e a consistência dos documentos.

## Bibliotecas utilizadas
- **requests** para extrair dados do Solr
- **pandas** para organizar e analisar os resultados
- **matplotlib** para criar gráficos
- **wordcloud** para gerar nuvens de palavras
- **os** para ler variáveis de ambiente

## Resultado esperado
Ao final deste laboratório, você deverá ser capaz de:
- Extrair dados do Solr para análise exploratória
- Criar gráficos e relatórios visuais a partir do índice
- Calcular métricas de qualidade do conjunto de documentos
- Identificar padrões e tendências nos dados indexados

## Perguntas respondidas
1. **Qual é a vantagem de usar `pandas` aqui?**
   - `pandas` transforma os dados JSON em uma tabela estruturada para análise rápida.
2. **Que tipo de visualizações são criadas?**
   - Gráficos de barras, histogramas e nuvens de palavras para entender distribuição e frequência.
3. **O que a nuvem de palavras revela?**
   - Ela mostra os termos mais frequentes e ajuda a identificar temas principais no índice.
