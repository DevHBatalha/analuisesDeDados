# Data Analysis Lab

A practical learning repository by **Hélio Domingos Tavares Batalha**, documenting hands-on data analysis exercises in Python.

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Arrays-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)

## Overview

The current notebooks focus on NumPy fundamentals, array dimensions and indexing. Pandas, Streamlit and databases are planned areas of study.

## Project structure

```text
analuisesDeDados/
├── README.md
└── python_numpy/
    ├── fundamentos.ipynb
    ├── dimensao.ipynb
    ├── indexacao.ipynb
    └── fatiamento.ipynb
```

## Notebook index

| Notebook | Topics | Status |
| --- | --- | --- |
| [Fundamentals](./python_numpy/fundamentos.ipynb) | Importing NumPy, creating arrays, checking types, arithmetic and mean | Practised |
| [Dimensions](./python_numpy/dimensao.ipynb) | 1D to 4D arrays, `ndim`, `shape` and `zeros()` | Practised |
| [Indexing](./python_numpy/indexacao.ipynb) | Elements, rows, columns, slices, Boolean masks and updates | Practised |
| [Slicing](./python_numpy/fatiamento.ipynb) | Dedicated notebook for further slicing exercises | Empty / planned |

## Getting started

Install Python 3 and open a terminal in the project folder. Install the notebook dependencies in your chosen Python environment.

```bash
python -m pip install numpy jupyter
```

Open the notebooks in VS Code with the Python and Jupyter extensions, or start Jupyter with the command below.

```bash
jupyter notebook
```

Select the same Python environment where NumPy is installed. Run cells from top to bottom so that imports and variables exist before they are used. In VS Code, **Run All** executes the notebook cells in order.

## NumPy examples

### Fundamentals

Create an array and inspect its type. Arithmetic is applied to each element.

```python
import numpy as np

lista = np.array([1, 2, 3, 4, 5])
print(type(lista))       # numpy.ndarray
print(lista + 10)        # [11 12 13 14 15]
print(lista * 2)         # [ 2  4  6  8 10]
print(np.mean(lista))    # 3.0
```

### Dimensions and shape

`ndim` returns the number of axes. `shape` returns a tuple containing the length of each axis.

| Example | ndim | shape |
| --- | --- | --- |
| `np.array([1, 2, 3, 4, 5])` | 1 | `(5,)` |
| `np.array([[1, 2, 3], [4, 5, 6]])` | 2 | `(2, 3)` |
| `np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])` | 3 | `(2, 2, 2)` |
| `np.zeros((2, 3, 4, 5))` | 4 | `(2, 3, 4, 5)` |

The 4D example contains 120 values. A colour image can be represented as height × width × colour channels.

### Indexing and slicing

NumPy indexes start at zero. For a 2D array, use `array[row, column]`.

```python
array = np.array([[10, 20, 30],
                  [40, 50, 60],
                  [70, 80, 90]])

print(array[1, 2])       # 60
print(array[0])          # [10 20 30]
print(array[:, 1])       # [20 50 80]
print(array[0:2, 1:3])   # [[20 30], [50 60]]
print(array[array > 50]) # [60 70 80 90]
array[1, 1] = 100
```

A slice includes its start and excludes its stop. The colon alone selects all entries along that axis. A Boolean mask selects values for which the condition is true.

## Learning roadmap

- [x] NumPy array creation and arithmetic
- [x] Dimensions and shapes
- [x] Indexing and introductory slicing
- [ ] Expand the dedicated slicing notebook
- [ ] Pandas data manipulation
- [ ] Database connections and SQL
- [ ] Streamlit dashboards

## Notes

The notebook examples are for learning and can be run interactively. Some cell explanations are in Portuguese. The roadmap will be updated as new exercises are added.

## Author

**Hélio Domingos Tavares Batalha** · [GitHub](https://github.com/DevHBatalha)
