# 有机化学机理笔记

**弯箭头从哪里出发？哪个碳接上新基团？原来的氧去了哪里？** 这份笔记用同一组问题串起加成、重排、取代、消除和合成。每章都可以单独读，文末有可展开答案的练习。

## 从一道题开始

想得到 **PhCH₂CH₂CH(OH)CH₃**，手里有环氧丙烷。应该选 PhMgBr，还是 PhCH₂MgBr？

先把目标分子按碳的来源拆开。

```text
Ph—CH₂ ┊ CH₂—CH—CH₃
       ↑      │
     新键     OH
```

环氧丙烷已经提供右侧三个碳，剩下的片段是 **PhCH₂**。因此选 PhCH₂MgBr。苄基碳进攻环氧环的 CH₂，原环氧氧留在中间碳上，酸化后成为 OH。若用 PhMgBr，产物会少一个 CH₂。

[继续看开环和逆合成](notes/05-synthesis.md) · [练习与答案](notes/practice.md)

## 按疑问查找

| 想弄懂的问题 | 笔记 |
|---|---|
| 为什么双键先抓 H⁺？氢迁移时谁带走电子？ | [01　弯箭头、加成与重排](notes/01-electrons.md) |
| 共振式为什么不能换碳骨架？1,2 和 1,4 从哪数？ | [02　共轭、成环与芳香取代](notes/02-conjugation.md) |
| 同样是负离子，什么时候进攻碳，什么时候夺氢？ | [03　SN1、SN2、E1、E2](notes/03-competition.md) |
| 背面进攻一定改变 R/S 吗？同面加成为何得到外消旋体？ | [04　立体化学与对称性](notes/04-stereo.md) |
| 怎么判断格氏试剂该带几个碳？酸和碱从哪端开环？ | [05　醚、环氧化物与逆合成](notes/05-synthesis.md) |
| 三重峰和四重峰怎么拼出乙基？如何检验路线？ | [06　氢谱与综合练习](notes/practice.md) |

## 交互动画

在 GitHub 点 **Code → Download ZIP**，解压后双击 [index.html](index.html) 打开动画目录。可离线使用，无需安装依赖。GitHub 文件页展示 HTML 源码，下面的链接可用于查看或单独下载文件。

| 主题 | 动画 |
|---|---|
| 加成与互变 | [卤鎓离子开环](animations/chlorohydrin.html) · [丁-1-炔水合](animations/keto-enol.html) · [不对称内炔的两条路径](animations/alkyne-hydration.html) |
| 协同反应 | [狄尔斯–阿尔德反应](animations/diels-alder.html) |
| 芳香化学 | [分子内酰基化](animations/acyl-ring.html) · [苄位氧化](animations/benzyl-oxidation.html) · [硝化定位](animations/nitration.html) · [二聚关环](animations/indane.html) |
| 取代与合成 | [卤代烃四例](animations/halides.html) · [醚与环氧化物八例](animations/ethers10.html) |

**读图约定**　Ph = C₆H₅，Et = CH₂CH₃，Me = CH₃，X 表示卤素。弯箭头表示电子移动，直箭头表示反应，↔ 连接同一物种的共振式。动画中的分帧用于追踪键的变化，不能据此推断中间体的寿命。笔记讨论教材模型和主要路径，不提供实验操作规程。
