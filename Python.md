### Accessing list items without throwing exceptions
Sometime you need to grab list items even if you don't know if they exist yet. This can result in exceptions being thrown, but a way to get around that is by converting the list to a dict, then using `dict.get()` to access the list.
```Python
ls = ['a', 'b', 'c']
dict(enumerate(ls)).get(3)
```