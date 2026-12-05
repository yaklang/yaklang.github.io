# vpn {#library-vpn}

> 共 4 个函数

## 函数索引

|函数|参数|返回值|说明|
|:--|:--|:--|:--|
| [vpn.NewServer](#newserver) | - | `*Server, error` |  |
| [vpn.NewServerFromIdentity](#newserverfromidentity) | `encoded string` | `*Server, error` |  |
| [vpn.PeerOf](#peerof) | `c net.Conn` | `PeerInfo, bool` | returns the authenticated VPN peer metadata for an accepted VPN connection. |
| [vpn.SaveClientProfile](#saveclientprofile) | `path string, profile string` | `error` | writes private client credentials with owner-only |

## 函数详情

### NewServer {#newserver}

```go
NewServer() (*Server, error)
```

暂无描述

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*Server` |  |
| r2 | `error` |  |

---

### NewServerFromIdentity {#newserverfromidentity}

```go
NewServerFromIdentity(encoded string) (*Server, error)
```

暂无描述

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| encoded | `string` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*Server` |  |
| r2 | `error` |  |

---

### PeerOf {#peerof}

```go
PeerOf(c net.Conn) (PeerInfo, bool)
```

returns the authenticated VPN peer metadata for an accepted VPN connection.

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| c | `net.Conn` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `PeerInfo` |  |
| r2 | `bool` |  |

---

### SaveClientProfile {#saveclientprofile}

```go
SaveClientProfile(path string, profile string) error
```

writes private client credentials with owner-only
permissions. A partial write never replaces an existing profile.

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| path | `string` |  |
| profile | `string` |  |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `error` |  |

---

