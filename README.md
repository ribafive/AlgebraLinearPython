# 📐 Álgebra Linear com Python

Estudos de **Álgebra Linear** feitos em Python com **NumPy**, **Matplotlib** e **SciPy**. Cada arquivo trata de um conceito: vetores, matrizes, determinantes, matriz inversa, sistemas lineares e algumas aplicações, como transformações lineares, fractais e programação linear.

Os exercícios foram feitos acompanhando o curso *Álgebra Linear com Python*, do instrutor Rafael F. V. C. Santos.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)

---

## 📂 Organização

### 1. Vetores — [`01-vetores`](01-vetores)

| Arquivo | Conteúdo |
|---------|----------|
| `EstudoArray.py` | Criando vetores com `np.array` e a diferença entre lista e array |
| `Vetores.py` | Soma de vetores, primeiro na mão com `for` e depois com NumPy |
| `ProdutoArray.py` | Produto elemento a elemento, produto escalar e módulo de um vetor |
| `AnguloVetor.py` | Ângulo entre dois vetores, com gráfico |
| `PlotVetores.py` | Desenhando vetores e a soma deles no plano com Matplotlib |

### 2. Matrizes — [`02-matrizes`](02-matrizes)

| Arquivo | Conteúdo |
|---------|----------|
| `MatrizPython.py` | Criando matrizes com `np.array` e `np.matrix` |
| `MatrizLinhaColunaNulaDiagonalIdentidade.py` | Matriz linha, coluna, nula, diagonal e identidade |
| `SliceFatiamentoMatriz.py` | Fatiamento (slicing), referência e cópia de matrizes |
| `SliceFatiamentoMatrizAula2.py` | Mais exemplos de fatiamento |
| `OperacoesMatrizes.py` | Soma, subtração, multiplicação por escalar e produto matricial |
| `Transposta.py` | Matriz transposta e verificação das suas propriedades |

### 3. Determinantes — [`03-determinantes`](03-determinantes)

| Arquivo | Conteúdo |
|---------|----------|
| `Determinante.py` | Cálculo de determinantes com `np.linalg.det` |
| `PropriedadesDeterminantes.py` | Verificação de 7 propriedades dos determinantes |

### 4. Matriz inversa — [`04-matriz-inversa`](04-matriz-inversa)

| Arquivo | Conteúdo |
|---------|----------|
| `MatrizInversa.py` | Quando a inversa existe e como calcular com `np.linalg.inv` |
| `PropriedadesMatrizesInversas.py` | Verificação das propriedades da matriz inversa |

### 5. Sistemas lineares — [`05-sistemas-lineares`](05-sistemas-lineares)

| Arquivo | Conteúdo |
|---------|----------|
| `Escalonamento.py` | Resolução de um sistema 3×3 por escalonamento, passo a passo |
| `RegraDeCramer.py` | Sistemas 2×2 e 3×3 pela Regra de Cramer |
| `SistemaInversaMatriz.py` | Resolução de sistemas com a matriz inversa (X = A⁻¹·B) |
| `VisaoGeoSistemas.py` | Interpretação geométrica: retas que se cruzam e retas paralelas |

### 6. Aplicações — [`06-aplicacoes`](06-aplicacoes)

| Arquivo | Conteúdo |
|---------|----------|
| `TransformacoesLineares.py` | Exemplos do dia a dia modelados como transformações lineares |
| `FractalSamambaia.py` | Samambaia de Barnsley gerada com transformações lineares aleatórias |
| `Simplex.py` | Problema de maximização resolvido com programação linear (`scipy.optimize.linprog`) |

---

## 🚀 Como rodar

Instale as bibliotecas:

```bash
pip install numpy matplotlib scipy
```

Rode qualquer arquivo, por exemplo:

```bash
python 05-sistemas-lineares/RegraDeCramer.py
```

---

Feito por **Danilo Ribacinko**, estudante de Engenharia de Computação na UFSC, campus Araranguá.
