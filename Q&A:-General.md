**Q: Argh! Does this mean I have to learn another system?**

Not at all. It's one of the things py2store aims to address: Not having to learn a new system. You already know dicts if you know python. Now for most operations, you can just pretend that your store is a dict, and py2store will take care of translating it to s3, mongoDB, sql, etc. You have plenty of stores you can use out-of-the-box. Of course, if you want/need to do something that is not covered, then you'll need to learn a few things on how to extend stores to your use case. But we try to make _that_ easy as well.

**Q: But I'm used to saying 'write' to write or 'read' to read data. I'll need to at least change that!**

If you really want to use different words for the these operations you can. It's as easy as:
```python
from py2store.trans import insert_aliases
insert_aliases(store, write='write', read='read', delete='remove', list='show', count='num_of_items')
```
and voilà: You can now have those methods you like to use: write, read, remove, show, and num_of_items!
