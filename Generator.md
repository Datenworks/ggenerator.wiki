# GGenerator


## Whats is Generator?
**Generators** data type randomly. Has seven type generators.

### **Sequence**: Sequence of consecutive integers
   - `start_at`: Sequence initial value
       - Minimum value: -2147483648
       - Maximum value: 2147483647

**Example**
```
"fields": [
        {
          "name": "code",
          "type": "integer:sequence",
          "generator": {"start_at": 10}
        }]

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
"fields": [
        {
          "name": "value",
          "type": "integer",
          "generator": {"start_at": 10, "end_at": 200}
        }]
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
"fields": [
        {
          "name": "temperature",
          "type": "float",
          "generator": {"start_at": 10.50, "end_at": 200.98}
        }]
```
------------------------------------------------------------------------------------

### **TimeStamp**: Temporal value(date, time)
   - `start_at`: initial value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)
   - `en_at`: final value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)
**Example**
```
"fields": [
        {
          "name": "date",
          "type": "timestamp",
          "generator": {"start_at": "1994-02-20T15:48:33-03:00", "end_at": "2012-07-31T19:55:00-03:00"}
        }]

```
------------------------------------------------------------------------------------

### **Boolean**: Logic value(0 or 1)
------------------------------------------------------------------------------------

### **String**: String of random characters

   - `lenght`: Text size
       - Default valor: 40
   - Validations:  
     - `lenght` must be greater and different than zero


**Example**
```
"fields": [
        {
          "name": "description",
          "type": "string",
          "generator": {"length": 15}
        }]
```
------------------------------------------------------------------------------------

### **Sequence TimeStamp**

   - `start_at`: initial value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)
   - `end_at`: final value of the series, format ISO-8601 (`YYYY-MM-DDThh:mm:ssTZD`)

**Example**
```
"fields": [
        {
          "name": "age",
          "type": "timestamp:sequence",
          "generator": {"start_at": "1994-02-20T15:48:33-03:00", "end_at": "2012-07-31T19:55:00-03:00"}
        }]
```

------------------------------------------------------------------------------------