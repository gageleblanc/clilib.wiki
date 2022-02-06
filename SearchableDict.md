SearchableDict is a class that works just like a regular dict with the added functionality of being able to get and set 
values based on simple dot separated pathing.

Example:
```
>>> from clilib.util.dict import SearchableDict
>>> d = SearchableDict()
>>> d.set_path("foo.bar", "baz")
>>> d.get_path("foo.bar")
'baz'
>>> d.get_path("foo.baz", "None!")
'None!'
```