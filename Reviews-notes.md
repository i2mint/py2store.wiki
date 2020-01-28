


# Jan 28 - Session notes

* Question on SO: https://stackoverflow.com/questions/59904817/extending-wrapping-python-collections

## projects that use "class Meta"

* Django's Model and Form definitions
* WTForm
* Marshmallow

## Techniques

* https://docs.python.org/3/reference/datamodel.html#customizing-class-creation

## Mapping adapter definitions

* Audience: Data scientist / data engineer

Mappings consist 

## Example

```python
class FilenameMapper(Translator):
    def private(self, public, context):
        # filename -> full path
        return os.path.join(context.base, public)

    def public(self, private, context):
        return os.path.relative(...)


class MyKVStore(KVStore):
    class Meta:
        store = FilesystemStore("/path/to/something")
        keys = FilenameMapper()
        values = TextMapper(encoding="utf8")


print(MyKVStore)
# MyKVStore(store=<default>


class MoreComplex(KVStore):
    class Meta:
        store = ....
        keys = SpecialisedKeyValueTransformer(store)
        values = keys.valuetranformer()
```

-------

### Thor

```python
def wrap_kvs(
  store, name, *,
  key_of_id=None, id_of_key=None, obj_of_data=None, data_of_obj=None, postget=None)
```


```python
class MyStore(Store):
  def _id_of_key(self, k):
    return _id
```