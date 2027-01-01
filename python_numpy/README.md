# Estudos de NumPy

Este diretório reúne os meus apontamentos e exercícios práticos de **NumPy**, biblioteca de Python usada para trabalhar com arrays e dados numéricos.

## Conteúdos em estudo

| Ficheiro | Tema | O que pratico |
| --- | --- | --- |
| [`fundamentos.ipynb`](fundamentos.ipynb) | Fundamentos | Criar arrays e conhecer operações básicas do NumPy. |
| [`dimensao.ipynb`](dimensao.ipynb) | Dimensões | Identificar arrays 1D, 2D e 3D e consultar a propriedade `ndim`. |
| [`dimensao_1.ipynb`](dimensao_1.ipynb) | Dimensões — exercícios | Continuar a observar a estrutura e os níveis de listas dentro dos arrays. |
| [`reshape.ipynb`](reshape.ipynb) | `reshape` | Mudar a forma de um array, por exemplo, de 1D para 2D, mantendo o mesmo número de elementos. |
| [`indexacao.ipynb`](indexacao.ipynb) | Indexação | Aceder a elementos e posições específicas de um array. |
| [`fatiamento.ipynb`](fatiamento.ipynb) | Fatiamento (*slicing*) | Selecionar partes de arrays e matrizes, incluindo linhas e colunas. |
| [`copy.ipynb`](copy.ipynb) | Cópia e vista (*view*) | Comparar uma cópia independente com uma vista que partilha os dados do array original. |
| [`funcao.ipynb`](funcao.ipynb) | Funções | Praticar funções e operações disponíveis para arrays NumPy. |
| [`iteracao.ipynb`](iteracao.ipynb) | Iteração | Percorrer arrays com ciclos, `np.nditer()` e `np.ndenumerate()`, incluindo uma condição `if`. |

## Ideias importantes

- **Array 1D:** uma sequência, como `np.array([1, 2, 3])`.
- **Array 2D:** linhas e colunas, como `np.array([[1, 2, 3], [4, 5, 6]])`.
- **Array 3D:** arrays 2D agrupados em mais um nível. Para contar as dimensões, observa quantos eixos existem; confirma com `array.ndim`.
- **`shape`:** mostra o tamanho de cada eixo. Por exemplo, uma matriz com 3 linhas e 3 colunas tem `shape` igual a `(3, 3)`.
- **`reshape`:** reorganiza os elementos. O produto das dimensões de destino tem de ser igual ao número total de elementos.
- **Cópia e vista:** `copy()` cria dados independentes; `view()` cria outro acesso aos mesmos dados, pelo que alterações podem refletir-se no array original.
- **Índices:** em Python começam em `0`. Em arrays 2D, indicam-se primeiro a linha e depois a coluna, por exemplo `array[1, 2]`.
- **Fatiamento:** usa o formato `início:fim:passo`; o índice `fim` fica de fora. Em 2D, pode ser aplicado a cada eixo, por exemplo `array[linhas, colunas]`.
- **Iteração:** `np.nditer()` percorre os valores; `np.ndenumerate()` permite obter também os índices.

## Importar o NumPy

Nos notebooks, o NumPy costuma ser importado com o alias `np`:

```python
import numpy as np

array = np.array([1, 2, 3, 4])
print(array)
print(array.ndim)
print(array.shape)
```

## Como acompanhar os exercícios

1. Abre um notebook (`.ipynb`) no VS Code.
2. Executa as células pela ordem, para que variáveis como `array` já estejam definidas quando forem usadas.
3. Compara o resultado apresentado com o código e altera os valores para testar o que muda.
4. Consulta este README para localizar o tema e rever os conceitos principais.

> Os notebooks são material de estudo em evolução; os exemplos e explicações podem ser ampliados à medida que avanço.
