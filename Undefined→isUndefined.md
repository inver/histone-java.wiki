Always returns true for Undefined values.

```php
Undefined->isUndefined()
```

For the values of other types, always returns false:

```smarty
<div>{{UNDEFINED_VALUE->isUndefined}} = true</div>
<div>{{'STRING_VALUE'->isUndefined}} = false</div>
```