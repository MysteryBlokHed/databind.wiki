## Example

```databind
# Create an objective points and set everyone's score to 100
:obj points dummy
:sobj points @a = 100
```

## Transpiled

```mcfunction
scoreboard objectives add points dummy
scoreboard players set @a points 100
```