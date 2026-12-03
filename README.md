# Model Fitness: Previsão de Churn e Segmentação de Clientes

> **EN:** Churn analysis for a gym chain: exploratory analysis, churn prediction (Logistic Regression vs. Random Forest), customer segmentation (hierarchical clustering and K-means) and retention recommendations, in Python.

**Notebook:** [`notebooks/gym_churn_analysis.ipynb`](notebooks/gym_churn_analysis.ipynb)

## Desafio

A rede de academias Model Fitness quer reduzir a rotatividade de clientes. O projeto busca responder:

- Quais características estão mais associadas ao cancelamento?
- É possível prever quem tende a cancelar no mês seguinte?
- Quais perfis de clientes existem e quais têm maior risco?
- Que ações de retenção fazem sentido para esses perfis?

## Dados

4.000 clientes e 14 variáveis de perfil, contrato, gastos adicionais e frequência. Churn de **26,5%**. Sem linhas duplicadas. Dataset do bootcamp de Análise de Dados da TripleTen (ver [`data/README.md`](data/README.md)).

## Ações

- **Análise exploratória:** estatísticas descritivas, comparação entre quem ficou e quem saiu e matriz de correlação.
- **Seleção de variáveis:** remoção de uma variável de cada par muito correlacionado (0,97 e 0,95).
- **Modelagem:** divisão 80/20 e comparação entre Regressão Logística (dados padronizados) e Random Forest.
- **Segmentação:** dendrograma (método Ward) e K-means com 5 clusters (`n_init=10`, `random_state=0`).

![Matriz de correlação](images/matriz_correlacao.png)

## Resultados

| Métrica (validação) | Regressão Logística | Random Forest |
|:---|---:|---:|
| Acurácia | **90,25%** | 89,62% |
| Precisão | 79,13% | **81,42%** |
| Recall | **82,32%** | 75,25% |

A **Regressão Logística** foi escolhida por identificar uma parcela maior dos clientes que cancelam (recall).

![Churn por cluster](images/churn_por_cluster.png)

- **Cluster 2 (54,1%) e Cluster 0 (40,3%):** maior risco, com contratos mais curtos, menor tempo de casa e menor frequência. O Cluster 0 é formado por clientes que não moram nem trabalham perto da academia.
- **Cluster 1 (1,2%):** perfil mais fiel, com maior tempo de casa, frequência e gastos adicionais.
- **Cluster 3 (12,2%):** todos vieram por indicação de amigos.
- **Cluster 4 (26,7%):** próximo da média; reúne os clientes sem telefone cadastrado.

## Recomendações

1. Descontos progressivos e marcos de fidelidade para planos de 6 e 12 meses.
2. Incentivo a aulas em grupo e alerta quando a frequência do cliente cair.
3. Ampliação do programa de indicação de amigos.
4. Ofertas específicas para clientes mais jovens e para quem mora longe.
5. Aplicação mensal do modelo para priorizar contatos de retenção.

## Ferramentas

Python (Pandas, NumPy, Scikit-learn, SciPy, Matplotlib, Seaborn), Jupyter Notebook.

## Como reproduzir

Coloque `gym_churn_us.csv` em `data/raw/` e execute:

```bash
git clone https://github.com/CaioMoreiraDF/gym-churn-prediction.git
cd gym-churn-prediction
pip install -r requirements.txt
jupyter notebook notebooks/gym_churn_analysis.ipynb
```

## Estrutura

- `notebooks/`: análise completa.
- `images/`: gráficos usados neste README.
- `data/`: descrição e local do dataset.

## Limitações

As associações observadas não demonstram causalidade, e as recomendações precisam ser testadas (por exemplo, com testes A/B). Os modelos foram avaliados em uma única divisão treino/validação, com parâmetros padrão. Os clusters podem mudar entre versões das bibliotecas; as versões usadas estão em `requirements.txt` (Python 3.13.14).

**Autor:** Caio Moreira · [LinkedIn](https://linkedin.com/in/caio-moreira-freitas)
