# Custom Stencil filters

Stencil provides a lot of filters out of the box. A filter transforms a value in the template into something else.
A very simple example is
```
{{ name|uppercase }}
```

that will render a string `name` value of `CustomName` into `CUSTOMNAME`.

Murray internally implements some custom filters that are especially useful when dealing with class names and variable names:

- `firstLowerCase`: lowecase only on first character (useful for variables): `{{ name|firstLowercase }}`
- `firstUpperCase`: uppercase only on first character (useful for class names): `{{ name|firstUppercase }}` 