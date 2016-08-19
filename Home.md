# C++11 mini Serializer framework

Simple serialization to byte array is supported, no generic type system: type information is not serialized, no checks are performed.
Facilities exist to automatically determine if a type is part of the POD category, in which case fast copying is performed. In particular `std::vector< T >` where T is POD are copied into the output buffer with a single copy, parallel copies and optional move semantics to be added soon.

Serialization happens through the `GetSerializer` class which makes available the correct specialization through its `Type` member.

The serializer class selected through `GetSerializer` must implement the following interface:

```cpp
using Byte = char; //sizeof(Byte) must be equal to 1
using ByteArray = std::vector< Byte >;
using ByteIterator = ByteArray::iterator;
using ConstByteIterator = ByteArray::const_iterator;
.
.
.
template< typename T >
struct MySerializer {
    static ByteArray Pack(const T& d, ByteArray buf = ByteArray())
    static ByteIterator Pack(const T& d, ByteIterator i);
    static ConstByteIterator UnPack(ConstByteIterator i, T& d);
};
```