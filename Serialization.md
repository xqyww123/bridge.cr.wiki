Users could customize serialization in any purposed way.

Bridge calls the macro `serialize_from_IO` and `serialize_to_IO` in Host to serialize and deserialize. The two macros are predefined using [MessagePack](https://msgpack.org/) by default.

``` crystal
macro serialize_from_IO(type, io)
  {{type}}.from_msgpack {{io}}
end

macro serialize_to_IO(object, io)
  {{object}}.to_msgpack {{io}}
end
```

You can redefine those two macros to customize serialization process.