# USDA Grammar (unofficial)

Here is my attempt at the USDA grammar. See [OpenUSD.org](https://openusd.org/) for examples of USDA files.

```
usda-file = "#usda 1.0\n" file-level-metadata prim*

file-level-metadata = "(" metadata-clause* ")"

prim = specifier [ schema-type ] prim-name [ prim-metadata ] "{" ( property | prim )* "}"
specifier = ( "def" | "over" | "class" )

schema-type = identifier
prim-name = quoted-string

identifier = ( letter | "_" ) ( letter | digit | ":" | "_" )

prim-metadata = "(" metadata-clause* ")"
metadata-clause = [ "delete" | "append" | "prepend" | "add" ] metadata-name "=" metadata-value

# is "references = </BigBall>" just another bit of metadata, or is "references" a reserved word?

metadata-value = value | dictionary
dictionary = ...    # These values can be { asset identifier = @...@ string name = "blah" }

attribute = [ "uniform" ] attribute-type attribute-name attribute-assignment
attribute-assignment = ( "=" attribute-value | ".timeSamples" "=" time-samples | ".connect" "=" quoted-prim-path )
attribute-value = value | "None"   # "None" is for attribute blocking

attribute-type = type
type = "double" | "bool" | "rel" | "token" | "float" | "float2" | "float3" | "colo3f" | array-type
array-type = type "[]"

time-samples = "{" time-sample ( "," time-sample )* "}"
time-sample = time-code ":" attribute-value
time-code = number

value = simple-value | complex-value | reference-value
simple-value = quoted-string | number | boolean-value | quoted-file-path | quoted-prim-path
complex-value = array-value | tuple-value | reference-value | boolean-value
array-value = "[" ( value ","? )* "]"
tuple-value = "(" ( value ","? )* ")"
boolean-value = "true" | "false"

reference-value
    = quoted-file-path layer-offset?  # Picks the default prim from the file
    | quoted-prim-path layer-offset?  # Another prim in the current file
    | quoted-file-path quoted-prim-path layer-offset?   # Specified prim in the specified file

layer-offset = "(" "offset" "=" number ";" "scale" "=" number ")"

quoted-string = '"' character* '"' | '"""' character* '"""'      # With backslash sequences
quoted-file-path = "@" character* "@" | "@@@" character* "@@@"   # Triple "@" to support paths containing '@'
quoted-prim-path = "<" prim-path ">"
```