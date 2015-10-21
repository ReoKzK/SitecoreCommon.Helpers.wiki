##Checking fields

FieldsHelper provides some methods that help checking fields state.

```c#
bool HasField(Item item, String key)
```

**HasField** method checks if specified Item has specified field. If there is no such field, warning is logged:

```c#
"FieldsHelper: There is no field '{FieldName}' in item {ItemID} ({ItemPath}) based on template {TemplateID} ({TemplateName})"
```