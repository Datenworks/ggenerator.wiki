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

**Example**
```
"fields": [
        {
          "name": "value",
          "type": "integer:sequence",
          "generator": {"start_at": 10}
        },
        {
          "name": "locale",
          "type": "address",
          "generator": {}
        },
        {
          "name": "validate",
          "type": "timestamp:sequence",
          "generator": {"start_at": "1994-02-20T15:48:33-03:00", "datepart": "minute", "step": 1000}

        }
      ]
```

**Output**
```
"value","locale","validate"
10,"Área Ferreira Tupi B 15548824 Moura / SC","1994-02-20 18:48:33"
11,"Chácara Nascimento, 61 Primeiro De Maio 28009-179 Viana do Amparo / CE","1994-02-21 11:28:33"
12,"Residencial da Cruz, 80 Casa Branca 54461-876 Aragão / RN","1994-02-22 04:08:33"
13,"Favela de Araújo Jardim Leblon 85909-518 Azevedo / GO","1994-02-22 20:48:33"
14,"Núcleo Barros, 3 Juliana 64473-024 Cardoso Grande / AM","1994-02-23 13:28:33"
15,"Pátio Lopes, 4 São Bento 53162369 Lima Grande / RO","1994-02-24 06:08:33"
16,"Quadra Jesus, 9 João Paulo Ii 65996411 Cavalcanti de Viana / AL","1994-02-24 22:48:33"
17,"Loteamento de Pinto, 7 Paquetá 12542-115 Silveira de Barros / AL","1994-02-25 15:28:33"
18,"Viela Fernandes, 49 Conjunto Capitão Eduardo 86246-536 da Rocha das Pedras / AM","1994-02-26 08:08:33"
19,"Viela Moraes, 99 Ouro Minas 22972714 Sales / ES","1994-02-27 00:48:33"
```