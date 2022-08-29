# Why?

For example, if you do not want to display everything, only a part or even if your class has an `__init__` which has attributes to enter.

# How

## For custom methods:
Add this to your class code.
```py
@staticmethod
def get_methods_list():
    return [first_method, second_method, etc]
```

## For custom attribut:
Add this to your class code.
```py
@staticmethod
def get_attributs_list():
    return [{"name": "first_attr_name", "value": "first_attr_value"}, {"name": "second_attr_name", "value": "second_attr_value"}, {"name": "etc.", "value": "etc."}]
```

# Version
This will appear in version 3.0