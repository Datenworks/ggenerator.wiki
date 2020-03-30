# GGenerator


## Whats is Generator?
**Generators** data type randomly. We use [faker generator](https://github.com/joke2k/faker) to generate a data types.

## How to use it?
After install ggenerator, use the command `ggenerator list-generators` to list all type generators.

**Output example**

The first 10 rows about command `list-generators`:
```
╒═════╤═══════════════════════════╤══════════════╤═════════════════════════════════════════════════════════════════════════╕
│     │ type                      │ namespace    │ parameters                                                              │
╞═════╪═══════════════════════════╪══════════════╪═════════════════════════════════════════════════════════════════════════╡
│   0 │ timestamp:sequence        │ basic_type   │ start_at | type: str                                                    │
│     │                           │              │ datepart | default: second | type: str                                  │
│     │                           │              │ tz | default: UTC | type: str                                           │
│     │                           │              │ step | default: 1 | type: int                                           │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   1 │ integer:sequence          │ basic_type   │ start_at | default: 0                                                   │
│     │                           │              │ step | default: 1                                                       │
│     │                           │              │ args                                                                    │
│     │                           │              │ kwargs                                                                  │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   2 │ address                   │ address      │                                                                         │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   3 │ building_number           │ address      │                                                                         │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   4 │ city                      │ address      │                                                                         │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   5 │ city_prefix               │ address      │                                                                         │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   6 │ city_suffix               │ address      │                                                                         │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   7 │ country                   │ address      │                                                                         │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   8 │ country_code              │ address      │ representation | default: alpha-2                                       │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤
│   9 │ military_apo              │ address      │                                                                         │
├─────┼───────────────────────────┼──────────────┼─────────────────────────────────────────────────────────────────────────┤


```
* **COLUMNS**
    - **Type**: Possibles types to generate.
    - **NameSpace**: Include generates types connected to him.
    - **Parameters**: Parameters accepted to generate data with the written parameters.

## **Sample generator**
Command to show the sample of any type generator.

**Example**

`ggenerator generate-sample --type password`

**Output**

`Sample: l_1EqKw1@l`