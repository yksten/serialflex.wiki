### 目录结构
```
├── CMakeLists.txt
├── README.md
├── example
│   ├── exampleData.h              // demo结构体
│   └── main.cpp                   // demo
├── include
│   └── struct2x
│       ├── json
│       │   ├── GenericReader.h    // 辅助decode 
│       │   ├── GenericWriter.h    // 辅助encode
│       │   ├── decoder.h          // decode
│       │   └── encoder.h          // encode
│       ├── struct2x.h             // SERIALIZE
│       └── traits.h               // 萃取
└── thirdParty                     // 参考CJSON和RapidJSON的特定实现
    └── json
        ├── GenericReader.cpp
        └── GenericWriter.cpp
```

### 实现
**struct2x.h**
* `SERIALIZE`：不定参宏，可以自动匹配参数个数。目前最大个数支持63个，相信一个合理的`struct`内部字段不会超过63个。
* `#define EXPAND(args) args`：为了兼容MSVC宏预处理。

**traits.h**
* `TypeTraits`：类型萃取，用于萃取`std::vector`嵌套。
* `is_enum`：判断类型是否是`enum`，配合`TypeTraits`实现`enum`的转换，且不增加额外的函数开销。（原理：`enum`可以隐式转换为`int32_t`，但它又不是`bool`、`uint32_t`、`int32_t`、`uint64_t`、`int64_t`、`float`、`double`类型）
* `internal::STOT::type<T>::tostr`、`internal::STOT::type<T>::tostr`：实现和字符串的互转，用于`std::map`的key，该转换不支持浮点型数据`float`、`double`。
* `serializeWrapper`：用于优先生效结构体非侵入式序列化。原理：`C++ template SFINAE(Substitution Failure Is Not An Error)`。
* `FORCEINLINE`：强制较短函数内联，减小产物大小也提升运行效率。

**GenericWriter.h**
* `GenericWriter`：利用栈的先进后出原理，辅助生成json。直接将`struct`生成到目标`std::string`，没有中间商赚差价，大大提高了转换效率。

**GenericReader.h**
* `GenericReader`：在产物大小和效率做了折中处理，没有反射效率高。依赖原始`JSON`数据不销毁，解析的中间层通过`MemoryPoolAllocator`减少内存分配次数，使用内存换取转换效率。（*后续有更好的办法再继续优化*）

**encoder.h**
* `JSONEncoder`：`operator<<(const T& value)`函数接收`struct`、`std::vector`或`std::map`，通过函数重载，调用不同的函数。当`T`为`struct`时，通过`serializeWrapper`匹配调用非侵入式或者侵入式序列化函数，再到`JSONEncoder::convert`，通过萃取转换类型和`C++ SFINAE`（`enum`此时会强转为`int32_t`，内存长度一致，也不会有asan问题），匹配到对应的`encodeValue`做转换。

**decoder.h**
* `JSONDecoder`：和encode类似，通过萃取转换类型和`C++ SFINAE`，匹配到对应的`decodeValue`做转换。`GenericReader`是转换的中间层。