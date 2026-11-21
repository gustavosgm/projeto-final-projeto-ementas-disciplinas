# Sistema de Detecção de Equivalência de Disciplinas (UFABC)

Projeto final em grupo da disciplina de Aprendizado de Máquina da UFABC (1º quadrimestre de 2025).

## O problema

Na UFABC, pedir equivalência entre disciplinas é um processo manual: para cada par de disciplinas, alguém precisa ler as ementas e conferir se o conteúdo bate pelo menos 75%, como exige a Resolução CG nº 023/2019. Comparar todas as disciplinas entre si cresce na ordem de O(n²), o que torna o trabalho lento.

A proposta do projeto é um sistema de pré-avaliação que aponta os pares de disciplinas com maior chance de equivalência, para que a análise manual fique só com os casos mais prováveis.

## Como funciona

1. **Filtro por créditos (TPEI):** só são comparadas disciplinas com carga horária compatível, o que reduz bastante o espaço de busca.
2. **Similaridade semântica das ementas:** os textos de objetivos e ementas viram embeddings com Sentence-BERT (BERTimbau), e a semelhança entre disciplinas é medida por similaridade de cosseno.
3. **Agrupamento:** K-means sobre os embeddings para encontrar grupos de disciplinas parecidas.
4. **Grafo de pré-requisitos:** rede direcionada com NetworkX e node2vec, comparando disciplinas pelo índice de Jaccard e pela profundidade no grafo.
5. **Score final:** combinação das similaridades, gerando uma lista de pares candidatos ordenada por similaridade.

## Tecnologias

Python, pandas, NumPy, scikit-learn, sentence-transformers, NLTK, NetworkX, node2vec, Matplotlib, Seaborn, Plotly e Jupyter Notebook.

## Arquivos principais

- `ipynb-integrado.ipynb`: notebook com todo o pipeline (pré-processamento, filtros, embeddings, grafo e score final)
- `trabalho.pdf`: relatório do projeto
- `bert-cossine.pdf` e `jaccard-apr_maq.pdf`: análises de similaridade semântica e estrutural
- `output-bert-cossine.txt`: exemplos de pares de disciplinas com a similaridade calculada
