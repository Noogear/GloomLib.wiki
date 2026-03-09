# GloomLib

GloomLib 是面向 Minecraft Paper 插件开发的通用基础库，提供高性能声明式脚本引擎、数学表达式引擎等模块。

## 模块

| 模块 | 说明 |
|------|------|
| **script** | 声明式 YAML 脚本引擎 |
| **math** | 数学表达式引擎，支持变量、函数、三元条件 |
| **command** | 命令框架 |
| **configuration** | 配置管理 |
| **translation** | 多语言翻译 |
| **gui** | GUI 框架 |

## 脚本引擎

- [[脚本引擎|Script-Engine]] — 脚本结构、变量、流程概述
- [[条件判断 check|Check-Node]] — 条件检查节点
- [[动作调用 action|Action-Node]] — 调用已注册动作
- [[返回值 return|Return-Node]] — 返回值并终止
- [[多分支 switch|Switch-Node]] — 按变量值选择分支
- [[数学运算 math|Math-Node]] — 数学表达式求值
- [[复合条件 any / all|Composite-Conditions]] — OR / AND 条件组合
- [[集合操作 collect|Collect-Node]] — 集合遍历与筛选
- [[操作符参考|Operators]] — 操作符完整列表
- [[数学表达式|Math-Expressions]] — 表达式语法参考
