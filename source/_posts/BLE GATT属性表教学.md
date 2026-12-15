---
title: BLE GATT 属性表教学：从 svcCustList[] 读懂服务、特征与描述符
date: 2026-12-15 00:00:00
categories: 嵌入式开发
tags:
  - BLE
  - GATT
  - 蓝牙
  - 属性表
---

# BLE GATT 属性表教学：从一段 `svcCustList[]` 读懂服务、特征与描述符

> 适用读者：正在阅读 BLE 外设固件、需要理解 GATT 数据库结构、或准备自定义 BLE 服务的嵌入式开发者。
> 参考标准：Bluetooth Core Specification, Vol 3, Part G（GATT）。

## 1. 文档目标

读完本文，你应当能够：

- 说清 GATT 中 **服务声明、特征声明、特征值、描述符** 分别是什么；
- 理解它们在 **属性表（Attribute Table）** 中的物理排列顺序与归属关系；
- 看懂类似下面的固件数组；
- 判断某个描述符是"可选"还是"条件必需"。

```c
static attsAttr_t svcCustList[] =
{
    { attPrimSvcUuid, custSvcUuidData, ... },        // 服务声明
    { attChUuid, CommandChData, ... },               // 特征声明
    { CommandValUuid, CommandValData, ... },         // 特征值
    { attCliChCfgUuid, ... },                        // CCCD 描述符
    ...
};
```

## 2. 核心心智模型：一切皆属性

GATT 服务器对外提供的数据，最终都存储在 **属性表** 中。每个属性由四部分组成：

| 组成部分 | 含义 |
| --- | --- |
| 句柄 Handle | 属性的唯一地址，如 0x0001 |
| 类型 Type | 一个 UUID，标识这个属性"是什么" |
| 值 Value | 属性承载的数据 |
| 权限 Permissions | 读/写/认证等访问控制 |

协议规定：属性表中的属性必须按句柄递增顺序排列。固件里的静态数组，通常就是按这个顺序预先排好的 GATT 数据库。

GATT 的层次结构是：

```text
Profile（配置文件）
└── Service（服务）                 ← 容器
    ├── Characteristic（特征）       ← 数据单元
    │   ├── Characteristic Declaration
    │   ├── Characteristic Value
    │   └── Descriptor(s)           ← 可选，条件必需除外
    └── Characteristic ...
```

关键关系：

- 服务是特征的容器；
- 特征是承载数据的最小单元；
- 描述符附着在特征上，用于描述或配置特征值；
- 在扁平属性表中，层次关系靠 **声明 + 物理顺序** 来表达。

## 3. 三个核心概念

### 3.1 服务声明 Service Declaration

服务声明是 **一个服务定义的第一个属性**，作用是标记"一个新服务从这里开始"。

| 项目 | 标准定义 |
| --- | --- |
| 属性类型 Type | 0x2800 Primary Service，或 0x2801 Secondary Service |
| 属性值 Value | 该服务的 UUID，16 位或 128 位 |
| 权限 | 永远只读 |
| 边界 | 服务结束于下一个服务声明出现之前，或属性表最大句柄 |

它本身不承载业务数据，只是 **容器边界标记**。

代码映射：

```c
{
    attPrimSvcUuid,              // 类型：Primary Service Declaration
    (uint8_t *) custSvcUuidData, // 值：自定义服务 UUID
    ...
    ATTS_PERMIT_READ
}
```

### 3.2 特征声明 Characteristic Declaration

特征声明是 **一个特征定义的第一个属性**，负责"介绍"紧随其后的特征值。

| 项目 | 标准定义 |
| --- | --- |
| 属性类型 Type | 固定为 0x2803 |
| 属性值 Value | 结构化组合：特征属性 Properties + 特征值句柄 Value Handle + 特征 UUID |
| 权限 | 永远只读 |
| 关键规则 | 特征值句柄通常等于特征声明句柄 + 1 |

特征声明中的 Value 不是业务数据，而是 **元数据**，告诉客户端：

- 这个特征支持读、写、通知还是指示；
- 真正的特征值在哪个句柄；
- 这个特征是什么 UUID。

代码映射：

```c
{
    attChUuid,                 // 类型：Characteristic Declaration
    (uint8_t *) CommandChData, // 值：属性位域 + 值句柄 + 特征UUID
    ...
    ATTS_PERMIT_READ
}
```

### 3.3 特征值 Characteristic Value

特征值才是 **真正存放业务数据的属性**。

| 项目 | 标准定义 |
| --- | --- |
| 属性类型 Type | 该特征自己的 UUID，16 位或 128 位 |
| 属性值 Value | 实际业务数据，如命令、温度、心率 |
| 权限 | 由特征 Properties 和服务器策略决定 |

代码映射：

```c
{
    CommandValUuid,             // 类型：特征值 UUID
    (uint8_t *) CommandValData, // 值：真正接收/发送的数据
    ...
    ATTS_PERMIT_WRITE | ATTS_PERMIT_READ
}
```

## 4. 标准属性表排列顺序

在 GATT 属性表中，顺序是协议强制规定的，不能随意打乱：

```text
服务声明
├── 特征声明
│   ├── 特征值
│   └── 描述符（0 个或多个）
├── 特征声明
│   ├── 特征值
│   └── 描述符
└── ...
下一个服务声明
```

必须记住三条规则：

1. 服务声明开启一个服务容器；
2. 特征声明后面紧跟它的特征值；
3. 特征定义结束于下一个特征声明或下一个服务声明出现时。

因此，描述符虽然没有被特征声明直接"引用"，但它放在某个特征值之后、下一个特征声明之前，就 **归属于最近的那个特征**。

## 5. 描述符：可选，但存在条件必需

一个特征定义的最小构成是：

```text
特征声明（必需）
特征值（必需）
描述符（0 个或多个，可选）
```

所以，描述符整体上是可选的。但要注意：有些描述符在特定条件下会变成 **条件必需**。

| 描述符 | UUID | 是否可选 | 条件 |
| --- | --- | --- | --- |
| Characteristic User Description | 0x2901 | 可选 | 按需添加 |
| Client Characteristic Configuration（CCCD） | 0x2902 | 条件必需 | 特征支持 Notify 或 Indicate 时必须存在 |
| Server Characteristic Configuration（SCCD） | 0x2903 | 条件必需 | 特征支持 Broadcast 时必须存在 |
| Presentation Format | 0x2904 | 可选 | 按需添加 |

对应到代码：

```c
#ifdef INCLUDE_USER_DESCR
{
    attChUserDescUuid, ...
}
#endif
```

这是典型的 **可选描述符**，编译宏不开就不存在。

```c
{
    attCliChCfgUuid,
    (uint8_t *) CommandValClientChrConfigData,
    ...
    ATTS_SET_CCC,
    ATTS_PERMIT_READ | ATTS_PERMIT_WRITE
}
```

这是 CCCD。如果该特征支持 Notify/Indicate，它就必须存在；客户端通过写 CCCD 来开关通知。

## 6. 用代码走一遍完整结构

简化后的代码结构如下：

```c
static attsAttr_t svcCustList[] =
{
    // 服务声明：开启自定义服务容器
    { attPrimSvcUuid, custSvcUuidData, ... },

    // 特征1：Command
    { attChUuid, CommandChData, ... },                            // 特征声明
    { CommandValUuid, CommandValData, ... },                      // 特征值
    { attCliChCfgUuid, CommandValClientChrConfigData, ... },      // CCCD

    // 特征2：RtStream
    { attChUuid, RtStreamChData, ... },                           // 特征声明
    { RtStreamValUuid, RtStreamValData, ... },                    // 特征值
    { attCliChCfgUuid, RtStreamValClientChrConfigData, ... },     // CCCD

    // 特征3：Heartbeat
    { attChUuid, HeartbeatChData, ... },                          // 特征声明
    { HeartbeatValUuid, HeartbeatValData, ... },                  // 特征值
    { attCliChCfgUuid, HeartbeatValClientChrConfigData, ... },    // CCCD

    // 特征4：CommandWrite
    { attChUuid, CommandWriteChData, ... },                       // 特征声明
    { CommandWriteValUuid, CommandWriteValData, ... }             // 特征值，仅写
};
```

读法：

1. 第一项 `attPrimSvcUuid` 是服务声明，开启自定义服务；
2. 每个 `attChUuid` 是特征声明，介绍后面的特征值；
3. 特征值 UUID 条目承载实际数据；
4. `attCliChCfgUuid` 是 CCCD，归属于它上方最近的特征；
5. `CommandWriteValUuid` 只开写权限，表示客户端只能写、不能读。

## 7. 常见标志位含义

以 Ambiq/Cordio 风格为例：

| 标志 | 含义 |
| --- | --- |
| ATTS_SET_UUID_128 | 该属性使用 128 位 UUID |
| ATTS_SET_VARIABLE_LEN | 特征值长度可变 |
| ATTS_SET_WRITE_CBACK | 客户端写入时触发回调，固件可处理数据 |
| ATTS_SET_CCC | 该属性是 CCCD |
| ATTS_PERMIT_READ | 允许读 |
| ATTS_PERMIT_WRITE | 允许写 |

其中 `ATTS_SET_WRITE_CBACK` 很关键：手机写入特征值时，协议栈会回调固件，业务逻辑通常就在这里执行。

## 8. 常见误区

**误区 1：特征声明就是特征值**

不是。特征声明是元数据，特征值才是数据。两者是两个独立属性，通常句柄相邻。

**误区 2：描述符一定可选**

整体可选，但 CCCD 在支持 Notify/Indicate 时条件必需，SCCD 在支持 Broadcast 时条件必需。

**误区 3：描述符靠 UUID 自动归属特征**

不是。描述符通过 **属性表中的物理位置** 归属于最近的特征：它必须位于该特征值之后、下一个特征声明之前。

**误区 4：服务声明里存业务数据**

不是。服务声明只声明服务 UUID，是容器边界标记。

## 9. 总结

一句话概括：

> 服务声明划定容器边界，特征声明描述数据入口，特征值承载业务数据，描述符配置或补充特征行为。

在标准 GATT 属性表中：

```text
服务声明 → 特征声明 → 特征值 → 描述符 → 下一个特征声明 → ...
```

描述符整体可选，但 CCCD 在 Notify/Indicate 场景下条件必需。理解这套"声明 + 值 + 物理顺序"的规则，就能读懂大多数 BLE 外设固件中的 GATT 属性表。
