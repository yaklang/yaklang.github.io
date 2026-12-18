# secvec {#library-secvec}

> 共 25 个函数

## 函数索引

|函数|参数|返回值|说明|
|:--|:--|:--|:--|
| [secvec.AddAllowlist](#addallowlist) | `label string, payload any` | `error` | 给默认 Tagger 添加一条&#34;已人工确认为误报&#34;的良性载荷白名单， |
| [secvec.AnalyzePayload](#analyzepayload) | `payload any` | `*secvec.Prediction, error` | 对单个载荷做完整 128d 分析，返回类别、中文名、CWE、水位、置信度、可信度、 |
| [secvec.AnalyzePayloadFast](#analyzepayloadfast) | `payload any` | `*secvec.Prediction, error` | 对单个载荷做零分配极速分诊（不产出中文解释与 TopDrivers） |
| [secvec.ClearAllowlist](#clearallowlist) | - | `error` | 清空默认 Tagger 上全部在线良性载荷白名单 |
| [secvec.Embed](#embed) | `payload any` | `[]float32` | 返回载荷的 64d 核心安全向量，可用于本地聚类、检索或相似度计算 |
| [secvec.Embed2x](#embed2x) | `payload any` | `[]float32` | 返回载荷的 128d 扩展安全向量（含 HTTP 上下文维度预留），可用于本地聚类与检索 |
| [secvec.Similarity](#similarity) | `a any, b any` | `float32` | 计算两个载荷（或两个向量）之间的 128d 余弦相似度，取值范围 [-1, 1] |
| [secvec.clientIP](#clientip) | `ip string` | `secvecYakOpt` | 为本次打标指定客户端 IP，配合 secvec.enableEdgeGuard 做按 IP 的隔离短路 |
| [secvec.enableEdgeGuard](#enableedgeguard) | `b bool` | `secvecYakOpt` | 设置是否启用按客户端 IP 的 EdgeGuard 短路（高密炸弹/洪泛/跨 CWE 扫网） |
| [secvec.enableLongDoc](#enablelongdoc) | `b bool` | `secvecYakOpt` | 设置是否对 4KB~64KB 的长请求正文做零截断定位扫描（默认开启） |
| [secvec.enableRespLongDoc](#enableresplongdoc) | `b bool` | `secvecYakOpt` | 设置是否对长响应正文也做零截断定位扫描（默认关闭，成本较高） |
| [secvec.includeColorTags](#includecolortags) | `b bool` | `secvecYakOpt` | 设置 T4_Critical 命中时是否追加 Yakit 颜色标签（YAKIT_COLOR_RED） |
| [secvec.includeRoleTags](#includeroletags) | `b bool` | `secvecYakOpt` | 设置是否额外产出非攻击的业务角色标签（secvec:req:login/admin/upload/export/rpc 等） |
| [secvec.latencyMs](#latencyms) | `ms float64` | `secvecYakOpt` | 为本次打标指定请求往返延迟（毫秒），参与双向态势判定 |
| [secvec.minTier](#mintier) | `tier string` | `secvecYakOpt` | 设置允许产出攻击标签的最低风险水位（默认 &#34;T2_Review&#34;） |
| [secvec.mode](#mode) | `mode string` | `secvecYakOpt` | 设置流量打标的成本/精度档位，取值为 &#34;fast&#34;、&#34;balanced&#34;（默认）或 &#34;full&#34; |
| [secvec.profile](#profile) | `p string` | `secvecYakOpt` | 设置文档分析灵敏度，取值为 &#34;balanced&#34;（默认）、&#34;strict&#34; 或 &#34;code&#34; |
| [secvec.similarityThreshold](#similaritythreshold) | `v float64` | `secvecYakOpt` | 设置载荷聚类的余弦相似度阈值（默认 0.78），越大簇越紧 |
| [secvec.topN](#topn) | `n int` | `secvecYakOpt` | 设置文档分析最多返回多少个本地化片段（默认 3） |

## 可变参数函数索引

|函数|参数|返回值|说明|
|:--|:--|:--|:--|
| [secvec.AnalyzeDocument](#analyzedocument) | `body any, opts ...secvecYakOpt` | `*secvec.DocumentReport, error` | 对长正文/大文档做零截断定位分析，返回体裁判定、聚合向量与精确 |
| [secvec.AnalyzeHTTP](#analyzehttp) | `rawReq any, rawResp any, opts ...secvecYakOpt` | `*secvec.FlowAnalysisReport, error` | 对一对原始 HTTP 请求/响应报文做完整全栈分析：参数级命中、请求/响应/双向态势 |
| [secvec.ApplyToHTTPFlow](#applytohttpflow) | `flow *schema.HTTPFlow, opts ...secvecYakOpt` | `*secvectag.TagResult, error` | 分析 *schema.HTTPFlow 并把 `secvec:` 标签通过 flow.AddTag 直接写入该 flow， |
| [secvec.ClusterPayloads](#clusterpayloads) | `payloads []string, opts ...secvecYakOpt` | `*secvec.ClusterReport, error` | 对一批载荷做无监督自动聚类打标（128d Canopy + 球面 KMeans）， |
| [secvec.TagHTTP](#taghttp) | `rawReq any, rawResp any, opts ...secvecYakOpt` | `*secvectag.TagResult, error` | 对一对原始 HTTP 报文快速打标，返回去重且确定性排序的 `secvec:` 标签、 |
| [secvec.TagHTTPFlow](#taghttpflow) | `flow *schema.HTTPFlow, opts ...secvecYakOpt` | `*secvectag.TagResult, error` | 只读分析 *schema.HTTPFlow 并返回打标结果，不会修改 flow |

## 函数详情

### AddAllowlist {#addallowlist}

```go
AddAllowlist(label string, payload any) error
```

给默认 Tagger 添加一条&#34;已人工确认为误报&#34;的良性载荷白名单，

之后同样载荷不再产出攻击标签（追加新的利用原语仍会被检出，防走私）

在 yak 中通过 secvec.AddAllowlist 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| label | `string` | 良性业务类别标签，留空表示结构化良性锚点 |
| payload | `any` | 线上原样的参数值（百分号编码形态需保持一致），支持 string 与 []byte |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
err = secvec.AddAllowlist("", "select%20*%20from%20orders%20where%20status%3D1")
assert err == nil, "add allowlist should succeed"
``````````````

---

### AnalyzePayload {#analyzepayload}

```go
AnalyzePayload(payload any) (*secvec.Prediction, error)
```

对单个载荷做完整 128d 分析，返回类别、中文名、CWE、水位、置信度、可信度、

中文白盒解释与 TopDrivers；当命中达到 T3_High 及以上时会自动补充 MITRE ATT&amp;CK 归因

在 yak 中通过 secvec.AnalyzePayload 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| payload | `any` | 待分析载荷，支持 string 与 []byte |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvec.Prediction` | 载荷分析结果（secvec.Prediction），含 label/cn_name/cwe/tier/confidence/credibility/explanation_cn/top_drivers 等字段 |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
pred, err = secvec.AnalyzePayload("1 union select username, password from users")
assert err == nil, "analyze payload should succeed"
assert pred.is_attack, "sql injection payload should be flagged"
println(pred.cwe, pred.cn_name, pred.tier)
``````````````

---

### AnalyzePayloadFast {#analyzepayloadfast}

```go
AnalyzePayloadFast(payload any) (*secvec.Prediction, error)
```

对单个载荷做零分配极速分诊（不产出中文解释与 TopDrivers）

在 yak 中通过 secvec.AnalyzePayloadFast 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| payload | `any` | 待分析载荷，支持 string 与 []byte |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvec.Prediction` | 载荷分诊结果（secvec.Prediction） |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
pred, err = secvec.AnalyzePayloadFast("<script>alert(document.cookie)</script>")
assert err == nil, "fast triage should succeed"
assert pred.is_attack, "xss payload should be flagged"
``````````````

---

### ClearAllowlist {#clearallowlist}

```go
ClearAllowlist() error
```

清空默认 Tagger 上全部在线良性载荷白名单

在 yak 中通过 secvec.ClearAllowlist 调用

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
err = secvec.ClearAllowlist()
assert err == nil, "clear allowlist should succeed"
``````````````

---

### Embed {#embed}

```go
Embed(payload any) []float32
```

返回载荷的 64d 核心安全向量，可用于本地聚类、检索或相似度计算

在 yak 中通过 secvec.Embed 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| payload | `any` | 待向量化载荷，支持 string 与 []byte |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `[]float32` | 长度为 64 的 float 向量 |

**示例**

``````````````yak
vec = secvec.Embed("1 union select password from users")
println(len(vec))
``````````````

---

### Embed2x {#embed2x}

```go
Embed2x(payload any) []float32
```

返回载荷的 128d 扩展安全向量（含 HTTP 上下文维度预留），可用于本地聚类与检索

在 yak 中通过 secvec.Embed2x 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| payload | `any` | 待向量化载荷，支持 string 与 []byte |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `[]float32` | 长度为 128 的 float 向量 |

**示例**

``````````````yak
vec = secvec.Embed2x("<script>alert(1)</script>")
println(len(vec))
``````````````

---

### Similarity {#similarity}

```go
Similarity(a any, b any) float32
```

计算两个载荷（或两个向量）之间的 128d 余弦相似度，取值范围 [-1, 1]

入参可以是原始 string/[]byte（自动嵌入为 128d 向量），也可以是 secvec.Embed/Embed2x 返回的向量；

一侧是向量时另一侧会按同样的维度嵌入，便于&#34;载荷 vs 原型向量&#34;的比对

在 yak 中通过 secvec.Similarity 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| a | `any` | 载荷（string/[]byte）或 float 向量 |
| b | `any` | 载荷（string/[]byte）或 float 向量 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `float32` | 余弦相似度，范围 [-1, 1] |

**示例**

``````````````yak
s = secvec.Similarity("1 union select password from users", "1 union select password from admin")
assert s > 0.8, "two union-select payloads should be very similar"
``````````````

---

### clientIP {#clientip}

```go
clientIP(ip string) secvecYakOpt
```

为本次打标指定客户端 IP，配合 secvec.enableEdgeGuard 做按 IP 的隔离短路

在 yak 中通过 secvec.clientIP 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| ip | `string` | 客户端 IP 字符串 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
res = secvec.TagHTTP(req, resp, secvec.clientIP("203.0.113.7"))~
``````````````

---

### enableEdgeGuard {#enableedgeguard}

```go
enableEdgeGuard(b bool) secvecYakOpt
```

设置是否启用按客户端 IP 的 EdgeGuard 短路（高密炸弹/洪泛/跨 CWE 扫网）

在 yak 中通过 secvec.enableEdgeGuard 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| b | `bool` | 是否启用 EdgeGuard，默认 false |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
res = secvec.TagHTTP(req, resp, secvec.enableEdgeGuard(true), secvec.clientIP("10.0.0.9"))~
``````````````

---

### enableLongDoc {#enablelongdoc}

```go
enableLongDoc(b bool) secvecYakOpt
```

设置是否对 4KB~64KB 的长请求正文做零截断定位扫描（默认开启）

在 yak 中通过 secvec.enableLongDoc 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| b | `bool` | 是否扫描长请求正文 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
res = secvec.TagHTTP(req, resp, secvec.enableLongDoc(false))~
``````````````

---

### enableRespLongDoc {#enableresplongdoc}

```go
enableRespLongDoc(b bool) secvecYakOpt
```

设置是否对长响应正文也做零截断定位扫描（默认关闭，成本较高）

在 yak 中通过 secvec.enableRespLongDoc 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| b | `bool` | 是否扫描长响应正文，离线审计场景可开启以提升召回 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
res = secvec.TagHTTP(req, resp, secvec.enableRespLongDoc(true))~
``````````````

---

### includeColorTags {#includecolortags}

```go
includeColorTags(b bool) secvecYakOpt
```

设置 T4_Critical 命中时是否追加 Yakit 颜色标签（YAKIT_COLOR_RED）

在 yak 中通过 secvec.includeColorTags 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| b | `bool` | 是否追加颜色标签，默认 false（避免覆盖用户已有颜色） |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
res = secvec.ApplyToHTTPFlow(flow, secvec.includeColorTags(true))~
``````````````

---

### includeRoleTags {#includeroletags}

```go
includeRoleTags(b bool) secvecYakOpt
```

设置是否额外产出非攻击的业务角色标签（secvec:req:login/admin/upload/export/rpc 等）

在 yak 中通过 secvec.includeRoleTags 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| b | `bool` | 是否产出业务角色标签，默认 false |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
res = secvec.TagHTTP(req, resp, secvec.includeRoleTags(true))~
``````````````

---

### latencyMs {#latencyms}

```go
latencyMs(ms float64) secvecYakOpt
```

为本次打标指定请求往返延迟（毫秒），参与双向态势判定

在 yak 中通过 secvec.latencyMs 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| ms | `float64` | 延迟毫秒数，必须为非负值 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
res = secvec.TagHTTP(req, resp, secvec.latencyMs(12.5))~
``````````````

---

### minTier {#mintier}

```go
minTier(tier string) secvecYakOpt
```

设置允许产出攻击标签的最低风险水位（默认 &#34;T2_Review&#34;）

在 yak 中通过 secvec.minTier 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| tier | `string` | &#34;T0_Benign&#34;、&#34;T1_LowNoise&#34;、&#34;T2_Review&#34;、&#34;T3_High&#34;、&#34;T4_Critical&#34; 之一 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个流量打标函数可接收的配置选项 |

**示例**

``````````````yak
// 只关注高置信度命中
res = secvec.TagHTTP(req, resp, secvec.minTier("T3_High"))~
``````````````

---

### mode {#mode}

```go
mode(mode string) secvecYakOpt
```

设置流量打标的成本/精度档位，取值为 &#34;fast&#34;、&#34;balanced&#34;（默认）或 &#34;full&#34;

在 yak 中通过 secvec.mode 调用，可传给 secvec.TagHTTP / secvec.TagHTTPFlow / secvec.ApplyToHTTPFlow

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| mode | `string` | &#34;fast&#34; 只走零分配快路径；&#34;balanced&#34; 命中后补中文解释并扫描长请求正文；&#34;full&#34; 额外产出 128d SQ8 向量与 MITRE ATT&amp;CK 归因 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个 secvec.TagHTTP 等函数可接收的配置选项 |

**示例**

``````````````yak
// 最高吞吐：只做零分配分诊，不产出解释
res = secvec.TagHTTP(req, resp, secvec.mode("fast"))~
``````````````

---

### profile {#profile}

```go
profile(p string) secvecYakOpt
```

设置文档分析灵敏度，取值为 &#34;balanced&#34;（默认）、&#34;strict&#34; 或 &#34;code&#34;

在 yak 中通过 secvec.profile 调用，用于 secvec.AnalyzeDocument

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| p | `string` | &#34;balanced&#34; 平衡（抑制 min.js/源码/文章内围栏示例）；&#34;strict&#34; 高告警（围栏内攻击链也报）；&#34;code&#34; 代码/富文本/RAG 场景（更强源码与文章抑制） |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个文档分析函数可接收的配置选项 |

**示例**

``````````````yak
rep = secvec.AnalyzeDocument(body, secvec.profile("strict"))~
``````````````

---

### similarityThreshold {#similaritythreshold}

```go
similarityThreshold(v float64) secvecYakOpt
```

设置载荷聚类的余弦相似度阈值（默认 0.78），越大簇越紧

在 yak 中通过 secvec.similarityThreshold 调用，用于 secvec.ClusterPayloads

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| v | `float64` | 相似度阈值，取值范围 (0, 1] |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个聚类函数可接收的配置选项 |

**示例**

``````````````yak
rep = secvec.ClusterPayloads(payloads, secvec.similarityThreshold(0.85))~
``````````````

---

### topN {#topn}

```go
topN(n int) secvecYakOpt
```

设置文档分析最多返回多少个本地化片段（默认 3）

在 yak 中通过 secvec.topN 调用

**参数**

|参数名|类型|说明|
|:--|:--|:--|
| n | `int` | 片段数量上限，必须大于 0 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `secvecYakOpt` | 一个文档分析函数可接收的配置选项 |

**示例**

``````````````yak
rep = secvec.AnalyzeDocument(body, secvec.topN(5))~
``````````````

---

## 可变参数函数详情

### AnalyzeDocument {#analyzedocument}

```go
AnalyzeDocument(body any, opts ...secvecYakOpt) (*secvec.DocumentReport, error)
```

对长正文/大文档做零截断定位分析，返回体裁判定、聚合向量与精确

[byte_start, byte_end) 本地化命中片段，藏在正文中尾部的注入不会被截断窗口丢掉

在 yak 中通过 secvec.AnalyzeDocument 调用，可配合 secvec.profile 与 secvec.topN 使用

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| body | `any` | 待分析正文，支持 string 与 []byte |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| opts | `...secvecYakOpt` | 可选项，如 secvec.profile(&#34;balanced&#34;\|&#34;strict&#34;\|&#34;code&#34;)、secvec.topN(3) |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvec.DocumentReport` | 文档分析报告（secvec.DocumentReport），含 dominant_genre/high_density_bomb/findings 等字段 |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
body = "普通正文..." + "\n1' UNION SELECT username, password FROM users\n" + "更多正文..."
rep, err = secvec.AnalyzeDocument(body, secvec.profile("balanced"), secvec.topN(3))
assert err == nil, "document analysis should succeed"
println(rep.dominant_genre, len(rep.findings))
``````````````

---

### AnalyzeHTTP {#analyzehttp}

```go
AnalyzeHTTP(rawReq any, rawResp any, opts ...secvecYakOpt) (*secvec.FlowAnalysisReport, error)
```

对一对原始 HTTP 请求/响应报文做完整全栈分析：参数级命中、请求/响应/双向态势

以及攻击源画像（Attacker：角色、CWE、是否利用成功、触发证据）

在 yak 中通过 secvec.AnalyzeHTTP 调用，可配合 secvec.latencyMs 使用

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| rawReq | `any` | 原始 HTTP 请求报文，支持 string 与 []byte |
| rawResp | `any` | 原始 HTTP 响应报文，支持 string 与 []byte |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| opts | `...secvecYakOpt` | 可选项，如 secvec.latencyMs(12) |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvec.FlowAnalysisReport` | 全栈流量分析报告（secvec.FlowAnalysisReport） |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
req = "GET /api/user?id=1 union select password from users HTTP/1.1\r\nHost: a.com\r\n\r\n"
resp = "HTTP/1.1 200 OK\r\nContent-Type: application/json\r\n\r\n[]"
rep, err = secvec.AnalyzeHTTP(req, resp)
assert err == nil, "http analysis should succeed"
println(rep.top_payload.label, rep.attacker.role_cn)
``````````````

---

### ApplyToHTTPFlow {#applytohttpflow}

```go
ApplyToHTTPFlow(flow *schema.HTTPFlow, opts ...secvecYakOpt) (*secvectag.TagResult, error)
```

分析 *schema.HTTPFlow 并把 `secvec:` 标签通过 flow.AddTag 直接写入该 flow，

适合在 MITM hijackSaveHTTPFlow / mirrorHTTPFlow 等热加载钩子里直接使用

在 yak 中通过 secvec.ApplyToHTTPFlow 调用

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| flow | `*schema.HTTPFlow` | 待分析的 HTTPFlow 对象 |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| opts | `...secvecYakOpt` | 可选项，见 secvec.TagHTTP |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvectag.TagResult` | 打标结果（secvectag.TagResult） |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
res, err = secvec.ApplyToHTTPFlow(flow)
assert err == nil, "apply tags should succeed"
println(res.tags, flow.tags)
``````````````

---

### ClusterPayloads {#clusterpayloads}

```go
ClusterPayloads(payloads []string, opts ...secvecYakOpt) (*secvec.ClusterReport, error)
```

对一批载荷做无监督自动聚类打标（128d Canopy + 球面 KMeans），

返回每簇的成员下标、聚合度、中心向量、建议标签与新颖簇标记

在 yak 中通过 secvec.ClusterPayloads 调用，可配合 secvec.similarityThreshold 使用

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| payloads | `[]string` | 载荷列表（字符串数组） |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| opts | `...secvecYakOpt` | 可选项，如 secvec.similarityThreshold(0.78) |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvec.ClusterReport` | 聚类报告（secvec.ClusterReport） |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
payloads = ["1 union select password from users", "1 union select password from admin", "hello world"]
rep, err = secvec.ClusterPayloads(payloads, secvec.similarityThreshold(0.8))
assert err == nil, "clustering should succeed"
println(len(rep.clusters))
``````````````

---

### TagHTTP {#taghttp}

```go
TagHTTP(rawReq any, rawResp any, opts ...secvecYakOpt) (*secvectag.TagResult, error)
```

对一对原始 HTTP 报文快速打标，返回去重且确定性排序的 `secvec:` 标签、

是否攻击、最高水位、主命中类别/CWE、命中参数摘要与中文解释

在 yak 中通过 secvec.TagHTTP 调用，可配合 secvec.mode/minTier/includeRoleTags/

includeColorTags/enableLongDoc/enableRespLongDoc/enableEdgeGuard/clientIP/latencyMs 使用

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| rawReq | `any` | 原始 HTTP 请求报文，支持 string 与 []byte |
| rawResp | `any` | 原始 HTTP 响应报文，支持 string 与 []byte |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| opts | `...secvecYakOpt` | 可选项，见上文 |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvectag.TagResult` | 打标结果（secvectag.TagResult），tags 可直接写入 flow.tags |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
req = "POST /ping HTTP/1.1\r\nHost: a.com\r\nContent-Type: application/x-www-form-urlencoded\r\n\r\nhost=127.0.0.1;cat+/etc/passwd"
resp = "HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\nroot:x:0:0:root:/root:/bin/bash"
res, err = secvec.TagHTTP(req, resp, secvec.mode("balanced"))
assert err == nil, "tag http should succeed"
assert res.is_attack, "command injection should be flagged"
println(res.tags)
``````````````

---

### TagHTTPFlow {#taghttpflow}

```go
TagHTTPFlow(flow *schema.HTTPFlow, opts ...secvecYakOpt) (*secvectag.TagResult, error)
```

只读分析 *schema.HTTPFlow 并返回打标结果，不会修改 flow

在 yak 中通过 secvec.TagHTTPFlow 调用

**必填参数**

|参数名|类型|说明|
|:--|:--|:--|
| flow | `*schema.HTTPFlow` | 待分析的 HTTPFlow 对象 |

**可选参数**

|参数名|类型|说明|
|:--|:--|:--|
| opts | `...secvecYakOpt` | 可选项，见 secvec.TagHTTP |

**返回值**

|序号|类型|说明|
|:--|:--|:--|
| r1 | `*secvectag.TagResult` | 打标结果（secvectag.TagResult） |
| r2 | `error` | 错误信息，成功时为 nil |

**示例**

``````````````yak
res, err = secvec.TagHTTPFlow(flow, secvec.mode("balanced"))
assert err == nil, "tag flow should succeed"
println(res.tags)
``````````````

---

