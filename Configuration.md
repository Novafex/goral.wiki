Goral uses the amazing [Cobra](https://github.com/spf13/cobra) and
[Viper](https://github.com/spf13/viper) packages to handle it's CLI work.
Thanks to this, configurations are loaded whenever the CLI is started. Goral's
configurations are local to the project root folder and held in a file called
`goral.yaml`. BUT! It doesn't have to be YAML. Goral accepts multiple formats
for both configuration and declarations, using an order list of extensions.

```
YAML > TOML > JSON
```

When Goral looks for either configuration or declarations it first searches for
YAML files, then TOML, then JSON. When it get's a hit it reads it appropriately.

Some configuration options can be overriden using CLI flags, check the `--help`
commands in the CLI for more information about those.

## Options

No options yet.
