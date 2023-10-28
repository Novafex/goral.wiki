Declarations are the most important part of Goral. They declare how and what
resource are for the rest of the code generators. They are written in a format
that is (hopefully) more human-friendly than actual source code.

Each declaration file represents one resource. This allows for better separation
of concerns and when using source-control like Git.

> [!WARNING]
> This is a living document that will change as Goral grows.

## Formats

Goral accepts multiple formats for both configuration and declarations, using an
order list of extensions.

```
YAML > TOML > JSON
```

When Goral looks for either configuration or declarations it first searches for
YAML files, then TOML, then JSON. When it get's a hit it reads it appropriately.

When generating, Goral will search the entire `goral` folder within the project
for anything matching those extensions.

## Declaration Syntax

Declaration files are the resource definitions and they contain the parent data
that relates to the resource as a whole.

> "Natural String" means a human-readable proper written text with spaces and
> title case.

- **name** [Natural String] given displayable name of the resource, will be used
    to generate the resulting data types.
- **description** [Natural String] short description about the resource. Used
    for documentation generation.
- **properties** [List] a list (array/slice) of property definitions declaring
    data within this resource. See [Property Syntax](#property-syntax) for more
    info.

## Property Syntax

Within a declaration, it can have "properties" (fields/members) that describe
data within it. These properties have their own declaration syntax to describe
them.

- **name** [Natural String] given displayable name of the property, will be used
    to generate the resulting keys for this property.
- **description** [Natural String] short description about the property. Used
    for documentation generation.
- **type** [Enumeration] required string enumeration declaring the type the
    property holds.
    - `boolean` for true/false boolean values
    - `byte` for unsigned 0..255 numbers
    - `integer` for signed whole numbers
    - `float` for fractions and numbers with decimals
    - `string` for text and characters
    - There are more on the way, but this covers a lot of the basics
- **optional** [Boolean] if true, the property is considered optional and will
    be a pointer in the resulting struct. The default behavior is for all
    properties to be required.
- **default** [Depends] sets a default value for the property. The type of this
    is dependent on the `type` declared (see above).
