

# Generator

A custom generator is used to provide a higher type safety than jextract.
This generator works as follows:

1. Extract an abstract syntax tree (AST) from the needed vulkan function from then header file `vulkan_core.h` and persist the extracted tree an a temp file
2. Parse the temp file using a maven plugin to generate Java wrapper classes at `generate-sources`

A node in the abstract syntax tree as following structure

```
{
  "kind": CursorKind,
  "spelling": string,
  "type": Type,
  "result_type": Type,
  "underlying_typedef_type": Type,
  "children": Node[]
}
```

Where as a `Type` has following structure:
```
{
  "kind": TypeKind,
  "const": bool,
  "result": Type,
  "ref": Type
}
```