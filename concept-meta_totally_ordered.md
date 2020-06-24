## Description
allows compile time sorting

## Notation

| type | model of | notes |
|------|----------|-------|
| TL | meta_totally_ordered | |
| TR | meta_totally_ordered | |

| concept | notes |
|---------|------|
| meta_totally_ordered<TL,TR> | |

## Requires 

| type_expression | result | notes |
|-----------------|--------|-------|
| binary_op< TL ,less, TR > | boolean_constant | | 
| binary_op< TL ,equal_to, TR > | boolean_constant |  |
