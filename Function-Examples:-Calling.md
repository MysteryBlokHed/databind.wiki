Different ways to call a function.

## `function` command

Built into datapacks. Requires knowning a namespace.

`example/data/example/functions/load.databind`

```databind
:func example_func
say Hello, World!
:endfunc

function example:example_func
```

## `:call` (infer namespace)

Add namespace to functions while transpiling. Allows more freedom
with directory names.

`example/data/example/functions/load.databind`

```databind
:func example_func
say Hello, World!
:endfunc

:call example_func
```

Transpiled, `:call example_func` becomes `function example:example_func`.

## `:call` (explicit namespace)

`example/data/example/functions/load.databind`

```databind
:func example_func
say Hello, World!
:endfunc

:call example:example_func
```

Effectively the same thing as the `function` command. Can be used for
consitency if you want all function calls to use `:call`.