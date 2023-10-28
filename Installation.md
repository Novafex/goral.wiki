Installation of Goral is as easy as can be. Using Go you can install the CLI and
it will be available anywhere thanks to Go's environment path. Simply run...

```bash
go install github.com/novafex/goral
```

Thanks to the [Cobra](https://github.com/spf13/cobra) CLI library you can also
generate shell completion scripts using...

```bash
goral completion
```

## Getting Started

Once Goral is installed and available you can start using the CLI, and to start
we recommend initializing your project to use Goral. The CLI provides a command
to handle this for you, while asking interactive questions to help setup the
basics.

```bash
goral init
goral init [path] [flags]
```

The basics of a Goral project is just a `goral.yaml` configuration file at the
projects root folder, and then a `goral` subfolder to hold all your declarations
and generated code.

> The subfolder is used so that Go's standards are adhered to. Generating the
> code there makes it a valid package for import in the rest of your
> application. There are thoughts on allowing this to change as a config, but
> it is out-of-scope for now.

With your project scaffolded you can start implementing your service. We
recommend creating your first resource declaration. You can do this using the
following Goral command to generate a new default declaration...

```bash
goral add "My Resource"
```

Notice that the argument is in proper written title-case form. Goral uses proper
title case for it's resources to make them easier to read and to settle the case
wars for you. Don't worry about the spacing, depending on the context Goral will
use the proper case. For instance, the file this will generate will be called
`my-resource.yaml`, the Go struct will be named `MyResource`, SQL will get
`my_resource`, and JS will have `myResource`. 

> The biggest requirement here is to only use alpha-numeric characters and
> spaces in your name. Any other characters will be removed.

You can edit your new declaration to define the resource. When you are ready to
generate you can run...

```bash
goral generate
```

This will detect all the resource declarations in the `goral/*.yaml` folder and
start building the Go code for you. You can safely commit these to source
control if you'd like.

From here, you are all done! Happy coding!
