# java {#library-java}

`java` 库提供 Java 序列化对象的解析、构造与序列化能力，以及字节码反编译，用于深度分析与手工构造 Java 反序列化数据流，是反序列化漏洞研究的底层工具。

典型使用场景：

- 解析序列化流：`java.ParseJavaObjectStream` / `java.ParseHexJavaObjectStream` 解析序列化字节，`java.ToJson` / `java.FromJson` 在对象与 JSON 间转换。
- 手工构造对象：`java.NewJavaObject` / `java.NewJavaClass` / `java.NewJavaClassDesc`、`java.NewJavaString`、各类 `java.NewJavaFieldXxxValue` 逐字段构造 Java 对象，`java.MarshalJavaObjects` 序列化输出。
- 反编译：`java.Decompile` 把 class/jar 反编译为源码。

与相邻库的关系：`java` 是底层手工构造层，`yso` 在其之上提供现成的 gadget 生成；二者配合 `facades`/`iiop` 完成完整反序列化利用链。

> 共 32 个函数

## 函数索引

|函数|参数|返回值|说明|
|:--|:--|:--|:--|
| [java.Decompile](#decompile) | `from string, to string` | `error` | 反编译一个 jar包或者 class |
| [java.FromJson](#fromjson) | `raw []byte` | `[]JavaSerializable, error` |  |
| [java.NewJavaBlockDataBytes](#newjavablockdatabytes) | `raw []byte` | `*JavaBlockData` |  |
| [java.NewJavaClass](#newjavaclass) | `j *JavaClassDesc` | `*JavaClass` |  |
| [java.NewJavaClassData](#newjavaclassdata) | `fields []JavaSerializable, blockData []JavaSerializable` | `*JavaClassData` |  |
| [java.NewJavaClassDesc](#newjavaclassdesc) | `className string, serialVersionUID []byte, flag byte, fields *JavaClassFields, annotations []JavaSerializable, superClass *JavaClassDetails` | `*JavaClassDesc` |  |
| [java.NewJavaClassDetails](#newjavaclassdetails) | `className string, serialVersionUID []byte, flag byte, fields *JavaClassFields, annotations []JavaSerializable, superClass *JavaClassDetails` | `*JavaClassDetails` |  |
| [java.NewJavaClassField](#newjavaclassfield) | `name string, jType byte, className JavaSerializable` | `*JavaClassField` |  |
| [java.NewJavaEndBlockData](#newjavaendblockdata) | - | `*JavaEndBlockData` |  |
| [java.NewJavaEnum](#newjavaenum) | `i *JavaClassDesc, constantName *JavaString` | `*JavaEnumDesc` |  |
| [java.NewJavaFieldArrayValue](#newjavafieldarrayvalue) | `i JavaSerializable` | `*JavaFieldValue` |  |
| [java.NewJavaFieldBoolValue](#newjavafieldboolvalue) | `b bool` | `*JavaFieldValue` |  |
| [java.NewJavaFieldByteValue](#newjavafieldbytevalue) | `b byte` | `*JavaFieldValue` |  |
| [java.NewJavaFieldCharValue](#newjavafieldcharvalue) | `i int` | `*JavaFieldValue` |  |
| [java.NewJavaFieldDoubleValue](#newjavafielddoublevalue) | `i float64` | `*JavaFieldValue` |  |
| [java.NewJavaFieldFloatValue](#newjavafieldfloatvalue) | `i float32` | `*JavaFieldValue` |  |
| [java.NewJavaFieldIntValue](#newjavafieldintvalue) | `i uint64` | `*JavaFieldValue` |  |
| [java.NewJavaFieldLongValue](#newjavafieldlongvalue) | `i uint64` | `*JavaFieldValue` |  |
| [java.NewJavaFieldObjectValue](#newjavafieldobjectvalue) | `i JavaSerializable` | `*JavaFieldValue` |  |
| [java.NewJavaFieldShortValue](#newjavafieldshortvalue) | `i int` | `*JavaFieldValue` |  |
| [java.NewJavaFieldValue](#newjavafieldvalue) | `t byte, raw []byte` | `*JavaFieldValue` |  |
| [java.NewJavaLongString](#newjavalongstring) | `raw string` | `*JavaString` |  |
| [java.NewJavaNull](#newjavanull) | - | `*JavaNull` | Constructors. |
| [java.NewJavaReference](#newjavareference) | `handle uint64` | `*JavaReference` |  |
| [java.NewJavaString](#newjavastring) | `raw string` | `*JavaString` |  |
| [java.ParseHexJavaObjectStream](#parsehexjavaobjectstream) | `raw string` | `[]JavaSerializable, error` |  |
| [java.ParseJavaObjectStream](#parsejavaobjectstream) | `raw []byte` | `[]JavaSerializable, error` | Parser entry points. |
| [java.ToJson](#tojson) | `i any` | `[]byte, error` | JSON conversion. |

## 可变参数函数索引

|函数|参数|返回值|说明|
|:--|:--|:--|:--|
| [java.MarshalJavaObjects](#marshaljavaobjects) | `res ...JavaSerializable` | `[]byte` | Marshaling entry points. |
| [java.NewJavaArray](#newjavaarray) | `j *JavaClassDesc, values ...*JavaFieldValue` | `*JavaArray` |  |
| [java.NewJavaClassFields](#newjavaclassfields) | `fields ...*JavaClassField` | `*JavaClassFields` |  |
| [java.NewJavaObject](#newjavaobject) | `class *JavaClassDesc, classData ...*JavaClassData` | `*JavaObject` |  |

## 函数详情

### Decompile {#decompile}

```go
Decompile(from string, to string) error
```

反编译一个 jar包或者 class

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| from | `string` | 待反编译的 jar/war/class 文件路径 |
| to | `string` | 反编译结果输出的目录或文件路径 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `error` | 反编译失败时返回错误 |

**示例**

``````````````yak
// 无法本地验证: 需要磁盘上真实存在的 jar/war/class 文件(请替换为真实路径)
err = java.Decompile("test.jar", "test/"); die(err)   // 反编译 jar 到目录
err = java.Decompile("test.war", "test/"); die(err)   // 反编译 war 到目录
err = java.Decompile("a.class", "a.java"); die(err)   // 反编译单个 class 到文件
``````````````

---

### FromJson {#fromjson}

```go
FromJson(raw []byte) ([]JavaSerializable, error)
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| raw | `[]byte` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `[]JavaSerializable` |  |
| r2 | `error` |  |

---

### NewJavaBlockDataBytes {#newjavablockdatabytes}

```go
NewJavaBlockDataBytes(raw []byte) *JavaBlockData
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| raw | `[]byte` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaBlockData` |  |

---

### NewJavaClass {#newjavaclass}

```go
NewJavaClass(j *JavaClassDesc) *JavaClass
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| j | `*JavaClassDesc` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaClass` |  |

---

### NewJavaClassData {#newjavaclassdata}

```go
NewJavaClassData(fields []JavaSerializable, blockData []JavaSerializable) *JavaClassData
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| fields | `[]JavaSerializable` |  |
| blockData | `[]JavaSerializable` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaClassData` |  |

---

### NewJavaClassDesc {#newjavaclassdesc}

```go
NewJavaClassDesc(className string, serialVersionUID []byte, flag byte, fields *JavaClassFields, annotations []JavaSerializable, superClass *JavaClassDetails) *JavaClassDesc
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| className | `string` |  |
| serialVersionUID | `[]byte` |  |
| flag | `byte` |  |
| fields | `*JavaClassFields` |  |
| annotations | `[]JavaSerializable` |  |
| superClass | `*JavaClassDetails` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaClassDesc` |  |

---

### NewJavaClassDetails {#newjavaclassdetails}

```go
NewJavaClassDetails(className string, serialVersionUID []byte, flag byte, fields *JavaClassFields, annotations []JavaSerializable, superClass *JavaClassDetails) *JavaClassDetails
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| className | `string` |  |
| serialVersionUID | `[]byte` |  |
| flag | `byte` |  |
| fields | `*JavaClassFields` |  |
| annotations | `[]JavaSerializable` |  |
| superClass | `*JavaClassDetails` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaClassDetails` |  |

---

### NewJavaClassField {#newjavaclassfield}

```go
NewJavaClassField(name string, jType byte, className JavaSerializable) *JavaClassField
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| name | `string` |  |
| jType | `byte` |  |
| className | `JavaSerializable` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaClassField` |  |

---

### NewJavaEndBlockData {#newjavaendblockdata}

```go
NewJavaEndBlockData() *JavaEndBlockData
```

暂无描述

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaEndBlockData` |  |

---

### NewJavaEnum {#newjavaenum}

```go
NewJavaEnum(i *JavaClassDesc, constantName *JavaString) *JavaEnumDesc
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `*JavaClassDesc` |  |
| constantName | `*JavaString` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaEnumDesc` |  |

---

### NewJavaFieldArrayValue {#newjavafieldarrayvalue}

```go
NewJavaFieldArrayValue(i JavaSerializable) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `JavaSerializable` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldBoolValue {#newjavafieldboolvalue}

```go
NewJavaFieldBoolValue(b bool) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| b | `bool` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldByteValue {#newjavafieldbytevalue}

```go
NewJavaFieldByteValue(b byte) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| b | `byte` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldCharValue {#newjavafieldcharvalue}

```go
NewJavaFieldCharValue(i int) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `int` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldDoubleValue {#newjavafielddoublevalue}

```go
NewJavaFieldDoubleValue(i float64) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `float64` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldFloatValue {#newjavafieldfloatvalue}

```go
NewJavaFieldFloatValue(i float32) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `float32` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldIntValue {#newjavafieldintvalue}

```go
NewJavaFieldIntValue(i uint64) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `uint64` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldLongValue {#newjavafieldlongvalue}

```go
NewJavaFieldLongValue(i uint64) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `uint64` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldObjectValue {#newjavafieldobjectvalue}

```go
NewJavaFieldObjectValue(i JavaSerializable) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `JavaSerializable` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldShortValue {#newjavafieldshortvalue}

```go
NewJavaFieldShortValue(i int) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `int` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaFieldValue {#newjavafieldvalue}

```go
NewJavaFieldValue(t byte, raw []byte) *JavaFieldValue
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| t | `byte` |  |
| raw | `[]byte` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaFieldValue` |  |

---

### NewJavaLongString {#newjavalongstring}

```go
NewJavaLongString(raw string) *JavaString
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| raw | `string` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaString` |  |

---

### NewJavaNull {#newjavanull}

```go
NewJavaNull() *JavaNull
```

Constructors.

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaNull` |  |

---

### NewJavaReference {#newjavareference}

```go
NewJavaReference(handle uint64) *JavaReference
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| handle | `uint64` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaReference` |  |

---

### NewJavaString {#newjavastring}

```go
NewJavaString(raw string) *JavaString
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| raw | `string` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaString` |  |

---

### ParseHexJavaObjectStream {#parsehexjavaobjectstream}

```go
ParseHexJavaObjectStream(raw string) ([]JavaSerializable, error)
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| raw | `string` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `[]JavaSerializable` |  |
| r2 | `error` |  |

---

### ParseJavaObjectStream {#parsejavaobjectstream}

```go
ParseJavaObjectStream(raw []byte) ([]JavaSerializable, error)
```

Parser entry points.

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| raw | `[]byte` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `[]JavaSerializable` |  |
| r2 | `error` |  |

---

### ToJson {#tojson}

```go
ToJson(i any) ([]byte, error)
```

JSON conversion.

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| i | `any` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `[]byte` |  |
| r2 | `error` |  |

---

## 可变参数函数详情

### MarshalJavaObjects {#marshaljavaobjects}

```go
MarshalJavaObjects(res ...JavaSerializable) []byte
```

Marshaling entry points.

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| res | `...JavaSerializable` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `[]byte` |  |

---

### NewJavaArray {#newjavaarray}

```go
NewJavaArray(j *JavaClassDesc, values ...*JavaFieldValue) *JavaArray
```

暂无描述

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| j | `*JavaClassDesc` |  |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| values | `...*JavaFieldValue` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaArray` |  |

---

### NewJavaClassFields {#newjavaclassfields}

```go
NewJavaClassFields(fields ...*JavaClassField) *JavaClassFields
```

暂无描述

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| fields | `...*JavaClassField` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaClassFields` |  |

---

### NewJavaObject {#newjavaobject}

```go
NewJavaObject(class *JavaClassDesc, classData ...*JavaClassData) *JavaObject
```

暂无描述

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| class | `*JavaClassDesc` |  |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| classData | `...*JavaClassData` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*JavaObject` |  |

---

