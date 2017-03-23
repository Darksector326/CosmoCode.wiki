1. <a href="#python">python</a>
2. <a href="#c++">C++</a>
3. <a href="#fortran">fortran</a>
4. <a href="#idl">IDL</a>
5. <a href="#bash">Bash</a>

<a name='python' />

# Python

## Import from sibling directory

Assuming you have the following directory structure:

```bash
package
├── file2.py
├── notebooks
│   ├── notebook.ipynb
├── src
│   ├── core.py
│   ├── __init__.py
```
It's not straightforward to import things from `src` in the notebook. Here, the following snippet allows imports from sibling directories: 

```python
import sys, os

pathup = os.path.abspath(os.path.join(
    os.path.dirname('__file__'), os.path.pardir))
sys.path.insert(0, pathup)
```

## Merging two dicts in python3

```python
>>> x = {'a': 1, 'b': 2}
>>> y = {'b':3, 'c': 4}
>>> z = {**x, **y}
>>> z
{'c': 4, 'b': 3, 'a': 1}
```

<a name='c++' />

# C++

<a name='fortran' />

# fortran

<a name='idl' />

# IDL

<a name='bash' />

# Bash
