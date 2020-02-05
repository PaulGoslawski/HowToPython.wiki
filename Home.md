Welcome to the HowToPython wiki!

### Dictionary
Create a new dictionary with (class constructor):

```python
d = dict(felix = (24,"fgia"), paul = (36,"fgia"))
```

or (literals):
```python
d = {'felix': (24, 'fgia'), 'paul': (36, 'fgia')}
```

loop over dict with:
```python
In [29]: for item in d.items():
    ...:     name = item[0]
    ...:     value = item[1]
    ...:     age = value[0]
    ...:     group = value[1]
    ...:     print(f"{name} is {age} years old and works in the {group} group!")
    ...:     
felix is 24 years old and works in the fgia group!
paul is 36 years old and works in the fgia group!
```

or use the more concise and pythonic syntax:
```python
In [30]: for name, (age, group)in d.items():
    ...:     print(f"{name} is {age} years old and works in the {group} group!")
    ...:     
felix is 24 years old and works in the fgia group!
paul is 36 years old and works in the fgia group!
```