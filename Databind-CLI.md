## What can be transpiled

Either single mcfunction files or entire datapack folders can be transpiled.
When transpiling an entire folder, Databind will look for `.databind` files and
leave other files alone. Passing databind folder is required for using `:func`.

Note that the namespace inference used for `:func` assumes a typical datapack
file structure (`<datapack>/data/<namespace>/functions` for functions), but it
**does not check if this is the case.** A `minecraft/tags/functions/` folder may
be generated in an unexpected place if an invalid folder is passed.

## Using the CLI

### With `cargo run`

To transpile a single file, run `cargo run -- file.databind`. A file called
`databind-out.mcfunction` will be generated. To transpile a datapack folder,
run `cargo run -- path/to/datapack`.  

### From `cargo install databind`

Running Databind works nearly the same with an installed binary; just remove
the two dashes (`--`) before the input. For example, to transpile a single file,
you'd run `databind file.databind`.

More information is available from the CLI help menu (`databind --help`)
