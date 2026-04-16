# Sequência de Aprendizado

Roteiro sugerido para estudar matemática aplicada a Machine Learning e Inteligência Artificial, do básico ao avançado. Cada etapa apoia a seguinte.

---

## Etapa 1 — Pré-requisitos (Fundamentos)

Base matemática mínima antes de entrar em ML/IA.

1. **Matemática Básica**
   - Conjuntos, funções e notação matemática.
   - Somatórios, produtórios e notação Σ/Π.
   - Funções exponenciais e logarítmicas.

2. **Matemática Discreta** *(suporte para lógica e estruturas)*
   - Lógica proposicional e de predicados.
   - Combinatória básica (permutações, combinações).
   - Introdução a grafos (vértices, arestas, caminhos).

---

## Etapa 2 — Álgebra Linear

Linguagem dos dados em ML. Fundamental para redes neurais, PCA e muito mais.

1. Vetores: operações, norma, produto interno, ortogonalidade.
2. Matrizes: operações, transposição, inversa, determinante.
3. Sistemas lineares e eliminação gaussiana.
4. Espaços vetoriais, base e dimensão.
5. Transformações lineares.
6. **Autovalores e autovetores** — base para PCA e análise espectral.
7. **Decomposições matriciais** — SVD, LU, QR, Cholesky.
8. Aplicações: PCA, redução de dimensionalidade, embeddings.

---

## Etapa 3 — Cálculo

Essencial para treinar modelos via otimização.

1. Limites e continuidade.
2. Derivadas de uma variável.
3. Regras de derivação (cadeia, produto, quociente).
4. Derivadas parciais e gradiente (∇).
5. Jacobiano e Hessiana.
6. Integrais (definidas e indefinidas) — úteis em probabilidade.
7. Séries de Taylor e aproximações.
8. **Regra da cadeia multivariada** — base da retropropagação.

---

## Etapa 4 — Probabilidade e Estatística

Modelagem de incerteza, inferência e avaliação de modelos.

1. **Probabilidade**
   - Espaço amostral, eventos, axiomas.
   - Probabilidade condicional e independência.
   - **Teorema de Bayes** — fundamental para IA probabilística.
   - Variáveis aleatórias (discretas e contínuas).
   - Distribuições: Bernoulli, Binomial, Normal, Poisson, Exponencial.
   - Esperança, variância, covariância e correlação.

2. **Estatística**
   - Estatística descritiva.
   - Estimadores (viés, variância, MSE).
   - Máxima verossimilhança (MLE) e MAP.
   - Intervalos de confiança e testes de hipótese.
   - Inferência bayesiana.

---

## Etapa 5 — Otimização

Como os modelos aprendem.

1. Mínimos e máximos (condições de otimalidade).
2. **Gradiente descendente** e suas variantes (SGD, Momentum, Adam).
3. Otimização convexa.
4. Multiplicadores de Lagrange e restrições.
5. Otimização não-convexa (desafios em deep learning).
6. Regularização (L1, L2) como otimização restrita.

---

## Etapa 6 — Teoria da Informação

Base para funções de perda e modelos probabilísticos.

1. Entropia de Shannon.
2. Entropia cruzada (cross-entropy) — loss de classificação.
3. **Divergência KL** — comparação de distribuições.
4. Informação mútua.
5. Aplicações: compressão, VAEs, modelos generativos.

---

## Etapa 7 — Tópicos Avançados (aplicação em IA)

Integra tudo anterior em contextos modernos de ML/IA.

1. **Redes Neurais** — álgebra linear + cálculo + otimização.
2. **Retropropagação** — regra da cadeia em grafos computacionais.
3. **Modelos Probabilísticos** — Bayes, HMM, grafos probabilísticos.
4. **Processos Estocásticos** — cadeias de Markov, MCMC.
5. **Geometria da Informação** — variedades de distribuições.
6. **Teoria do Aprendizado Estatístico** — VC-dimension, PAC learning.
