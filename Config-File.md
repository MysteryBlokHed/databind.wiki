To configure Databind, you can create a `databind.toml` file in the root of your project.
The Databind CLI will look for a `databind.toml` file in the same directory as it's being
run in.

## Options

The config file must include all configuration options. Here is an example configuration file
(It is also the configuration file in the
[project root](https://github.com/MysteryBlokHed/databind/blob/master/databind.toml)).

```toml
# Add random characters to var names. Experimental
random_var_names = false
# Change the display name of randomized vars
var_display_names = false
# Whether to auto-generate function JSON in minecraft/tags/functions
generate_func_json = true
# Functions not to generate JSON for
func_json_exclusions = []
# Files to transpile
to_transpile = ["**/*.databind"]
```
