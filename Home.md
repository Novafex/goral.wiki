Welcome to the Goral Wiki!

Goral is a CLI tool which expedites the creation of back-end API services. Most
API services these days are basic CRUD operations using REST-ish HTTP endpoints.
Goral uses *declaration* files to document what resources exist, what they
contain, and what actions can be done on them. Using this centralized "manifest"
Goral can create all the different types of source code necessary to get an API
up and running. This includes writing Go code for you, and if needed exporting
code for other consumer systems as well (think JavaScript).

## Features

- Human-friendly declaration format for all your resource types.
- Auto-generation of Go structs with applicable field tags.
- Builds out web endpoints for a variety of Go HTTP routers.
- Export TypeScript declarations for use in front-end.
- Export TypeScript/JavaScript snippets for faster ingress of API endpoints.
- Generation of SQL table schemas for all your resources.
- Go code generation for integrating with databases.
- Form validation using popular Go validation libraries.
- Automatic documentation comments and applicaple tags.

Goral generates code for you, but in doing so it remains extendable as all
generated features are self-contained. This means you are free to extend the
features as much as your project needs with Goral staying out of your way.

### Future Features

These features are not in the immediate roadmap but are planned implementations
in Goral.

- Integrated web-based configuration application to make authoring easier.
- Dynamic template extensions to expand on Goral's features for your own needs.

## Why Goral?

Are you asking about the name? Or why build something like this? Well first, a
"goral" is a type of goat native to central asia. It was chosen purely because
it's name starts with "go-" and that's classic fashion for Go projects.

The why of making Goral? It's because we found Go to be a fantastic language for
building APIs and application back-ends, but it tends to be a bit verbose at
times and a lot of repetitive work. We found ourselves copy-pasting a lot to
just change types or small tweaks to parameters. There's no reason this cannot
be automated, so we decided to automate it. Then the realization hit. Since we
know the resource type, it's name, and it's properties (and their related data)
there is no reason we couldn't also automate all the other systems that need
to interface with this data. One resource declaration, all the targets.

## Read More

This wiki will be updated as much as we possibly can, but rest assured it is a
top priority (unlike some other projects). Here are some notable pages to read
to get a feel for Goral...

- [Installation](./Installation.md) talks about how to install and setup Goral.
- [Configuration](./Configuration.md) includes info on configuring CLI defaults.
- [Declarations](./Declarations.md) has the syntax for declaration files.

