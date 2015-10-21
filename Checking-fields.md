##Checking fields

FieldsHelper provides some methods that help checking fields state.

###HasField
```c#
bool HasField(Item item, String key);
```

HasField method checks if specified Item has specified field. If there is no such field, warning is logged:

```c#
"FieldsHelper: There is no field '{FieldName}' in item {ItemID} ({ItemPath}) based on template {TemplateID} ({TemplateName})"
```

###HasNotEmptyField
```c#
bool HasNotEmptyField(Item item, String key);
```

HasNotEmptyField method is similiar to HasField. It checks if specified Item has specified field and that field is not empty. If there is no such field, the same warning is logged.

###HasCheckedCheckboxField
```c#
bool HasCheckedCheckboxField(Item item, String key);
```

HasCheckedCheckboxField method checks if specified Item has specified checkbox field and that field is checked. If there is no such field, the same warning is logged.