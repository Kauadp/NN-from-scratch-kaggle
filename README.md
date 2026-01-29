# 🚀 Redes Neurais do Zero — MLP no Kaggle (Sem Bibliotecas de ML)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![NumPy](https://img.shields.io/badge/NumPy-Linear%20Algebra-orange?logo=numpy)
![No ML Libraries](https://img.shields.io/badge/Machine%20Learning%20Libraries-None-red)
![Kaggle](https://img.shields.io/badge/Kaggle-Accuracy%200.972-20beff?logo=kaggle)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Visão Geral

Este projeto implementa uma **Rede Neural do zero**, utilizando apenas a biblioteca **NumPy** para operações matriciais. O objetivo foi resolver o clássico desafio do **MNIST** (classificação de dígitos manuscritos) através de uma implementação manual dos conceitos fundamentais de Deep Learning.

A rede foi construída com:
- **Camada de Entrada:** 784 neurônios (pixels 28x28).
- **Camada Oculta:** 124 neurônios com ativação ReLU.
- **Camada de Saída:** 10 neurônios com ativação Softmax (classificação de 0 a 9).

Todo o pipeline foi implementado manualmente:
- Normalização de pixels (escala de 0 a 1).
- Inicialização aleatória de pesos e bias.
- Algoritmo de **Forward Propagation**.
- Implementação da função de perda **Cross-Entropy**.
- Algoritmo de **Backpropagation** para cálculo de gradientes.
- Otimização via **Gradient Descent**.

---

## Resultados no Kaggle

- ✅ **Accuracy Score: 0.97257**

O modelo alcançou uma acurácia de aproximadamente **97.2%** nos dados de submissão do Kaggle, demonstrando que uma implementação manual sólida pode competir com frameworks de alto nível.

---

## Resultados Visuais

---

### Predições na Prática
Exemplo visual de como a rede interpreta as imagens de teste após o treinamento:

![Exemplo Predição](imgs/pred.png) 

---

### Resultado Kaggle
Resutaldo obtido no Kaggle:

![Exemplo Predição](imgs/score.png) 

---

## 🧠 Matemática da Implementação

A rede utiliza conceitos puros de cálculo e álgebra linear:

### ⚡ Funções de Ativação
- **ReLU (Hidden Layer):** $f(z) = \max(0, z)$
- **Softmax (Output Layer):** Utilizada para transformar as saídas em probabilidades que somam 1.

### 📉 Backpropagation (Forma Conceitual)
O ajuste dos pesos é feito através da regra da cadeia, onde calculamos o erro na saída e o propagamos de volta para atualizar a camada oculta:

1. **Erro na Saída ($\delta_2$):** Diferença entre a predição ($\hat{y}$) e o valor real ($y$).
2. **Gradiente dos Pesos ($dW_2$):** Produto externo entre o erro e as ativações da camada anterior.
3. **Erro na Camada Oculta ($\delta_1$):** Erro da saída retropropagado através dos pesos e multiplicado pela derivada da ReLU.

---

## ⚙️ Tecnologias Utilizadas

- **Python**
- **NumPy** (Álgebra Linear e matrizes)
- **Pandas** (Manipulação de dados CSV)
- **Matplotlib** (Visualização das imagens)

🚫 **Nenhuma biblioteca de Machine Learning** (Scikit-Learn, TensorFlow ou PyTorch) foi utilizada para a lógica da rede neural.

---

## 👤 Autor

**Kauã Dias**  
Estudante de Estatística e entusiasta de Ciência de Dados

- 🐙 GitHub: https://github.com/Kauadp  
- 🔗 LinkedIn: https://www.linkedin.com/in/kauad/

---

## 📚 Referências Teóricas

[1] Friedman, J. H. (2001).  
**Greedy Function Approximation: A Gradient Boosting Machine**

[2] Breiman, L. (2001).  
**Random Forests**

[3] Hastie, T.; Tibshirani, R.; Friedman, J.  
**The Elements of Statistical Learning (ESL)** — Springer.

[4] James, G.; Witten, D.; Hastie, T.; Tibshirani, R.  
**An Introduction to Statistical Learning (ISLR)** — Springer.

[5] Lay, D. C.; Lay, S. R.; McDonald, J. J.  
**Álgebra Linear e Suas Aplicações** — Pearson.

[6] Stewart, J.  
**Cálculo — Volumes 1 e 2** — Cengage Learning.