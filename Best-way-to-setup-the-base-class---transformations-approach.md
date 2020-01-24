What is a good approach to create base `collections.abc` interfaces that can be easily wrapped into key/value transformers?

Consider the following code that provides a `Mapping` interface to listing and reading files. 

```python
from collections.abc import Mapping
import os

class FileReader(Mapping):
    """Read data from files under a given rootdir. Keys must be absolute file paths.
    """
    def __init__(self, rootdir):
        self.rootdir = rootdir

    def __getitem__(self, k):
        with open(k, 'rb') as fp:
            data = fp.read()
        return data

    def __iter__(self):
        yield from filter(os.path.isfile, map(lambda x: os.path.join(self.rootdir, x), os.listdir(self.rootdir)))

    def __len__(self):
        return sum(1 for _ in self)
```

A demo of what you can do with this:
```python
>>> fr = FileReader('/Users/twhalen/tmp/')
>>> list(fr)  # list (full) file paths in folder
['/Users/twhalen/tmp/example.py', '/Users/twhalen/tmp/some.pkl']
>>> fr['/Users/twhalen/tmp/example.py']  # get binary contents of file
b'import collections as my_favorite_module\nprint("hello world")\n'
>>> fr['/Users/twhalen/tmp/some.pkl']  # get binary contents of file
b'\x80\x03]q\x00(K\x01]q\x01(K\x02K\x03ee.'
```

We can change much of the behavior of the above class simply by specifying how to transform keys and/or values. 

For example, if we want keys to be expressed as relative paths instead of full paths, and that values coming from a `.pkl` file be deserialized using `pickle.load`, we simply need to wrap our class using the functions:

```python
import pickle
from io import BytesIO

def newkey_to_oldkey(self, newkey):
    return os.path.join(self.rootdir, newkey)

def oldkey_to_newkey(self, oldkey):
    if oldkey.startswith(self.rootdir):
        return oldkey[len(self.rootdir):]
    else:
        raise ValueError(f"{oldkey} should start with {self.rootdir}")

def oldval_to_newval(self, k, v):
    if k.endswith('.pkl'):
        return pickle.load(BytesIO(v))
    return v
```

One way we could wrap our original class is to do this:

```python
class MyFileReader(FileReader):
    def __getitem__(self, k):
        oldkey = newkey_to_oldkey(self, k)  # transform the incomming key (make a full path)
        oldval = super().__getitem__(oldkey)  # call the parent's getitem with the oldkey
        return oldval_to_newval(self, k, oldval)  # transform oldval before returning it to the user

    def __iter__(self):
        yield from (oldkey_to_newkey(self, oldkey) for oldkey in super().__iter__())
```

Demo:
```python
>>> fr = MyFileReader('/Users/twhalen/tmp/')
>>> list(fr)
['example.py', 'some.pkl']
>>> fr['example.py']  # contents of file (still raw binary)
b'import collections as my_favorite_module\nprint("hello world")\n'
>>> fr['some.pkl']  # contents of pkl file is given already deserialized!
[1, [2, 3]]
```

It's fine to do this with a small example, but it won't do if I have many different `MutableMapping` classes, containing more than a few key/value methods, and I wanted to offer users an easy fail safe way to wrap the classes with their own key/value transformers.

Something more "automated" is in order. I envision the base MutableMapping classes being annotated with `Key` and `Value` types that would allow appropriately annotated key/value transformers to "automatically know" where to be applied.

I'm not sure what mix of subclassing, delegation, decorators, and possibly even meta-classes, would achieve such elegance.
