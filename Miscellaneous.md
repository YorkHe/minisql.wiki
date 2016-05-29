# Miscellaneous

## Structures

**Error Code**
```
struct CError{
    int err_code;
    String description;
}
```

ErrCodes:

|Code|Description|
|:-:|:-:|
|0|No Error|
|1||

**Attr**

```
struct Attr{
     String name;
     int type_id;
     bool is_prime;
     bool is_reference;
}
```

type_id:

|type_id|meaning|
|:-:|:-:|
|0|int|
|1|varchar|
|2|dates|