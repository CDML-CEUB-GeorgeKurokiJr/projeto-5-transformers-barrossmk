# Agrupamento Semântico de Notícias Utilizando Embeddings Gerados por Transformers

**Autor:** Pedro Augusto Maruno de Barros

**RA:** 22408663

---

## Descrição

Este projeto investiga se embeddings gerados por um modelo Sentence Transformer pré-treinado são suficientemente informativos para agrupar automaticamente notícias de temas semelhantes, sem utilizar rótulos durante a clusterização.

A base utilizada é a [AG News](https://huggingface.co/datasets/fancyzhx/ag_news), composta por notícias distribuídas em quatro categorias: World, Sports, Business e Sci/Tech. Os rótulos originais são utilizados exclusivamente na etapa de avaliação.

---

## Metodologia

1. Geração de embeddings com o modelo `paraphrase-multilingual-mpnet-base-v2` (Sentence Transformers)
2. Redução de dimensionalidade com PCA (análise de variância) e UMAP (visualização)
3. Clusterização com KMeans sobre os embeddings normalizados
4. Avaliação com Silhouette Score, ARI e NMI
5. Visualização dos clusters e categorias reais via projeção UMAP

### Decisões metodológicas

- **Normalização dos embeddings:** a normalização com norma unitária foi aplicada antes do KMeans para aproximar o comportamento da distância euclidiana à similaridade de cosseno, métrica mais adequada para embeddings de linguagem.
- **Definição de K:** o Silhouette Score foi calculado para K de 2 a 10, mas não apresentou pico claro — comportamento esperado em espaços de alta dimensão, onde a métrica perde sensibilidade. K=4 foi fixado com base no número de categorias reais da AG News, decisão metodologicamente justificada pelo objetivo do projeto.
- **UMAP exclusivo para visualização:** o UMAP foi utilizado apenas para projeção bidimensional dos clusters. O KMeans operou sobre os embeddings normalizados originais.

---

## Resultados

| Métrica | Valor |
|---|---|
| Silhouette Score | 0.0348 |
| Adjusted Rand Index (ARI) | 0.6006 |
| Normalized Mutual Information (NMI) | 0.5685 |

O Silhouette Score baixo é um artefato da alta dimensionalidade dos embeddings e não reflete a qualidade real dos agrupamentos. As métricas externas — ARI e NMI — são os indicadores principais: valores de 0.60 e 0.57, respectivamente, indicam correspondência substancial entre os clusters encontrados e as categorias reais da base, considerando que nenhum rótulo foi utilizado durante a clusterização.

---

## Estrutura do Repositório

```
projeto-5-transformers-barrossmk/
│
└── projeto_5_transformers.ipynb   # notebook principal com todo o desenvolvimento
```

---

## Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/CDML-CEUB-GeorgeKurokiJr/projeto-5-transformers-barrossmk.git
```

2. Instale as dependências:
```bash
pip install datasets sentence-transformers umap-learn scikit-learn matplotlib seaborn tqdm
```

3. Execute o notebook `projeto_5_transformers.ipynb` em sequência.

> A base AG News é carregada automaticamente via Hugging Face — não é necessário baixar nenhum arquivo manualmente.

---

## Dependências principais

- `datasets`
- `sentence-transformers`
- `umap-learn`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `tqdm`
- `torch`
