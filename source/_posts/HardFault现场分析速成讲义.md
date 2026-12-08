---
title: HardFault现场分析速成讲义
date: 2026-12-07 10:00:00
categories: 嵌入式开发
tags:
  - Cortex-M
  - HardFault
  - 调试
---

# 《HardFault 现场分析速成讲义》

**总口诀**：

> HardFault 是总报警器，不是根因。
> CFSR 分三组：MMFSR 管内存保护，BFSR 管总线，UFSR 管用法。
> 总线错误先看 BFAR 地址；用法错误先反汇编 PC。
> BFARVALID 是地址有效标志，FORCED 是升级标志，别混。

**先记一句话**：

> CFSR 告诉你"哪类错"，MMFAR/BFAR 告诉你"哪个地址错"，栈帧和 CoreDump 告诉你"谁调来的"；优化等级会改变现场长相。

---

## 一、生活画面：HardFault 是总报警器

工厂总报警器响了，你不能说"根因是报警器"。你要看分面板：

- 是非法访问？→ MemManage/BusFault 相关位
- 是取指错？→ IBUSERR
- 是栈错？→ MSTKERR/STKERR
- 是未定义指令？→ UNDEFINSTR
- 是除零？→ DIVBYZERO
- 是地址错？→ BFAR/MMFAR 看门牌号

HardFault 只是"总报警"。分报警面板就是 CFSR/HFSR，监控地址就是 MMFAR/BFAR。

---

## 二、四个寄存器先认位置

Cortex-M 里你要会读：

| 寄存器 | 地址 | 作用 |
| --- | --- | --- |
| CFSR | 0xE000ED28 | 可配置故障状态，分 MMFSR/BFSR/UFSR |
| HFSR | 0xE000ED2C | HardFault 状态 |
| MMFAR | 0xE000ED34 | MemManage 故障地址 |
| BFAR | 0xE000ED38 | BusFault 故障地址 |

CFSR 是 32 位，里面装了三组：

```text
CFSR[7:0]   = MMFSR   MemManage 故障
CFSR[15:8]  = BFSR    BusFault 故障
CFSR[31:16] = UFSR    UsageFault 故障
```

所以你读到一个 CFSR 值，先拆成三块，不要一锅看。

---

## 三、CFSR 三组逐位记

### 1. MMFSR：MemManage 故障

| 位 | 名称 | 人话 |
| --- | --- | --- |
| bit0 | IACCVIOL | 取指违例，PC 跳到不能执行的地方 |
| bit1 | DACCVIOL | 数据访问违例，读写不允许的区域 |
| bit3 | MUNSTKERR | 异常返回出栈时出错 |
| bit4 | MSTKERR | 异常入栈时出错 |
| bit5 | MLSPERR | 懒保存 FPU 时出错 |
| bit7 | MMARVALID | MMFAR 里的地址有效 |

**关键**：只有 MMARVALID=1，MMFAR 才可信。

### 2. BFSR：BusFault 故障

| 位 | 名称 | 人话 |
| --- | --- | --- |
| bit8 | IBUSERR | 取指总线错，PC 飞到非代码区 |
| bit9 | PRECISERR | 精确总线错，BFAR 通常可信 |
| bit10 | IMPRECISERR | 非精确总线错，BFAR 不可信 |
| bit11 | UNSTKERR | 出栈总线错 |
| bit12 | STKERR | 入栈总线错 |
| bit13 | LSPERR | 懒保存 FPU 总线错 |
| bit15 | BFARVALID | BFAR 里的地址有效 |

**关键**：PRECISERR + BFARVALID=1，去查 BFAR 地址；IMPRECISERR 别死盯 BFAR。

### 3. UFSR：UsageFault 故障

| 位 | 名称 | 人话 |
| --- | --- | --- |
| bit16 | UNDEFINSTR | 未定义指令，PC 指向数据或坏指令 |
| bit17 | INVSTATE | 非法状态，常见 Thumb 位不对 |
| bit18 | INVPC | 非法 PC，异常返回地址坏 |
| bit19 | NOCP | 无协处理器，用了没开的 FPU/DSP |
| bit20 | STKOF | 栈溢出 |
| bit24 | UNALIGNED | 非对齐访问 |
| bit25 | DIVBYZERO | 除零 |

**关键**：UNDEFINSTR 先反汇编 PC；UNALIGNED 查结构体打包和指针强转；DIVBYZERO 查除数来源。

---

## 四、HFSR：为什么升级成 HardFault

| 位 | 名称 | 人话 |
| --- | --- | --- |
| bit1 | VECTTBL | 向量表读错误 |
| bit30 | FORCED | 被其他故障升级上来 |
| bit31 | DEBUGEVT | 调试事件 |

看到 FORCED=1，说明根因不在 HardFault 本身，要回 CFSR 看是 MemManage、BusFault 还是 UsageFault 升级上来的。

---

## 五、BFARVALID 和 FORCED 别混

| 位 | 在哪个寄存器 | 管什么 | 人话 |
| --- | --- | --- | --- |
| BFARVALID | CFSR.BFSR bit15 | 地址有效标志 | "BFAR 里的地址能信吗？" |
| FORCED | HFSR bit30 | 升级标志 | "HardFault 是别的故障升上来的吗？" |

- **BFARVALID 不是 Force 开关**，它是状态位。
- **FORCED 不是地址有效标志**，它是升级记录。

---

## 六、MMFAR/BFAR 什么时候能信

这是进阶必须钉死的：

- **MMFAR 可信条件**：MMARVALID=1。
- **BFAR 可信条件**：BFARVALID=1，且通常是 PRECISERR。
- **IMPRECISERR 时 BFAR 可能不可信**。因为写缓冲导致错误延迟报告，地址已经对不上。

一句话：

> 先看 VALID 位，再看地址；没有 VALID，地址只能当线索，不能当结论。

---

## 七、异常入栈 8 个字：现场地基

Cortex-M 异常入栈时，硬件自动压 8 个字，从低地址到高地址：

```text
R0, R1, R2, R3, R12, LR, PC, xPSR
```

按 SP 偏移取：

```text
SP + 0x00 : R0
SP + 0x04 : R1
SP + 0x08 : R2
SP + 0x0C : R3
SP + 0x10 : R12
SP + 0x14 : LR
SP + 0x18 : PC
SP + 0x1C : xPSR
```

**注意**：

- SP 不在栈帧 8 个字里，SP 是找栈帧的指针。
- LR 在前，PC 在后。
- 当前 SP 是 MSP 还是 PSP？看 EXC_RETURN 的 bit2。
- 如果开了 FPU 懒保存，还可能多一块 FPU 上下文。
- 同步故障时，栈帧里的 PC 通常指向出问题的那条指令附近；非精确总线错时可能指向后面。所以 PC 要和 CFSR 一起看，不要单看。

---

## 八、两条排查路径，千万别交叉

**路径 A：总线错误**

```text
BFSR 置位
    → 看 PRECISERR 还是 IMPRECISERR
    → PRECISERR + BFARVALID=1：先查 BFAR 地址
    → IMPRECISERR：BFAR 不可信，查写缓冲、DSB/ISB、外设时序
    → 再反汇编栈帧 PC，看哪条指令访问了这个地址
    → 再看 LR，判断调用链
```

**路径 B：用法错误**

```text
UFSR 置位
    → UNDEFINSTR：直接反汇编栈帧 PC，看 CPU 取到了什么
    → UNALIGNED：查访问地址对齐、结构体打包、指针强转
    → DIVBYZERO：查除法指令现场、除数来源
    → 再看 LR，判断调用链
```

一句话：**总线错误先看地址，用法错误先看指令。**

---

## 九、BFAR、PC、LR 分工

| 寄存器 | 回答的问题 | 人话 |
| --- | --- | --- |
| BFAR | 哪个地址出事？ | "哪间房子着火了？" |
| PC | 哪条指令访问了它？ | "谁点的火？用的什么工具？" |
| LR | 从哪个函数调来的？ | "谁派他来的？" |

**BFAR 找地址，PC 找指令，LR 找调用者。**

- 总线错误：先 BFAR，再 PC，再 LR。
- 用法错误：先 PC，再 LR，BFAR 不是这条线。

---

## 十、故障特征对照表

| 类型 | 关键位 | 现场特征 | 先查什么 |
| --- | --- | --- | --- |
| 非法数据访问 | DACCVIOL 或 PRECISERR+BFARVALID | 地址非法或权限不对 | BFAR、指针来源、MPU |
| 取指总线错 | IBUSERR | PC 飞到非代码区 | 栈帧 PC、LR、函数指针 |
| 栈错误 | MSTKERR/STKERR/STKOF | 入栈/出栈地址坏 | SP、栈溢出、栈边界 |
| 非精确总线错 | IMPRECISERR | BFAR 不可信 | 写缓冲、DSB/ISB、外设时序 |
| 未定义指令 | UNDEFINSTR | PC 指向数据或坏指令 | 反汇编 PC、跳转表 |
| 非对齐 | UNALIGNED | 访问地址不对齐 | 结构体打包、指针转换 |
| 除零 | DIVBYZERO | 除法指令现场 | 除数来源 |
| 协处理器未开 | NOCP | 用了 FPU/DSP 但没使能 | CPACR、启动配置 |

---

## 十一、CoreDump 分析：离线还原现场

CoreDump 至少要有：

- 通用寄存器 R0-R15
- xPSR
- CFSR/HFSR/MMFAR/BFAR
- 当前 SP 和栈内存一段
- 出错时的 EXC_RETURN

**分析顺序**：

1. 看 CFSR 分类。
2. 看 BFAR/MMFAR 是否有效。
3. 看栈帧里的 PC 反汇编。
4. 看 LR 属于哪个函数。
5. 看 SP 是否越界。
6. 回源码找对应行，提假设，做验证。

CoreDump 的价值：**现场不丢，可以离线反复看。** 一进 HardFault 就重启，现场就没了。

---

## 十二、优化等级对现场的影响

- **-O0**：栈帧完整，变量在栈上，断点准，但慢。
- **-O2**：内联、重排、变量进寄存器、代码删除，断点漂移，变量"消失"，现场和源码对不上。

**对策**：

- 关键变量加 volatile。
- 先看反汇编，不要只看 C。
- 保留优化后的 ELF 和 Map。
- 用 -O0/-O2 对比复现。
- 不要拿优化后的 PC 硬套源码行号，先反汇编确认。

一句话：**优化等级会改变现场长相，但不会改变故障分类。先靠 CFSR 分类，再靠反汇编定位。**

---

## 十三、必须掰正的六个误区

**误区 1：把 BFARVALID 当成 Force 开关。**

错。BFARVALID 是地址有效标志；Force 是 HFSR.FORCED。

**误区 2：IMPRECISERR 时硬信 BFAR。**

错。非精确总线错，BFAR 可能已经对不上真正出事的地址。

**误区 3：UNDEFINSTR 时先去查 BFARVALID。**

错。UNDEFINSTR 在 UFSR，属于用法错误，先反汇编栈帧 PC。

**误区 4：PRECISERR + BFARVALID=1 先看 PC。**

错。第一优先看 BFAR 地址，再用 PC 找指令。

**误区 5：异常入栈顺序记成 ...PC, LR...**

错。顺序是 R0,R1,R2,R3,R12,LR,PC,xPSR，LR 在前，PC 在后。

**误区 6：一进 HardFault 就重启。**

错。先保现场：CFSR/HFSR/MMFAR/BFAR、栈帧 PC/LR/SP。现场丢了，只能猜。

---

## 十四、这一讲过关标准

你要能：

- 说出 CFSR 三组：MMFSR、BFSR、UFSR。
- 看到 PRECISERR + BFARVALID，知道去查 BFAR。
- 看到 IMPRECISERR，知道 BFAR 不可信。
- 看到 FORCED，知道回 CFSR 找根因。
- 能从栈帧取 PC/LR/SP，并反汇编 PC。
- 能说出优化等级会怎么影响现场。
- 能分清 BFARVALID（地址有效标志）和 FORCED（升级标志）。

---

## 十五、HardFault 现场填表模板

| 项目 | 内容 |
| --- | --- |
| 现象 | 什么时候崩、是否偶发 |
| CFSR | 值、拆成 MMFSR/BFSR/UFSR |
| HFSR | 是否 FORCED/VECTTBL |
| MMFAR/BFAR | 值、VALID 位是否置位 |
| 栈帧 PC | 出错指令地址 |
| 栈帧 LR | 从哪个函数调来 |
| SP | MSP/PSP、是否越界 |
| 反汇编 | PC 对应哪条指令、访问哪个地址 |
| 根因 | 空指针/越界/非对齐/栈溢出/优化 |
| 验证 | 改了什么、结果如何 |

**注意**：数据不够时写"判断不了"是专业，不是不会。BFAR 只告诉你哪个地址疼，"为什么疼"要靠 PC 反汇编、栈帧寄存器、Map 和 MPU 配置一起回答。

---

## 最后三句话

1. HardFault 是总报警器，CFSR 才是分报警面板。
2. 总线错误先看 BFAR 地址，用法错误先反汇编 PC。
3. BFAR 找地址，PC 找指令，LR 找函数；数据不够时，说"判断不了"是专业。

---

这份讲义你先拿它对照现场。下一讲我们进存储与总线进阶：Cache 写策略、clean/invalidate、内存屏障、MPU、DMA 描述符、总线仲裁。
