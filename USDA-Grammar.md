# USDA Grammar (unofficial)

Here is my attempt at the USDA grammar. See [OpenUSD.org](https://openusd.org/) for examples of USDA files.

```
usda-file = file-level-metadata prim*

prim = def | over

def = "def" schema-type prim-name [ prim-metadata ] “{“ (property | prim)* “}”

schema-type = identifier
prim-name = quoted-string

prim-metadata = "(" metadata-clause ( "," metadata-clause )* ")"
metadata-clause = metadata-name "=" metadata-value   # These values can be { asset identifier = @...@ string name = "blah" }

property = property-type property-name ( "=" property-value | ".timeSamples" "=" time-samples )
property-type = "double" | "bool"

time-samples = "{" time-sample ( "," time-sample )* "}"
time-sample = number ":" property-value

value = quoted-string | number | "None"    # "None" is for attribute blocking

quoted-string = '"' character* '"' | '"""' character* '"""'   # With backslash sequences
quoted-file-path = "@" character* "@" | "@@@" character* "@@@"   # Triple "@" to support paths containing '@'
quoted-prim-path = "<" prim-path ">"

```