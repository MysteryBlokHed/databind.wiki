Functions that loop until a counter reaches 0.

## Example

`loop_example/data/loop/functions/load.databind`

```databind
:var counter .= 5

:func main
execute if :tvar counter matches ..0 run tellraw @a "Counter has reached 0"
execute if :tvar counter matches 1.. run function loop:counter_above
:endfunc

:func counter_above
tellraw @a "Counter is 1 or higher"
:var counter -= 1
function loop:main
:endfunc
```

## Transpiled

`loop_example.databind/data/loop/functions/load.mcfunction`

```mcfunction
scoreboard objectives add counter dummy
scoreboard players set --databind counter 5
```

`loop_example.databind/data/loop/functions/main.mcfunction`

```mcfunction
execute if score --databind counter matches ..0 run tellraw @a "Counter has reached 0"
execute if score --databind counter matches 1.. run function loop:counter_above
```

`loop_example.databind/data/loop/functions/counter_above.mcfunction`

```mcfunction
tellraw @a "Counter is 1 or higher"
scoreboard players remove --databind counter 1
function loop:main
```
