## Base Types

* int - negative and positive integer numbers
* float - a floating-point number, in GTA3 they have the reduced precision (2 bytes).
* string - either a fixed-length string (up to 7 characters), or a variable-length string (up to 255 characters).
* string128 - (SA only) raw 128 bytes of data
* arguments - variable number of parameters serving as initial values to the new script


## Semantic Types
* bool - (0,1)
* label - an offset within the main section (positive integer numbers and zero) or within a mission or script (negative integer numbers)
* model_any - any valid model id
* model_ide - a subset of model ids defined in .ide files (default.ide)
* gxt_key - a lookup key referencing a piece of text in GXT table
