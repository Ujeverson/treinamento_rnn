# 🧠 Redes Neurais Artificiais Aplicadas à Previsão da Demanda Energética de Edificações

## 1. Apresentação

Este projeto investiga experimentalmente a influência de diferentes estratégias de treinamento de Redes Neurais Artificiais (RNAs) na previsão das cargas energéticas de aquecimento e resfriamento de edificações.

O projeto foi desenvolvido no contexto da disciplina de Introdução às Redes Neurais Artificiais do Doutorado em Ciência da Computação do Instituto de Informática da Universidade Federal de Goiás (INF/UFG).

Além do desempenho preditivo, o trabalho busca proporcionar uma compreensão matemática, computacional e experimental dos mecanismos envolvidos no treinamento das redes neurais, valorizando a didática, a documentação do código e a reprodutibilidade científica.

## 2. Identificação

- **Autor:** Ujeverson Tavares Sampaio
- **Instituição:** Universidade Federal de Goiás (UFG)
- **Unidade acadêmica:** Instituto de Informática (INF)
- **Programa:** Doutorado em Ciência da Computação
- **Linha de pesquisa:** Sistemas Inteligentes e Aplicações (SIA)
- **Disciplina:** Introdução às Redes Neurais Artificiais
- **Ano:** 2026

## 3. Problema de pesquisa

Qual combinação de estratégias de inicialização de parâmetros, taxa de aprendizagem, escalonamento da taxa de aprendizagem, momentum, algoritmos de otimização e técnicas de regularização proporciona o melhor desempenho preditivo de uma rede neural artificial aplicada à previsão da demanda energética de edificações?

## 4. Objetivos

### 4.1. Objetivo geral

Investigar experimentalmente a influência de diferentes estratégias de treinamento no desempenho e na capacidade de generalização de uma rede neural artificial aplicada à previsão das cargas energéticas de aquecimento e resfriamento de edificações.

### 4.2. Objetivos específicos

- Implementar uma rede neural do tipo Multilayer Perceptron (MLP).
- Comparar diferentes métodos de inicialização de pesos.
- Investigar a influência da taxa de aprendizagem na convergência.
- Avaliar estratégias de escalonamento da taxa de aprendizagem.
- Analisar os efeitos da utilização de momentum.
- Comparar os algoritmos de otimização RMSProp e Adam.
- Investigar os efeitos das técnicas de regularização Dropout e L2.
- Avaliar o desempenho preditivo por meio de métricas estatísticas.
- Identificar a melhor configuração entre as estratégias experimentadas.
- Analisar a capacidade de generalização do modelo.
- Disponibilizar código documentado e experimentos reproduzíveis.

## 5. Base de dados

O projeto utiliza o dataset Energy Efficiency, disponibilizado pelo UCI Machine Learning Repository e desenvolvido por Athanasios Tsanas e Angeliki Xifara (2012).

A base contém:

- 768 observações provenientes de simulações;
- 12 geometrias de edificações;
- 8 variáveis explicativas;
- 2 variáveis de resposta contínuas.

### 5.1. Variáveis explicativas

| Variável | Descrição |
|----------|-----------|
| X1 | Compacidade relativa |
| X2 | Área superficial |
| X3 | Área das paredes |
| X4 | Área da cobertura |
| X5 | Altura total |
| X6 | Orientação da edificação |
| X7 | Área envidraçada |
| X8 | Distribuição da área envidraçada |

### 5.2. Variáveis de resposta

| Variável | Descrição |
|----------|-----------|
| Y1 | Carga energética de aquecimento (Heating Load) |
| Y2 | Carga energética de resfriamento (Cooling Load) |

**Fonte:** https://archive.ics.uci.edu/dataset/242/energy+efficiency

**DOI:** https://doi.org/10.24432/C51307

**Licença do dataset:** Creative Commons Attribution 4.0 International (CC BY 4.0).

## 6. Arquitetura da rede neural

Foi utilizada uma rede neural do tipo Multilayer Perceptron (MLP), com duas camadas ocultas e duas saídas contínuas.

| Camada | Neurônios | Função de ativação |
|--------|-----------|-------------------|
| Entrada | 16 | — |
| Oculta 1 | 64 | ReLU |
| Oculta 2 | 32 | ReLU |
| Saída | 2 | Linear |

A camada de entrada possui 16 características após a aplicação da codificação one-hot nas variáveis categóricas.

### Configuração geral

- **Arquitetura:** MLP.
- **Aprendizagem:** supervisionada.
- **Problema:** regressão com múltiplas saídas.
- **Parâmetros treináveis:** 3.234.
- **Função de perda:** Mean Squared Error (MSE).
- **Épocas:** 100.
- **Batch size:** 32.
- **Sementes aleatórias:** 42, 123 e 2026.

## 7. Metodologia experimental

A metodologia consiste na construção de um modelo de referência (baseline) e na alteração controlada das estratégias de treinamento, permitindo analisar a influência de cada fator sobre o desempenho da rede neural.

### 7.1. Fatores investigados

| Fator | Configurações experimentadas |
|-------|------------------------------|
| Inicialização | Glorot Uniform e He Normal |
| Learning rate | 0,001 e 0,0001 |
| Escalonamento | Constante, Step Decay e Exponential Decay |
| Momentum | 0,0 e 0,9 |
| Otimizador | RMSProp e Adam |
| Regularização | Sem regularização explícita, Dropout e L2 |

### 7.2. Matriz de experimentos

| Identificação | Experimento |
|---------------|-------------|
| E01 | Modelo de referência (baseline) |
| E02 | Inicialização He Normal |
| E03 | Learning rate reduzido |
| E04 | Step Decay |
| E05 | Exponential Decay |
| E06 | RMSProp com momentum 0,9 |
| E07 | Otimizador Adam |
| E08 | Regularização Dropout |
| E09 | Regularização L2 |
| E10 | Combinação das melhores estratégias individuais |

Cada configuração é executada com três sementes aleatórias, possibilitando analisar a média e a variabilidade dos resultados.

### 7.3. Divisão dos dados

| Conjunto | Observações | Percentual aproximado |
|----------|-------------|-----------------------|
| Treinamento | 537 | 70% |
| Validação | 115 | 15% |
| Teste | 116 | 15% |

As transformações de pré-processamento são ajustadas exclusivamente com os dados de treinamento, evitando o vazamento de informações (data leakage).

A seleção dos hiperparâmetros é realizada com base no desempenho no conjunto de validação.

### 7.4. Experimento suplementar

Além da divisão aleatória dos registros, foi realizado um experimento com separação dos dados por geometria das edificações.

Essa abordagem permite investigar a capacidade do modelo de generalizar para famílias geométricas que não estiveram presentes durante seu treinamento.

Ao todo, foram realizados 60 treinamentos, considerando os dois protocolos experimentais.

## 8. Fundamentação matemática

A implementação contempla os seguintes conceitos:

- Propagação direta (forward propagation);
- Retropropagação (backpropagation);
- Álgebra linear e operações matriciais;
- Cálculo diferencial e regra da cadeia;
- Gradiente descendente;
- Inicialização de parâmetros;
- Funções de ativação;
- Funções de perda;
- Momentum;
- Otimização adaptativa;
- Regularização;
- Validação de gradientes por diferenças finitas.

A rede neural foi implementada utilizando NumPy, possibilitando maior transparência na compreensão dos procedimentos matemáticos envolvidos no treinamento.

## 9. Métricas de avaliação

Foram utilizadas as seguintes métricas de regressão:

- **MSE:** Mean Squared Error;
- **RMSE:** Root Mean Squared Error;
- **MAE:** Mean Absolute Error;
- **R²:** Coeficiente de determinação;
- Tempo computacional de treinamento;
- Desvio-padrão dos resultados entre diferentes sementes.

Também foram construídos gráficos para analisar a convergência, a evolução da função de perda, o desempenho preditivo e a distribuição dos resíduos.

## 10. Resultados

No protocolo de divisão aleatória, a configuração com RMSProp e momentum de 0,9 apresentou o menor erro de validação entre as configurações experimentadas.

| Métrica de teste | Aquecimento | Resfriamento |
|------------------|-------------|--------------|
| MAE | 0,3850 | 0,5564 |
| RMSE | 0,5002 | 0,8132 |
| R² | 0,9974 | 0,9923 |

A melhor configuração apresentou uma redução aproximada de 42,5% na RMSE média de validação em relação ao modelo baseline.

### 10.1. Comparação com a regressão linear

| Modelo | RMSE média de teste |
|--------|---------------------|
| Regressão linear | 2,8109 |
| Rede neural artificial | 0,6567 |

### 10.2. Análise de generalização

| Métrica | Divisão aleatória | Divisão por geometria |
|---------|-------------------|-----------------------|
| RMSE média | 0,6567 | 3,4792 |
| R² - Aquecimento | 0,9974 | 0,0651 |
| R² - Resfriamento | 0,9923 | -0,0734 |

Os resultados evidenciam a importância da metodologia de divisão dos dados na avaliação da capacidade de generalização de modelos de aprendizagem de máquina.

Os resultados completos, incluindo tabelas, gráficos e históricos de treinamento, estão disponíveis nos respectivos diretórios do projeto.

## 11. Tecnologias utilizadas

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- OpenPyXL
- Jupyter Notebook
- Google Colaboratory
- GitHub

## 12. Estrutura do repositório

```text
energia_edificacoes/
├── README.md
├── ROTEIRO_VIDEO.md
├── requirements.txt
├── experimentos.py
├── energia_edificacoes.ipynb
├── data/
│   ├── ENB2012_data.xlsx
│   └── FONTE.md
├── resultados/
│   ├── configuracoes.csv
│   ├── ranking_validacao.csv
│   ├── teste_vencedor.csv
│   ├── historico.csv
│   ├── resumo.json
│   └── gráficos e pesos da rede
└── resultados_geometria/
    └── resultados suplementares
```

## 13. Como executar o projeto

### 13.1. Google Colab

1. Acesse https://colab.research.google.com/
2. Abra o arquivo `energia_edificacoes.ipynb`.
3. Execute as células sequencialmente.
4. Analise as tabelas, métricas e gráficos gerados.

### 13.2. Execução local

Instale as dependências:

```bash
pip install -r requirements.txt
```

Execute os experimentos principais:

```bash
python experimentos.py
```

Execute os experimentos suplementares:

```bash
python experimentos.py --split grouped --output resultados_geometria
```

## 14. Reprodutibilidade científica

O projeto foi estruturado considerando boas práticas de experimentação computacional:

- Controle de sementes aleatórias;
- Padronização das configurações experimentais;
- Separação entre treinamento, validação e teste;
- Prevenção de vazamento de dados;
- Documentação dos hiperparâmetros;
- Repetição dos experimentos;
- Exportação dos resultados;
- Validação matemática dos gradientes;
- Disponibilização do código-fonte e da base de dados.

## 15. Limitações

A base de dados utilizada é proveniente de simulações computacionais de um conjunto limitado de geometrias de edificações.

Consequentemente, os resultados não devem ser interpretados como evidência de desempenho em edificações reais ou em qualquer configuração arquitetônica.

A comparação experimental também não pretende demonstrar a superioridade universal de determinado algoritmo de otimização, mas identificar a melhor configuração dentro das condições investigadas.

## 16. Conclusão

O projeto demonstra como diferentes estratégias de treinamento podem influenciar a convergência, o desempenho preditivo e a capacidade de generalização de redes neurais artificiais.

A comparação entre os experimentos reforça a importância da seleção criteriosa dos hiperparâmetros, do controle experimental e da avaliação crítica dos resultados.

O material foi desenvolvido com finalidade acadêmica e didática, podendo servir como referência para estudantes e pesquisadores interessados nos fundamentos matemáticos e computacionais das redes neurais artificiais.

## 17. Apresentação em vídeo

A apresentação aborda:

- Contextualização do problema;
- Fundamentação matemática;
- Arquitetura da rede neural;
- Implementação computacional;
- Estratégias de treinamento;
- Metodologia experimental;
- Análise dos resultados;
- Discussões e conclusões.

**Link do vídeo:** inserir após a publicação.

## 18. Referência

TSANAS, A.; XIFARA, A. Energy Efficiency [Dataset].
UCI Machine Learning Repository, 2012.
DOI: https://doi.org/10.24432/C51307

---
**Ujeverson Tavares Sampaio** - Doutorando  
PPGCC - INF/UFG
Linha de Pesquisa: Sistemas Inteligentes e Aplicações (SIA)
