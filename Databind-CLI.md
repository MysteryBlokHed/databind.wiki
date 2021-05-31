# What can be transpiled

Either single mcfunction files or entire datapack folders can be transpiled.
When transpiling an entire folder, Databind will look for `.databind` files and
leave other files alone. Passing databind folder is required for using `:func`.

Note that the namespace inference used for `:func` assumes a typical datapack
file structure (`<datapack>/data/<namespace>/functions` for functions), but it
**does not check if this is the case.** A `minecraft/tags/functions/` folder may
be generated in an unexpected place if an invalid folder is passed.
