# 条件判断 (check)

`check` 节点用于检查变量是否满足条件。条件成立时继续执行后续节点；不成立时执行 `on_fail`（如果有），然后终止脚本。

## 基本格式

```yaml
- check: <variable>
  op: "<operator>"
  value: <value>
  on_fail:
    - # 条件不满足时执行的节点列表
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `check` | String | **是** | 检查的变量名 |
| `op` | String | **是** | 操作符（支持 `!` 前缀取反） |
| `value` | any | 视操作符 | 比较目标值 |
| `on_fail` | List | 否 | 条件不满足时执行的节点列表 |

---

## value 字段支持的类型

```yaml
# 数值
value: 100
value: 3.14

# 字符串
value: "sword"

# 布尔
value: true

# 列表（用于 in / between）
value: ["sword", "bow", "axe"]           # in：候选值列表
value: [10.0, 50.0]                       # between：[下界, 上界] 闭区间

# 变量引用
value: "{maxHp}"

# 数学表达式（数值操作符时自动解析）
value: "{maxHp} * 0.5"

# 类名（用于 instanceof）
value: "com.example.PlayerEntity"
```

---

## instanceof 类型窄化

`instanceof` 检查成功后，变量类型自动窄化为目标类，后续节点可直接访问子类属性：

```yaml
variables:
  entity: "entity"

flow:
  - check: entity
    op: "instanceof"
    value: "org.bukkit.entity.Player"

  # 窄化后可直接访问 Player 独有属性
  - action: "log"
    args: ["玩家名: {entity.playerName}"]
```

---

## 示例

### 空值检查

```yaml
- check: target
  op: "!null"
  on_fail:
    - return
```

### 数值范围

```yaml
- check: damage
  op: "between"
  value: [10, 100]
```

### 变量引用作为比较值

```yaml
- check: hp
  op: "<="
  value: "{maxHp} * 0.3"
```

### 成员检查

```yaml
- check: weaponType
  op: "in"
  value: ["DIAMOND_SWORD", "IRON_SWORD", "NETHERITE_SWORD"]
```

### 带失败回退的完整条件

```yaml
- check: damage
  op: ">"
  value: 100
  on_fail:
    - action: "sendMessage"
      args: ["伤害不足"]
    - return
```

### 空判断

```yaml
# 集合为空时通过
- check: items
  op: "empty"

# 集合不为空时通过
- check: items
  op: "!empty"
```

支持 `Collection`、`Map`、`String` 类型。

### Map 值成员检查

```yaml
# 检查 Map 是否包含指定值
- check: metadata
  op: "contains_value"
  value: "diamond"
```

仅限 `Map` 类型。若检查键是否存在，请使用 `contains`。

> 操作符完整列表 → [操作符参考](Operators)
