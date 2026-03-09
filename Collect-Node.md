# 集合操作

`collect` 节点用于遍历集合或数组变量，按条件筛选、计数或提取元素。

支持 `List`、`Set`、`Collection`、`Map`（遍历 values）和 Java 数组（`String[]`、`int[]` 等）。

## 基本格式

```yaml
- collect: <collectionVariable>
  op: "<operation>"
  match:
    - op: "<operator>"
      value: <value>
  store: "resultVar"         # count/index/find/filter 必填
  on_fail:                   # exists/all 可选
    - action: "fallback"
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `collect` | String | **是** | 集合变量名 |
| `op` | String | **是** | 操作类型 |
| `match` | List | **是** | 匹配条件列表（多条件为 AND 关系） |
| `store` | String | 视操作 | 结果存储变量名 |
| `on_fail` | List | 否 | 量词操作失败时执行的节点列表 |

---

## 操作类型

### 量词操作（影响控制流）

量词操作决定脚本是否继续执行后续节点，类似 `check` 的行为。

| 操作 | 取反 | 说明 |
|------|------|------|
| `exists` | `!exists` | 是否**存在**至少一个匹配元素 |
| `all` | `!all` | 是否**全部**元素都匹配 |

- 条件**成立**：继续执行后续节点
- 条件**不成立**：执行 `on_fail`（如果有），然后终止脚本

```yaml
# 如果存在包含 "sword" 的物品，继续执行
- collect: items
  op: exists
  match:
    - op: "contains"
      value: "sword"
  on_fail:
    - action: "sendMessage"
      args: ["没有找到剑"]
    - return

# 如果所有分数 >= 60，继续执行
- collect: scores
  op: all
  match:
    - op: ">="
      value: 60
  on_fail:
    - action: "sendMessage"
      args: ["存在不及格分数"]

# 取反：如果不存在诅咒物品，继续执行
- collect: items
  op: "!exists"
  match:
    - op: "contains"
      value: "curse"
```

### 提取操作（短路，找到即停）

| 操作 | `store` 类型 | 说明 |
|------|-------------|------|
| `index` | int | 首个匹配元素的索引（-1 表示未找到） |
| `find` | Object | 首个匹配元素对象（null 表示未找到） |

```yaml
# 查找第一个等于 "sword" 的元素索引
- collect: items
  op: index
  store: "foundIndex"
  match:
    - op: "=="
      value: "sword"

# 查找第一个以 "sw" 开头的元素
- collect: items
  op: find
  store: "foundItem"
  match:
    - op: "starts_with"
      value: "sw"
```

### 聚合操作（全量扫描）

| 操作 | `store` 类型 | 说明 |
|------|-------------|------|
| `count` | int | 匹配元素的数量 |
| `filter` | List | 所有匹配元素组成的列表 |

```yaml
# 统计包含 "s" 的元素数量
- collect: items
  op: count
  store: "matchCount"
  match:
    - op: "contains"
      value: "s"

# 筛选出所有包含 "s" 的元素
- collect: items
  op: filter
  store: "filteredItems"
  match:
    - op: "contains"
      value: "s"
```

---

## match 条件

`match` 列表中的每个条件复用 `check` 的全套操作符（`==`、`!=`、`>`、`contains`、`matches` 等），并支持 `!` 前缀取反。

**多个条件之间为 AND 关系**——元素必须满足所有条件才算匹配。

```yaml
# 同时满足：包含 "o" 且以 "d" 结尾
- collect: items
  op: exists
  match:
    - op: "contains"
      value: "o"
    - op: "ends_with"
      value: "d"
```

> 操作符完整列表 → [[脚本引擎 - 操作符参考|Script-Engine#操作符完整参考]]

---

## 支持的集合类型

| 类型 | 说明 |
|------|------|
| `List<T>` | 标准列表 |
| `Set<T>` | 集合 |
| `Collection<T>` | 任意 Collection |
| `T[]` | Java 数组（`String[]`、`int[]`、`double[]` 等） |
| `Map<K, V>` | 遍历 values 集合 |

引擎自动推断元素类型，为匹配条件选择正确的比较方式。

---

## 取反规则

仅量词操作（`exists` 和 `all`）支持 `!` 前缀取反：

| 操作 | 含义 |
|------|------|
| `exists` | 至少一个匹配 → 通过 |
| `!exists` | 没有任何匹配 → 通过 |
| `all` | 全部匹配 → 通过 |
| `!all` | 至少一个不匹配 → 通过 |

`count`、`index`、`find`、`filter` **不支持取反**。

---

## 完整示例

### 库存检查

```yaml
id: "inventory-checker"
event: "com.example.TradeEvent"

variables:
  items: "player.inventory"

flow:
  # 1. 必须有稀有物品
  - collect: items
    op: exists
    match:
      - op: "contains"
        value: "rare"
    on_fail:
      - action: "sendMessage"
        args: ["背包中没有稀有物品"]
      - return

  # 2. 统计稀有物品数量
  - collect: items
    op: count
    store: "rareCount"
    match:
      - op: "contains"
        value: "rare"

  # 3. 筛选所有稀有物品
  - collect: items
    op: filter
    store: "rareItems"
    match:
      - op: "contains"
        value: "rare"

  - action: "processTrade"
    args: ["{rareCount}"]
```

### 分数验证

```yaml
id: "score-validator"
event: "com.example.ExamEvent"

variables:
  scores: "student.scores"

flow:
  # 全部科目必须及格
  - collect: scores
    op: all
    match:
      - op: ">="
        value: 60
    on_fail:
      - action: "sendMessage"
        args: ["存在不及格科目"]
      - return

  - action: "grantDiploma"
```

### 多条件匹配

```yaml
id: "advanced-filter"
event: "com.example.SearchEvent"

variables:
  players: "server.onlinePlayers"

flow:
  # 查找第一个满足所有条件的玩家
  - collect: players
    op: find
    store: "target"
    match:
      - op: "!null"
      - op: "instanceof"
        value: "org.bukkit.entity.Player"

  - check: target
    op: "!null"
    on_fail:
      - return

  - action: "sendMessage"
    args: ["找到目标玩家"]
```
