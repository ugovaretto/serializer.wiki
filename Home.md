# C++11 mini Serializer framework

Simple serialization to byte array is supported, no generic type system: type information is not serialized, no checks are performed.

Facilities exist to automatically determine if a type is part of the POD category, in which case fast copying is performed.

`std::vector< T >` instances where T is POD are copied into the output buffer with a single copy, parallel copies and optional move semantics to be added soon. De-serialization of large buffers with through local in-cache copies will be also available together with support for memory alignment options.

Serialization of `std::tuple< ArgsT... >` where all `ArgsT...` are POD types is also optimized.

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
struct MySerializer {
    //updated and return the passed byte array with the newly serialized
    //data appended at the end  
    static ByteArray Pack(const MyType& d, ByteArray buf = ByteArray())
    //start serializing data at position pointed at by the iterator 'i'
    //then returned the new iterator position
    static ByteIterator Pack(const MyType& d, ByteIterator i);
    //- start de-serializing data at position pointed at by 'i'
    //- create a new instance of type 'MyType' into 'd'
    //- returned the updated iterator 
    static ConstByteIterator UnPack(ConstByteIterator i, MyType& d);
};
```
To create a serializer for a new type simply implement the above interface and the corresponding `GetSerializer` class:

```cpp
template< typename MyTypeT >
struct GetSerializer< MyTypeT > {
    using Type = MySerializer;
};
template< typename MyTypeT >
struct GetSerializer< const MyTypeT > {
    using Type = MySerializer;
};
template< typename MyTypeT >
struct GetSerializer< volatile MyTypeT > {
    using Type = MySerializer;
};
```
When invoking `GetSerializer< T >::Type::...` `T` might resolve to a `const U` or `volatile U` type and it's therefore required to implement all the different specializations.

Example usage:

```cpp
using namespace srz;
using namespace std;
const vector< string > vsout = {"1", "2", "three"};
using VSSerializer = GetSerializer< vector< string > >::Type;
static_assert(std::is_same< VSSerializer,
                            SerializeVector< string > >::value,
              "Not SerializeVector type");
const ByteArray vsoutBuf = VSSerializer::Pack(vsout);
vector< string > vsin;
VSSerializer::UnPack(begin(vsoutBuf), vsin);
``` 

or just use the `Pack`, 'UnPack` functions:

```cpp
const vector< string > vs = {"1", "2", "three"};
ByteArray stringArray = srz::Pack(vs);
vector< string > deserialized = srz::UnPack< vector< string > >(stringArray);
```


