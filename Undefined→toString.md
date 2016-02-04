Always returns empty string for Undefined values.

```php
Undefined->toString()
```

For the values of other types, returns string which depends on the variable's type and value:

```smarty
<div>{{UNDEFINED_VALUE->toString}} = </div>
<div>{{'STRING_VALUE'->toString}} = STRING_VALUE</div>
<div>{{true->toString}} = true</div>
```