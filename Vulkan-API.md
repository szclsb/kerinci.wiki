

# Generator

A custom generator is used to provide a higher type safety than jextract.
This generator works as follows:

1. Extract an abstract syntax tree (AST) from the needed vulkan function from then header file `vulkan_core.h` and persist the extracted tree an a temp file
2. Parse the temp file using a maven plugin to generate Java wrapper classes at `generate-sources`

A `Node` in the abstract syntax tree as following structure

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

CursorKinds: 
* `CursorKind.FUNCTION_DECL`: Function declaration
* `CursorKind.PARM_DECL`: Parameter declaration
* `CursorKind.STRUCT_DECL`: Struct declaration
* `CursorKind.FIELD_DECL`: Field declaration
* `CursorKind.ENUM_DECL`: Enum declaration
* `CursorKind.ENUM_CONSTANT_DECL`: Enum value declaration
* `CursorKind.DECL_REF_EXPR`: 
* `CursorKind.INTEGER_LITERAL`: Integer literal declaration
* `CursorKind.TYPEDEF_DECL`: Typedef declaration
* `CursorKind.TYPE_REF`: Type refernce declaration

TypeKinds:
* `TypeKind.POINTER`: Pointer
* `TypeKind.ELABORATED`: Mostly structs
* `TypeKind.CONSTANTARRAY`: Array
* `TypeKind.INT`: Integer
* `TypeKind.FLOAT`: Float
* `TypeKind.CHAR_S`: String, Char-Array
* `TypeKind.VOID`: Void