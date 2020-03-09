# GGenerator


## Whats is Generator?
**Generators** data type randomly. Has seven type generators.

### **Sequence**: Sequence of consecutive integers
   - `start_at`: Sequence initial value
       - Minimum value: -2147483648
       - Maximum value: 2147483647

**Example**
```
"size": 10,
      "fields": [
        {
          "name": "code",
          "type": "integer:sequence",
          "generator": {"start_at": 10}
        }
```
**Output**
```
code
10
11
12
13
14
15
16
17
18
19
```

------------------------------------------------------------------------------------

### **Integer**: Integer numbers
   - `start_at`: initial value of the series
      - Minimum value: -2147483648
      - Maximum value: 2147483647
   - `end_at`: final value of the series
      - Valor default: 0 (Zero)
      - Minimum value: -2147483648
      - Maximum value: 2147483647
   - Validations:
      - `start_at` less than `end_at`

**Example**
```
"size": 10,
"fields": [
        {
          "name": "value",
          "type": "integer",
          "generator": {"start_at": 10, "end_at": 200}
        }]
```
**Output**
```
value
104
28
133
178
112
165
107
103
177
52
```
------------------------------------------------------------------------------------


### **Float**: Real numbers
   - `start_at`: initial value of the series
      - Minimum value: 2.2250738585072014e-308
      - Maximum value: 1.7976931348623157e+308
   - `end_at`: final value of the series
      - Minimum value: 2.2250738585072014e-308
      - Maximum value: 1.7976931348623157e+308
   - Validations:
      - `start_at` less than `end_at`

**Example**
```
"size": 10,
"fields": [
        {
          "name": "temperature",
          "type": "float",
          "generator": {"start_at": 987.5, "end_at": 199992.95}
        }]
```
**Output**
```
temperature
7008.805
90316.359
116665.292
92652.058
48593.363
152506.985
57445.731
199136.148
143380.808
6717.12
```
------------------------------------------------------------------------------------

### **TimeStamp**: Temporal value(date, time)
   - `start_at`: initial value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)
   - `en_at`: final value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)
**Example**
```
"size": 10,
"fields": [
        {
          "name": "date",
          "type": "timestamp",
          "generator": {"start_at": "1994-02-20T15:48:33-03:00", "end_at": "2012-07-31T19:55:00-03:00"}
        }]

```
**Output**
```
date
2000-07-28 09:03:58
2006-11-10 05:29:55
2001-12-02 23:54:50
2010-06-26 22:16:58
1994-11-11 17:52:57
1995-04-28 22:44:35
2005-01-19 18:30:03
1998-06-04 13:27:17
1995-08-24 00:41:45
1994-12-21 06:45:09
```
------------------------------------------------------------------------------------

### **Boolean**: Logic value(0 or 1)

**Example**
```
"size": 10,
"fields": [
        {
          "name": "ask",
          "type": "boolean",
          "generator": {}
        }
```
**Output**
```
ask
True
True
True
True
True
False
False
True
False
False
```
------------------------------------------------------------------------------------

### **String**: String of random characters

   - `lenght`: Text size
       - Default valor: 40
   - Validations:  
     - `lenght` must be greater and different than zero


**Example**
```
"sizze": 10,
"fields": [
        {
          "name": "description",
          "type": "string",
          "generator": {"length": 15}
        }]
```
**Output**
```
description
KJZWEqsMnUZCnIo
QyksAoTESCkDdiT
leuvVpOMCffDmpl
iOdCxyBunDGlyBP
RemSUYMSuPNUibT
csXdrjehwcNwhrV
nnLQoOWGkJipUpD
ogmoZkWnhkqIQfb
DbLLOuiKTRFvXsC
gqltfyuhyeRUANb
```
------------------------------------------------------------------------------------

### **Sequence TimeStamp**

   - `start_at`: initial value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)
   - `end_at`: final value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)

**Example**
```
"size": 10, 
"fields": [
        {
          "name": "age",
          "type": "timestamp:sequence",
          "generator": {"start_at": "1994-02-20T15:48:33-03:00", "end_at": "2012-07-31T19:55:00-03:00"}
        }]
```
**Output**
```
age
1994-02-20 18:48:33
1994-02-20 18:48:34
1994-02-20 18:48:35
1994-02-20 18:48:36
1994-02-20 18:48:37
1994-02-20 18:48:38
1994-02-20 18:48:39
1994-02-20 18:48:40
1994-02-20 18:48:41
1994-02-20 18:48:42
```
------------------------------------------------------------------------------------