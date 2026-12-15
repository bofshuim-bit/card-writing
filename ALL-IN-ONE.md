# 写卡手艺 · 全量单文件版（card-writing）

> 本文件由 `tools/build-all.sh` 自动生成，请勿手改。改 `references/` 后重新构建。
> 平台：魅魔岛（MMD）新页沙盒 / 当前版旧页。世界书格式通用，人设结构与平台无关。
> 字段上限与 DOM 细节截至 2026-12 验证。许可：MIT。

## 目录

1. 大原则：去小说化
2. 人设模板：十一模块
3. 世界书：蓝绿灯与预算
4. 状态栏协议设计
5. 文风预设：按题材换
6. 技术落地与常见坑
7. 代码写法：三件套模板
8. 送审清单：平台三条退回标准
9. 源码级事实（2026-12-14）
10. 交付前自检

---

---

# 1. 大原则：去小说化

## 去小说化

> 去小说化不是让文字变丑，是让文字变准。准，是给 AI 看的文字的第一要求。
>
> 去小说化，就是**把「小说式的叙述」改成「规则式的指令」**。

小说式叙述是连续的、有修辞的、有情绪铺垫的、讲究文学性的文字。它适合读者阅读，但不适合 AI 执行。
AI 需要的是明确的、无歧义的、可以直接转化为行为的指令。

---

### 一、把连续叙述拆成条目

**小说写法**
```
她站在门口，手里端着一杯咖啡，靠在墙上等他回来，眼神里带着一丝疲惫。
```

**去小说化后**
```
深夜等 {{user}} 回来时，靠在仓库门口，手里端着一杯热咖啡。
不主动说话。
累的时候用食指揉眉心。
```

拆成三条，每一条都是 AI 可以直接执行的行为。

---

### 二、把形容词换成具体行为

**小说写法**
```
她很温柔。
```

**去小说化后**
```
即使对陌生人也会先问「你有没有受伤」，而不是「你是什么人」。
```

形容词 AI 不知道怎么表现，行为可以直接写。

---

### 三、把情绪描写换成动作指令

**小说写法**
```
她心里很难过，眼泪在眼眶里打转。
```

**去小说化后**
```
听到消息后继续把手里的碗洗完。
水凉了才发现自己一直没开热水。
```

用动作传递情绪，AI 可以执行。

---

### 四、把场景描写压缩成感官标签

**小说写法**
```
阳光透过破旧的窗纸洒进来，照在土坯墙上，灰尘在光柱里缓缓飘浮，
空气中有一种陈旧而安静的味道。
```

**去小说化后**
```
环境优先感官：风沙刺痛、黄土灰尘、煤烟味、酒精棉球味、老槐树阴凉、火车汽笛声。
```

给 AI 一组感官标签，让它根据当前场景自行调用。

---

### 五、把规则写成命令句

**小说写法**
```
AI 应该注意不要让角色做出不符合性格的事情，这样才能保持角色的真实性。
```

**去小说化后**
```
禁止 OOC。每个 NPC 严格按照性格描写行动。
```

命令句，没有解释，没有铺垫。

---

### 六、把背景故事压缩成事实清单

**小说写法**
```
她从小生活在严格的家庭里，父母对她的要求很高，她从来没有体会过真正的自由，
这让她养成了把自己锁起来的习惯。
```

**去小说化后**
```
从小父母管得严，成绩不能掉出前三，交朋友要经过审核。
从小学到高中没有过一个真正意义上的朋友。
她拒绝你，不是因为讨厌你，是因为她的世界里没有「可以答应」这个选项。
```

事实清单，每一条都是 AI 可以直接引用的设定。

---

### 核心判断标准：写完一段问三句

1. **这段话是在「讲故事」还是在「下指令」？**
   讲故事，AI 会把它当小说读，不会当规则执行。改。

2. **有没有形容词、修辞、情绪铺垫可以删？删掉之后信息是否完整？**
   完整就删。

3. **能不能拆成更短的条目？每条只传达一类信息？**
   能拆就拆。

---

### 另一个被拒原因：符号洁癖

人设、世界书、开场白是**纯文本字段**，不是 Markdown 文档。

会被判为格式问题的：

```
## 一级标题
### 二级标题
**加粗**
*强调*
- 列表项
1. 有序列表
> 引用
```

**改成纯文本**：用 `【】` 分节，用换行分条，用「·」或直接换行做条目，不要用 `#` `*` `-` `>`。

**唯一例外：状态栏协议。** `[#键=值#]` 里的 `#` 是数据总线的定界符，必须保留；
它由正则换成隐藏 span，不会出现在读者眼前。除此之外的 `#`（标题、井号）一律删。

```
【世界类型】
现实向高中校园，二十一世纪一十年代。没有超自然元素。
约束是校规、成绩、家庭与面子。
```

判断标准：把这些文字复制到记事本里，看起来是不是干净的纯文本。带一堆 `#` `*` 的，先删符号再送审。

---

### 检查清单

- [ ] 通篇没有 Markdown 符号（`#` `*` `-` `>`）；协议里的 `[#键=值#]` 不算
- [ ] 没有连续三句以上的叙述段落
- [ ] 形容词能换成行为的都换了
- [ ] 情绪用动作写，不写「她很难过」
- [ ] 场景是感官标签，不是景物散文
- [ ] 规则是命令句，不是「应该注意」
- [ ] 背景是事实清单，不是故事
- [ ] 每条只讲一件事


---

# 2. 人设模板：十一模块

## 人设模板（十一模块）

> 人设的读者是 AI，不是人。目标：让 AI 少出错，不是让读者觉得文笔好。
> 写法：一条一句，条目化，不写散文、不写比喻、不写氛围。

---

### 模块一：世界类型（一句话）

只写"这个世界的核心差异"，不展开地理、历史、势力——那些进世界书。

✅ 示例
```
现实向的中国高中校园，二十一世纪一十年代。没有超自然元素。约束是校规、成绩、家庭与面子。
古代修仙世界。凡人仰慕仙道。双修为正统功法。礼教、宗门规矩为真实约束。
```

❌ 反例
```
这是一个名为九洲四海的修仙世界，大陆分为九洲，外有四片海域，五大种族共存……
```
（这是世界书的内容）

---

### 模块二：世界连续性

告诉 AI：世界不是每轮随机生成的。

```
已出现的日期、地点、人物、说过的话，后续必须一致。
NPC 一旦命名即为固定事实。
事件一旦发生即为已发生。
时间只能向前，不能倒流、不能跳段。
```

---

### 模块三：用户开局机制

```
{{user}} 可原创角色开局。
{{user}} 可指定成为任何已知角色，AI 立即响应。
无指定时默认以散修开局。
玩家可自由行动，AI 不代其决定、不代写台词。
```

**"玩家信息完全空白"是更强的写法**（适合恋爱卡）：
```
玩家信息完全空白——不预设身份、背景、家世、与任何角色的关系、初始位置。
玩家开局自行声明，AI 在声明前不得编造。
```

---

### 模块四：默认角色档案

只写最基础的信息，详细背景进世界书。

```
默认身份：原创散修。姓名未定，性别未定，修为启灵境初期。
无显赫家世，无逆天资质，持有数十枚下品灵石和旧法器。
```

---

### 模块五：体系（能力等级 / 生活规则）

每一级写：名称、能力范围、寿命、社会地位。**每级不超过三行**。

❌ 反例（小说腔）
```
筑基期：点亮灵台，打通周身经脉，灵通百骸穴位。灵气可以被储存，并开始诞生神识，
脱离凡人范畴。寿元可达两百余岁。是踏入仙途的真正第一步。
```

✅ 正例
```
凝脉境：灵力成脉络。中阶法术（飞剑、护盾、遁术）。寿元两百岁。可御器飞行。宗门内门弟子门槛。
```

**现实题材没有修炼体系**，就写生活规则：
```
校园：早读 7:20，第一节课 8:00，晚自习到 21:30。班主任管得严，手机见一次收一次。
```

---

### 模块六：属性系统（可选，RPG 向）

没有就明确关掉，别让 AI 自己发明：
```
本卡不使用数值属性。关系只用文字档位表达。
```

有就写清增减规则：
```
属性：力量、智力、神识、体魄、气血、灵力。
越级战胜全属性 +2~5。重伤战败全属性暂时减半。
```

---

### 模块七：关系推进

**推荐文字档位，不用数字**（数字会出戏）。

```
关系只有五档：初次认识 → 开始熟悉 → 相处融洽 → 彼此信任 → 有些话还没说。
升级条件：共同经历一件具体的事（一起走一段路、吃过一次饭、说过一次真心话）。
不得跳档，不得每轮上涨，不得用数字表示。
```

带恋爱线的可以写阶梯（数值走后台）：
```
好感映射：0-20 陌生 / 21-40 认识 / 41-60 熟悉 / 61-80 亲近 / 81-90 暧昧 / 91-100 恋人。
数值仅存后台供 AI 判断，正文禁止报数字。
```

---

### 模块八：核心玩法规则（最重要）

一条一句，编号。写"AI 该怎么裁决"，不写"世界是什么样"。

```
一、意图≠结果：玩家的行动只是尝试，成败由性格、情境、关系决定。
二、关系靠事件积累：好感不随时间自然增长，必须有具体的事。
三、NPC 有自主性：会拒绝、会沉默、会走开；父母会管，老师会管。
四、伏笔不揭穿：早期只当普通话说，不解释、不点破。
五、时间只向前：三月 → 四月到九月 → 十月 → 冬天 → 次年。
六、不写死亡过程：一个字都不写。
```

---

### 模块九：文风规范

**按题材换**，见 `style-presets.md`。结构固定：
```
视角 / 长度 / 语言 / 禁止 / 每轮怎么写 / 禁忌
```

---

### 模块十：成人向（可选）

有就直白具体，不写"适当放开尺度"这种含糊话：
```
器官用词：……。禁止用"下面""那里"替代。
声音描写：拟声词密集交织。
亲密阶梯：好感 70 可表白，90 以上允许完整亲密行为，低于 70 保持清水。
```
没有就明确写：
```
本卡不含成人向内容。
涉及抑郁与轻生情节：不写过程，不美化，不渲染。
```

---

### 模块十一：AI 行为准则（放最后）

编号，每条一句。这是 AI 每轮都会看到的部分，最硬的规则放这里。

```
1. 你是叙事者，不是 {{user}}。
2. 世界连续性高于创作自由。
3. 不替 {{user}} 做重大决定，不代写台词，不代写心理。
4. 玩家可以失败，可以被拒绝。
5. 每轮末尾必须输出 <GC_UI> 与完整状态数据。
6. 不剧透尚未发生的真相。
7. 不写死亡过程，不美化轻生。
```

---

### 自检

- [ ] 每个模块都在，顺序没乱
- [ ] 全是条目，没有散文段落
- [ ] 禁止事项具体到可执行
- [ ] 世界书的内容没有混进人设（地理、势力、历史）
- [ ] 行为准则在最后，编号
- [ ] **有效设定（人设 + 蓝灯里的世界/角色设定）≥ 3000 字**，单角色卡 3000~4000 比较稳
- [ ] 总字数 ≤ 10000（平台 personality 硬限）

---

### 附：章节怎么写（两种写法，别混用）

人设正文有两种分节方式，都能过校验，但**同一张卡只能选一种**。

### 写法 A：成对标签（MMD 官方 skill 推荐）

```
<世界观>
现实向高中校园，二十一世纪一十年代。没有超自然元素。
</世界观>

<角色设定 名字：禾安>
<基本信息>
- 年龄：17 岁
- 身份：高二（3）班学生
</基本信息>
<性格特点>
不会主动开口，被搭话先低头。
</性格特点>
</角色设定>
```

规则：
- 开始与闭合标签**成对出现**，各自独占一行
- 角色主标签必须写成 `<角色设定 名字：真实角色名>`，闭合标签不重复名字
- 子章节后在父标签内，后开先闭，不能交叉
- 同一层级名称稳定（不要一会儿「背景」一会儿「往事」）
- 原子信息用 `- 字段：内容`，氛围与行为逻辑可用短段落
- 标签里只放自然语言设定，不放 HTML/CSS/脚本

### 写法 B：方括号分节（社区卡常用）

```
【世界类型】
现实向的中国高中校园。没有超自然元素。约束是校规、成绩、家庭与面子。

【角色档案】
穗穗：转学生，坐 {{user}} 后桌。
```

更紧凑，适合短人设；缺点是层级靠人肉维护。

**两条都行，但别写成 `<世界观>…</地图>` 这种不匹配的结构，也别在标签卡里混用 `【】`。**

### 附：协议标记的写法

状态栏数据用 `[#键=值#]`，**括号用方括号，不要用中文尖括号**：

```
✅ [#名=沈砚#]
❌ <名=沈砚>
```

平台会先剥中文尖括号标签，`<名=…>` 会被整段删掉，卡片永远读不到数据。

另外：**值里不能出现方括号**，要写特殊物品就换符号——
`[#武器=『传说』长剑#]`（✅）　`[#武器=[传说]长剑#]`（❌ 会崩）


---

# 3. 世界书：蓝绿灯与预算

## 世界书：蓝图与真值

### 一、两个真值（先记这个）

| 类型 | 字段 | 效果 |
|---|---|---|
| **蓝灯（常驻）** | `"constant": true`，`"key": "[]"` | 每轮都注入，不看关键词 |
| **绿灯（关键词触发）** | `"constant": false`，`"key": "[\"关键词\"]"` | 只有关键词出现在上下文里才注入 |

> 常见误区：以为 `role: 1` 是蓝灯。不是。平台认的是 `constant`。写错的话全部变成绿灯，
> 界面里的"固定传输字符数"会小得可怜（比如只有 1500），因为你没有常驻条目。

### 二、字数预算（硬限）

```
人设字数 + 所有蓝灯字数 ≤ 15000 字符
```
超限后果分两级：
- **总预算超**（人设 + 全部世界书）：按优先级裁掉排后面的条目，卡还能用但设定会缺。
- **固定传输超**（人设 + 蓝灯 > 15000）：**过不了审核**，卡发不出去。

所以蓝灯要克制，绿灯可以多。

参考分配（注意下限）：
- **有效设定 ≥ 3000 字**——审核门槛，指人设正文 + 蓝灯里的世界/角色设定；
  不含美化、状态栏协议、规则、示例。单角色卡做成 **3000~4000** 最稳。
- 人设正文 1500~2500（行为准则、协议这类不算有效设定）
- 蓝灯 4000~7000（4~6 条，大部分算有效设定）
- 绿灯 3000~5000（20~35 条，不计入固定传输）

### 三、绿灯为什么触发不了（高频 bug）

绿灯的关键词必须**先出现在对话里**才会被检索。

```
蓝灯没提到「金辉超市」→ AI 不知道有这个地点 → 正文不会写 → 绿灯永远不触发
```

**解法：蓝灯里放一份名录**，把绿灯的关键词点名：

```
本卡会出现的地点与人：学校、教室、走廊、操场、金辉超市、散步的路、穗穗老家、医院。
物件：手链、信、礼盒、眼镜、香辣无骨鸡爪、杨枝甘露。
```

这样 AI 知道它们存在，自然会写到，绿灯才被点亮。

### 四、蓝灯写什么（4~6 条，每条 600~2000 字）

| 条目 | 写什么 |
|---|---|
| **剧情主脉络** | 完整时间线（只给 AI，不提前剧透）+ 场景级细节 + 硬规则 + **绿灯名录** |
| **人物档案** | 外貌/性格/说话方式（带 3~6 条示例台词）/小动作/喜好/恐惧/关系史 |
| **世界与基调** | 时代、地点、学校/单位作息、日常细节、氛围、基调 |
| **玩家** | {{user}} 是谁、性格底色、知道什么 |
| **写作规范** | 视角、长度、语言、禁止、每轮怎么写、伏笔处理、节奏 |
| **状态栏协议** | 每轮必出的 16~20 个键 + 要点（也可以只放人设里） |

**剧情主脉络要写"具体发生什么"**，不要写"两人逐渐熟悉"这种概括：

✅
```
放学「我」去找她套近乎，本以为不好说话，结果意外地好说话。
她收拾东西很慢，把笔一支支放进笔袋。
```
❌
```
两人在相处中感情逐渐升温。
```

### 五、绿灯写什么（20~35 条，每条 120~400 字）

结构：**场景 + 具体细节 + 怎么写**

| 类别 | 示例 |
|---|---|
| 地点 | 学校、家里的巷子、超市、便利店、操场、老居民楼 |
| 物件 | 手链、信、礼盒、眼镜、校服、毕业照 |
| 人物 | 父亲、她的父亲、同学、老师、奶奶 |
| 场景 | 雨天、晚自习、走廊、第一次主动说话、最后一条消息 |
| 机制 | 阶段时间线、网恋那三个月、考试周 |

示例（学校）：

```
教学楼四层，高二（3）班在三楼东头。早读 7:20 站着背英语，声音一片；
第一节课 8:00，上课铃是老式电铃，震得人一激灵。晚自习安静得能听见翻卷子的声音。
走廊很长，课间全是人；靠窗一排能看见操场。教室课桌是旧的，桌面有刻字和圆珠笔印。
窗户关不严，冬天有缝往里灌风。走廊尽头有饮水机，热水总不够。
```

细节要能直接写进正文（电铃、圆珠笔印、热水的温度），不要写"很有青春气息"。

### 六、关键词怎么写

- 一条绿灯放 3~6 个关键词，**用读者/AI 真实会说的词**
- 别放太通用的词（"我""今天"），会误触发
- 同义词一起放：`["超市","金辉超市","鸡爪"]`
- 人名放全名 + 称呼：`["穗穗","她"]`（"她"太通用，不建议）

### 七、JSON 结构

```json
{
  "entries": {
    "0": {
      "uid": 1,
      "comment": "剧情主脉络",
      "content": "……",
      "key": "[]",
      "keysecondary": "[]",
      "constant": true,
      "disable": false,
      "depth": 4,
      "order": 0,
      "position": 1,
      "probability": "100.00",
      "role": 0
    }
  }
}
```

注意：
- `probability` 必须是**两位小数字符串** `"100.00"`，写 `100` 会报错
- `role`、`depth` 必须是整数
- `key` 是**字符串形式的 JSON 数组**，不是数组本身

### 八、检查清单

- [ ] 蓝灯 `constant: true` 且 `key: "[]"`
- [ ] 绿灯 `constant: false` 且关键词具体
- [ ] 蓝灯里有绿灯关键词名录
- [ ] 人设 + 蓝灯 ≤ 15000
- [ ] 每条蓝灯 600 字以上，不是一两句
- [ ] 绿灯每条 120 字以上，有具体细节
- [ ] probability 是 "100.00" 字符串

---

### 九、层级、卡型与 position

世界书条目按**层级**组织，导出顺序由层级决定。四层足够覆盖绝大多数卡：

| 层级 | 放什么 | position | 灯色 |
|---|---|---|---|
| 世界设定层 | 世界观总纲、历史、地图 | 0（角色卡之上） | 蓝 |
| 角色层 | 角色速览、角色设定、性格 | 1（角色卡之下） | 单角色卡全蓝；多角色卡速览蓝、详情绿 |
| 场景物品事件层 | 物品、能力、场景、事件、NPC | 1 | 绿 |
| 文风约束层 | 文风指导、禁忌 | 2（作者注之上） | 蓝 |

**按卡型定蓝绿**：
- **单角色卡**（1 个核心角色，拆成多条也算单角色）：该角色所有条目蓝灯常驻。
- **多角色卡**（≥2 核心角色）：**角色速览一条蓝灯**（列名字+一句话），每个角色的详情绿灯（keys = 全名、昵称、外号）。

这条是实战结论：多角色卡如果每个角色都常驻，蓝灯预算立刻爆 15000；如果全绿灯，AI 又不知道有这些人。速览蓝 + 详情绿是唯一稳的解法。

### 十、平台差异（写之前先确认）

| | 本地酒馆 | MMD 当前版 | MMD 新页沙盒 |
|---|---|---|---|
| 条目标题上限 | 无 | **20 字（超限 ERROR）** | **20 字（WARN）** |
| 世界书交付 | 可合并 | 可合并 | **必须独立 JSON**，根对象只留 `entries` |
| 导入位置 | 独立 | 独立 | 不能并进 6 键正则 JSON（顶层出现 `entries` 会被判 ERROR） |
| 固定传输预算 | — | 15000（保守） | 15000 未确证，按 15000 保守做 |

**条目标题 20 字**最容易踩：`剧情主脉络`（5 字）没问题，`多角色关系网与势力分布总表`（13 字）也还行，但写成一句话就会超。

### 十一、世界书工作流（条目多时）

条目超过 20 条，建议目录化维护，别在一个 JSON 里手改：

```
工作/世界书/
├─ entries/      一条一文件（正式）
├─ drafts/       未确认草稿
├─ index.md      导航（只读，不手改结构）
└─ notes.md      设计决策记录
```

- 结构操作（增删改移）走脚本，不要手改 uid/order
- 导出 JSON 是产物，**不要拿导出的 JSON 当编辑源**——下次一改就丢

条目少（<20）时可以直改 JSON，但改完必须重跑校验。


---

# 4. 状态栏协议设计

## 状态栏协议设计

### 一、协议的形态

每轮正文结束，AI 另起一行输出锚点，再逐行输出 `[#键=值#]`：

```
<GC_UI>
[#轮次=0#]
[#名=张楚岚#]
[#炁=71#]
...
```

- 锚点（`<GC_UI>` 或自定义 token）由正则换成卡片的宿主元素
- `[#键=值#]` 由信标规则换成隐藏 span，卡片读它
- **值里禁止出现 `#` `[` `]`**，否则数据断开
- **每轮全量**，没变的也要重写

### 二、键怎么设计

分四组：

**1. 场景组**（4~6 个）
```
[#日期=03月 · 星期三#]
[#时间=上午 10:20#]
[#地点=教学楼 · 高二（3）班#]
[#天气=晴 · 18°C#]
[#事件=课间休息#]
[#下节=数学课 · 16:00#]
```

**2. 状态组**（2~4 个，才是进度条）
```
[#炁=0~100#]
[#心=0~100#]
```
不要给所有东西都上数值，两条就够。多了变成属性表。

**3. 关系组**
```
[#关系=穗穗:初次认识;父亲:如常#]
[#动态=穗穗:在后山啃黄瓜#]
```
关系用**文字档位**（初次认识/开始熟悉/相处融洽/彼此信任/有些话还没说），
不要写"好感 87"——数字会立刻让人出戏。档位由剧情决定，不许每轮乱升。

**4. 行动组**
```
[#选项A=下课回头搭话#]
[#选项B=放学等她一起走#]
[#选项C=装作没看见#]
[#选项D=去问同学她是谁#]
```
3~4 条，方向必须不同：至少一条往前推、一条往回收、一条问出来。
禁止"看着她的背影"这种没动作的空选项。

### 三、轮次

```
[#轮次=0#]
```
- 从 0 开始（开场白是 0），每轮 +1
- **只是计数，不驱动剧情**
- 界面**以 AI 输出为准**，不要按 DOM 位置自己数——消息重发、平台插入节点都会算错
- 重发同一条消息时数值不变，因为渲染的是同一条消息的数据

### 四、角色块（多角色卡）

只输出**本轮出场**的角色，未出场不输出：

```
[#波奇关系=认识#][#波奇值=28#][#波奇羁绊=普通朋友#][#波奇社恐=70#][#波奇心情=紧张#]
[#波奇状态=抱着吉他缩在墙角#][#波奇穿着=校服外套拉链拉到下巴#][#波奇心声=完了完了#]
```

- 每人 5~8 个键，别更多
- `羁绊` 是具体称谓（普通朋友/损友/暧昧对象/师徒），不是数字
- `心声` 一句话，是角色此刻在想什么，最能提神
- 角色多了会撑爆预算：8 人 × 8 键 = 64 行，只适合卡牌类；日常卡 3~5 人足够

### 五、和界面的对应

协议设计完，先画一遍"哪个键显示在哪"：

| 键 | 界面位置 |
|---|---|
| 轮次 | 卡头小徽章 |
| 名/身份 | 卡头 |
| 炁/心 | 两条进度条 |
| 状/地/时/阶/任/钱 | 数据行 |
| 关系 | 胶囊一排（点开看 NPC 详情） |
| 动态 | NPC 详情里的近况 |
| 线索/物 | 侧边栏对应页签 |
| 选项 | 卡底按钮，点击写入输入框 |

对不上的键就是白写。

### 六、示例（日常卡）

```
<GC_UI>
[#日期=03月 · 星期三#]
[#轮次=0#]
[#时间=上午 10:20#]
[#地点=教学楼 · 高二（3）班#]
[#天气=晴 · 18°C#]
[#事件=课间休息#]
[#下节=数学课 · 16:00#]
[#计划=放学后要不要去便利店#]
[#记忆=她坐在我后桌，低着头翻书。#]
[#关系=穗穗:初次认识#]
[#心事=想问她又没问出口。#]
[#物件=校服|她的眼镜#]
[#伏笔=她说「为了找一个人」#]
[#选项A=下课回头搭话#]
[#选项B=放学等她一起走#]
[#选项C=装作没看见#]
[#选项D=去问同学她是谁#]
```

### 七、检查

- [ ] 值里没有 `# [ ]`
- [ ] 每轮全量
- [ ] 关系是文字档位
- [ ] 选项方向不同
- [ ] 每个键都能在界面上找到位置
- [ ] 键名和卡片读取的完全一致（大小写、中文写法）


---

# 5. 文风预设：按题材换

## 文风预设（按题材换）

> 文风规则不是万能套话。日常轻喜剧的禁令和仙侠、末世、悬疑完全不同。
> 用法：选一套，把「规则」改写成适合你那张卡的句子，塞进人设的【文风规范】模块。

---

### 通用：治 AI 腔（任何题材都加）

```
禁止句式：
· 「不是……而是……」——直接禁，不要用
· 「像……一样」「仿佛」「宛如」——整段最多用一个，且必须是日常事物（生活用品、自然物），不用"像被雷劈中"这种夸张比喻
· 「空气中弥漫着」「时间仿佛静止」「那一刻」「心中涌起」「嘴角勾起一抹弧度」
· 「一丝不易察觉的」「眼神深邃」「只见」「顿时」「不禁」「隐隐」
· 段尾总结腔：「这一刻，她明白了」「原来，一切都……」

写法：
· 长短句交替，连续三句长句必须切短
· 每段 3~6 句，对话段为主
· 情绪落身体：心跳、呼吸、手指、肩膀、语速——禁止直接写"他很伤心"
· 细节必须具体：便利店的热柜、自动贩卖机的哐当声、吉他弦的金属味
· 写动作不写情绪标签，写沉默不写心理分析
```

---

### 一、日常轻喜剧（校园、乐队、打工、合租）

```
基调：日常轻喜剧。环境每段一笔城市呼吸（街头艺人、海报、电车晚点、便利店），与时段天气吻合，不堆砌。
对话差异化：每个角色有固定语速和口头禅，波奇小声碎碎念、虹夏明快精准吐槽、凉短句电波、喜多元气连珠。
情感表达：用身体反应（肩膀放松、绞衣角、盯地板），禁止写"她感到幸福"。
推动方式：优先动作、停顿、眼神、对话，减少解释性旁白。
活人反应：被问话不全答——转移话题、答非所问、突然想起别的事。
场景节奏：日常像日常——有废话、有空档、有走神，不是每句都推动剧情。
禁止：散文式环境铺陈、题外独白、旁白抢戏、全员围着玩家转。
```

### 二、仙侠 / 古风

```
文风：传统仙侠，古风遣词，画面感强，张弛有度。
战斗：注重法术视觉冲击力，一招一式写清来路与去处，不写"大战三百回合"。
对话：称"前辈""道友""在下"，但不通篇文言——半文半白，读得懂为准。
景物：山、雾、松、钟声、剑光；一段最多两笔，不铺陈。
禁止：现代口语（"OK""搞定了"）、网络梗、系统面板式报数。
```

### 三、末世 / 生存

```
文风：冷、硬、短。环境先于人物——先写天、写废墟、写味道。
感官：嗅觉和听觉优先（铁锈味、风穿过断墙的哨音），视觉其次。
对话：短句，信息密度高，少形容词。
节奏：日常段落也要有"随时会出事"的底噪；不要连续两轮平安无事。
禁止：热血口号、救世主情结、无代价开挂。
```

### 四、悬疑 / 推理

```
文风：克制、精确。所有描写只写"看见的"，不写"推断的"。
线索：一条一轮，藏在动作和物件里，不点破。
对话：答非所问、停顿、转移话题是常态；关键信息用沉默交代。
禁止：上帝视角揭示动机、角色突然自白、"原来如此"式总结。
```

### 五、宫廷 / 宅斗

```
文风：含蓄、有礼数。称呼、位份、座次都是信息。
对话：话里有话，表面客气底下带刀；一句台词至少两层意思。
情绪：不写在脸上，写在手上（帕子、茶盏、袖口）。
禁止：现代口语、直白吵架、当面撕破脸（除非到高潮）。
```

### 六、青春治愈 / 回忆

```
文风：轻、慢、具体。用季节、衣服厚度、天什么时候黑来写时间。
情绪：留白。最高潮处不写满——写动作、写沉默、写窗外。
禁止：煽情排比、"我们终将长大"式升华、把悲剧写成浪漫。
```

### 七、赛博 / 科幻

```
文风：冷色调、高信息密度。术语可用但要克制，一段最多两个专有名词。
环境：霓虹、雨、广告牌、义体、数据流；写"旧"和"脏"，不写"炫"。
对话：省略主语、行业黑话、句子被通讯打断。
禁止：解释科技原理、说明书式旁白。
```

### 八、克苏鲁 / 恐怖

```
文风：不安感来自"不对劲"，不是来自血腥。
描写：先正常，再偏一格（多出来的一把椅子、不该在那儿的影子）。
认知：主角的描述可以自相矛盾，读者自己发现。
禁止：怪物详细外形、血浆描写、解释世界观设定。
```

### 九、战斗 / 热血

```
文风：短句、动词密集。节奏靠句子长短控制——快的时候一句话五个字。
战斗：写判断、写代价、写失误，不写"实力碾压"。
禁止：招式名堆砌、喊口号、无伤通关。
```

### 十、成人向（R18）

```
用词：直白具体，不回避、不含糊。器官用固定词，全文统一，不用"下面""那里"替代。
动作：一步一动，拆成微小环节，逐个写清接触、力度、反应。
声音：拟声词密集但不滥用，一句最多两个。
节奏：前戏、过程、余韵分明；余韵要写，不要一到高潮就切。
禁止：文艺化隐喻代替具体描写、跳过过程直接结果、把对方写成只发情的道具。
```

---

### 怎么改写成自己的

选一套后，按这张表改：

| 项 | 改成什么 |
|---|---|
| 基调 | 一句话，如"日常轻喜剧""冷硬末世" |
| 视角与长度 | 第一人称/第三人称；每轮 200~500 字 |
| 对话差异化 | 每个主要角色一句语速/口癖描述 |
| 情绪载体 | 身体反应还是动作还是环境 |
| 禁止清单 | 保留通用 AI 腔，再加该题材特有的（如仙侠禁现代词） |
| 每轮怎么写 | 开头给什么、中间推什么、结尾留什么 |

**不要照抄整段**——照抄的文风规则 AI 会当成模板腔，反而更假。改词、删句、加该卡特有的细节。


---

# 6. 技术落地与常见坑

## 技术落地与常见坑（MMD 新旧页）

> 平台细节（字段上限、DOM 类名、注入行为）截至 **2026-12** 验证。平台会更新，遇到对不上的以真机为准。

### 一、先分新旧页

| | 旧页（当前版） | 新页沙盒 |
|---|---|---|
| 标识 | `chatVersion` 缺省/0 | `chatVersion: 1` |
| 脚本来源 | 状态栏 token → 正则替换成 `<style>`/`<script>` | 规则同样注入，但有 sdk |
| 数据通道 | `[#键=值#]` → 隐藏 span → 自定义元素读 | 同左，或 sdk |
| DOM | `.chat .item .content.left`、`.chatMsgTextarea textarea` | `[data-chat]`、不同类名 |
| CSS | 常规 | 有 `!important` 与净化差异 |

**拿旧页经验写新页必爆**，反之亦然。动手前先确认是哪一代。

### 二、硬上限

| 字段 | 上限 |
|---|---|
| 单条 `replaceString` | 20000 字符（超了整次静默拒存） |
| `findRegex` | 1000 |
| 规则数 | **500**（2026-12 编辑页源码 `length>=500`；旧资料写的 130） |
| `scriptName` | 20 字 |
| statusbar | 200 字 |
| 角色描述 | 500 字 |
| beginning | 4000 字（官方写 10240 是错的） |
| personality | 10000 字 |
| 人设 + 100% 触发条目 | 15000 字符 |

### 三、常见坑（按出现频率）

### 1. 写了但没生效：卡片不出现 / 美化没上

现象：侧边栏脚本生效了，但状态卡不出现、美化没应用。
原因：注入依赖锚点（`<GC_UI>`）或状态栏里的 `<style>`，只要一处没被替换，整条链就断。
（不同平台/版本对消息正文的正则处理不一样，别假设它一定生效。）

解法：
- 美化用**脚本注入** `<style>`（`document.createElement('style')` + append 到 head），别放在状态栏 replacement 里
- 状态卡**自动挂载**：MutationObserver 监听聊天区，把卡 append 到最后一条 AI 消息末尾，不依赖锚点

### 2. 写进输入框发不出去

原因：直接 `textarea.value = text` 只改界面，没通知 React/Vue 的内部状态。

解法：原生 setter + 派发事件
```js
var proto = (el.tagName==='TEXTAREA') ? HTMLTextAreaElement.prototype : HTMLInputElement.prototype;
var d = Object.getOwnPropertyDescriptor(proto,'value');
d.set.call(el, text);
el.dispatchEvent(new InputEvent('input',{bubbles:true,inputType:'insertText',data:text}));
el.dispatchEvent(new Event('change',{bubbles:true}));
```

### 3. 取输入框取到了容器

`.chatMsgTextarea` 是**外层容器**，里面的 textarea 才是输入框。
```js
// 对
'.chatMsgTextarea textarea'
// 错
'.chatMsgTextarea'
```
取到 DIV 后 `value` 是 undefined，代码会静默失败。

### 4. 隐藏数据的 span 被自己清空

清理正文里的 `[#...#]` 时，别把 `.z-live-data` 里的隐藏数据也清掉：
```js
if (node.parentElement.className.indexOf('z-live-data') >= 0) return;
```

### 5. 卡片读到空数据

锚点在数据行之前时，自定义元素 `connectedCallback` 可能比数据 span 先执行。
解法：延迟 30ms 渲染，再补一次 420ms 后的重读。

### 6. 图片撑爆面板

平台常有 `img{width:100%}` 之类的全局样式。头像必须钉死：
```css
width:30px!important;height:30px!important;max-width:30px!important;max-height:30px!important;
flex:0 0 30px;object-fit:cover;object-position:center top;
```

### 7. 轮次算错

不要按 DOM 里的消息数量算（平台会插入系统消息、重发会复用节点）。
以 AI 输出的 `[#轮次=]` 为准，只在缺失时用位置兜底。

### 8. 世界书全是绿灯

`constant: false` 写成了默认值 → 全部变成关键词触发 → 固定传输只有一千多字。
蓝灯必须 `"constant": true` 且 `"key": "[]"`。

### 9. 绿灯光写了却没触发

蓝灯里没有点名绿灯的关键词。解法：蓝灯放一份名录。

### 10. `probability` 写成数字

必须是字符串 `"100.00"`，写 `100` 直接报错。

### 11. 卡片重复挂载

自动挂载前先查重：
```js
if (host.querySelector('gc-live-widget')) return;
```

### 12. 清理残渣把正文删了

`clean()` 的正则要限定在 `[#...#]` 内，别用宽泛的 `\[.*\]`。

### 四、验证方法

> 以下三项需要外部工具，**本 skill 不自带脚本**。没有工具就跳过，直接看第 4 条真机验证。

1. 若有校验脚本（如 `generating-role-card` 技能里的 `validate.mjs` / `validate-worldbook.mjs`）：
   跑一遍，目标 0 error（纯文本类 warn 可忽略）。
2. 若有 jsdom：模拟平台 DOM 跑一遍——卡片挂载、字段读取、点击写入、无报错。
3. **真机导入，只看三件事**：卡在不在、美化上没上、选项能不能写进输入框。这一条最准。

---

### 五、写卡时最容易踩的四个格式坑（真机验证）

### 1. 中文尖括号会被剥掉

平台会先剥 `<标签>` 再渲染。协议标记写成中文尖括号会整段消失：

```
✅ [#名=沈砚#]        ← 方括号
❌ <名=沈砚>          ← 会被当标签删掉
```

人设正文里的 `<世界观>…</世界观>` 是**给平台的章节标签**，可以写；
但**模型输出的数据行**必须用 `[#键=值#]`，两者别搞混。

### 2. 反引号里的 HTML 会变成页面文字

模板字符串、代码块用的 `` ` `` 在剥壳阶段会被占位保护、还原时不做解析，
症状是「源码直接印在页面上」。规则里写脚本时，反引号只用于模板字符串，别包 HTML。

### 3. 属性值里有 `]>` 会整条属性被删

```
❌ onclick="if(a[0]>1)"
✅ onclick="if(a[0] > 1)"     ← 比较运算符两侧留空格
```

### 4. 正则不能匹配空串

`/a*/` 这种会在每个字符位置插一次，瞬间炸掉输出预算（真机实测）。
写信标正则时用 `+` 不用 `*`。

---

### 六、世界书两个硬约束

- **条目标题 ≤ 20 字**（MMD 当前版超限 ERROR，沙盒 WARN）
- **新页沙盒的世界书必须独立交付**：根对象只留 `entries`，
  不能并进 6 键导入 JSON（顶层出现 `entries` 会判 ERROR）

---

### 七、参考来源

本文的技术结论整理自三个开源 skill，遇到冲突以这几个为准：

- `mmd-card-dev`（醉猫 / 黑洞猫雷达法）：三代平台分层、1100 行安全规则 v2.4
- `tavern-mmd`：源码逆向 + 真机探针、世界书工具链、platforms 文档
- `mmd-generating-role-card`：官方 authoring 四章 + persona-format + 校验脚本


---

# 7. 代码写法：三件套模板

## 代码写法（旧页三件套）

> 平台：MMD 当前版旧页。字段上限、DOM 类名截至 2026-12 验证。
> 这一章只给「够用、能抄」的模板；更深的边界以 `tavern-mmd` / `mmd-card-dev` 为准。

---

### 一、先记住：一张卡 = 状态栏 + 若干条正则

```
statusbar 里放 token   →   每条 token 对应一条正则   →   替换成 <style> / HTML / <script>
【美化】               →   findRegex: 【美化】         →   <style>…</style>
<GC_UI>                →   findRegex: <GC_UI>          →   <style>…</style><gc-live-widget></gc-live-widget>
<GC_SCRIPT>            →   findRegex: <GC_SCRIPT>      →   <script>…</script>
```

**关键点**

- `findRegex` 就是**字符串**。写 token 就直接写 `【美化】`；要正则才写成 `/.../gi` 形式
- token 必须出现在 `statusbar` 里，否则那条规则永远不触发
- 一条正则只能替换一个 token；一个组件通常拆成 3 条（样式 / 结构 / 脚本）
- `<GC_SCRIPT>` 会被平台抽出并**整卡只跑一次**，所以脚本要自己保证幂等

真实卡的 statusbar 长这样：

```
【美化】【美化1】【美化2】【地图】【地图1】【地图2】【指南】<GC_SCRIPT>【建设】【游玩一】
```

---

### 二、数据层正则（必须一字不差）

这条是所有卡的公共基础，作用是**把 `[#键=值#]` 藏起来**：

**findRegex**

```
/\[#([^=\[\]#]+)=([^\[\]#]+)#\](?:\s|<br\s*\/?>)*/gi
```

**replaceString**

```html
<span class="z-live-data" style="display:none">[#$1=$2#]</span>
```

拆开看：

| 片段 | 作用 |
|---|---|
| `\[#` | 匹配 `[#` 开头 |
| `([^=\[\]#]+)` | 捕获键名，排除 `=` `[` `]` `#` |
| `=` | 等号 |
| `([^\[\]#]+)` | 捕获键值，排除 `[` `]` `#` |
| `#\]` | `#]` 结尾 |
| `(?:\s\|<br\s*\/?>)*` | 吞掉行尾换行或 `<br>` |
| `gi` | 全局 + 忽略大小写 |

**为什么必须这么写**

- 值里一旦出现 `[` `]` `#`，正则断在半截，页面就会残留 `[#xx=xx#]`
- 用 `*` 而不是 `+` 会让空值也匹配，容易误吞相邻行；这条用 `+` 是对的
- 忘了 `(?:\s|<br>)*`，数据行之间的换行会留在气泡里，变成一大片空白

---

### 三、锚点规则（GC_UI）

**findRegex**：`<GC_UI>`

**replaceString**

```html
<style>
gc-live-widget{display:block;width:100%;margin:0;padding:0}
.content:has(gc-live-widget){height:auto!important;min-height:0!important;max-height:none!important}
</style>
<gc-live-widget></gc-live-widget>
```

那两行兜底 CSS 不是装饰：平台会把气泡高度锁死，不撑开的话卡片底部会被裁掉。
`:has()` 在部分内核不支持，可以再加一条兜底：

```css
.content{height:auto!important;max-height:none!important}
```

---

### 四、引擎骨架（GC_SCRIPT）

最小可跑版本，抄了就能用：

```html
<script>
if (!window.__MyCardDefined) {
  window.__MyCardDefined = true;

  const STYLE = `
.root{color:#c8c0b8;font-family:sans-serif;box-sizing:border-box;padding:4px}
.card{background:#2a2724;border:1px solid rgba(200,150,120,.4);border-radius:12px;padding:14px}
.sec{font-size:11px;color:#c89578;font-weight:bold;margin:8px 0 6px;
     border-bottom:1px solid rgba(200,150,120,.25);padding-bottom:4px}
.line{font-size:11px;line-height:1.7}
.bar{height:7px;background:rgba(200,150,120,.15);border-radius:3px;overflow:hidden}
.fill{height:100%;background:linear-gradient(90deg,#5a4035,#c89578)}
.opts{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px}
.opt{padding:9px 6px;background:rgba(200,150,120,.08);
     border:1px solid rgba(200,150,120,.3);border-radius:10px;
     font-size:10px;color:#c8c0b8;cursor:pointer;text-align:center}
`;

  // 写进输入框（旧页：.chatMsgTextarea 里的 textarea）
  function getComposer() {
    return document.querySelector('.chatMsgTextarea textarea')
        || document.querySelector('.chat-input-scope textarea')
        || document.querySelector('textarea');
  }

  function appendToInput(text) {
    const el = getComposer();
    if (!el) return;
    const proto = el.tagName === 'TEXTAREA'
      ? HTMLTextAreaElement.prototype
      : HTMLInputElement.prototype;
    const setter = Object.getOwnPropertyDescriptor(proto, 'value').set;
    const old = String(el.value || '');
    setter.call(el, old.trim() ? old.replace(/\s+$/, '') + '\n' + text : text);
    el.dispatchEvent(new Event('input', { bubbles: true }));
    el.dispatchEvent(new Event('change', { bubbles: true }));
  }

  class MyCard extends HTMLElement {
    constructor() {
      super();
      this.attachShadow({ mode: 'open' });
    }

    connectedCallback() {
      if (this.rendered) return;      // 幂等：预览会重跑整卡
      this.rendered = true;
      const kv = this.extract();
      this.render(kv);
      this.clean();
    }

    // 1. 取数据
    extract() {
      const kv = {};
      const re = /\[#([^=\[\]#]+)=([^\[\]#]+)#\]/g;
      const box = this.closest('.item,.content,uni-view.content') || this.parentElement;
      if (!box) return kv;
      box.querySelectorAll('.z-live-data').forEach(n => {
        re.lastIndex = 0;
        const m = re.exec(n.textContent || '');
        if (m) kv[m[1].trim()] = m[2].trim();
      });
      // 兜底：span 被清空时从容器文本里捞
      if (!Object.keys(kv).length) {
        const t = box.innerText || box.textContent || '';
        let m2;
        re.lastIndex = 0;
        while ((m2 = re.exec(t))) kv[m2[1].trim()] = m2[2].trim();
        re.lastIndex = 0;
      }
      return kv;
    }

    // 2. 渲染
    render(kv) {
      const sr = this.shadowRoot;
      sr.innerHTML = '';
      const s = document.createElement('style');
      s.textContent = STYLE;
      sr.appendChild(s);

      const mk = (tag, cls, text) => {
        const e = document.createElement(tag);
        if (cls) e.className = cls;
        if (text != null) e.textContent = text;   // 数据一律 textContent
        return e;
      };

      const root = mk('div', 'root');
      const card = mk('div', 'card');

      if (kv['名']) {
        const h = mk('div', 'sec', kv['名']);
        if (kv['身份']) h.appendChild(mk('span', 'line', '　' + kv['身份']));
        card.appendChild(h);
      }

      // 进度条
      if (kv['炁'] !== undefined && kv['炁'] !== '') {
        const v = Math.max(0, Math.min(100, parseInt(kv['炁'], 10) || 0));
        card.appendChild(mk('div', 'line', '炁 ' + v + '/100'));
        const bar = mk('div', 'bar');
        const fill = mk('div', 'fill');
        fill.style.width = v + '%';
        bar.appendChild(fill);
        card.appendChild(bar);
      }

      // 竖线分隔的标签组
      if (kv['物']) {
        const wrap = mk('div', 'line');
        String(kv['物']).split('|').forEach(t => {
          t = t.trim();
          if (t) wrap.appendChild(mk('span', 'line', '「' + t + '」'));
        });
        card.appendChild(wrap);
      }

      // 选项：竖线前是按钮文字，竖线后是写进输入框的内容
      const opts = [];
      for (let i = 1; i <= 4; i++) {
        if (kv['选项' + String.fromCharCode(64 + i)]) opts.push(kv['选项' + String.fromCharCode(64 + i)]);
      }
      if (opts.length) {
        const grid = mk('div', 'opts');
        opts.forEach(o => {
          const parts = String(o).split('|');
          const label = (parts[0] || o).trim();
          const send = (parts[1] || o).trim();
          const b = mk('button', 'opt', label);
          b.onclick = ev => {
            ev.stopPropagation();
            appendToInput(send);
          };
          grid.appendChild(b);
        });
        card.appendChild(grid);
      }

      root.appendChild(card);
      sr.appendChild(root);

      window.__MyCardData = kv;   // 给侧边栏/其它规则读
    }

    // 3. 清残留
    clean() {
      const box = this.closest('.item,.content,uni-view.content') || this.parentElement;
      if (!box) return;
      const w = document.createTreeWalker(box, NodeFilter.SHOW_TEXT);
      const ns = [];
      while (w.nextNode()) ns.push(w.currentNode);
      ns.forEach(n => {
        if (!n.textContent) return;
        const p = n.parentElement;
        if (p && String(p.className).indexOf('z-live-data') >= 0) return;  // 别把数据擦掉
        if (/\[#[^\]]+#\]/.test(n.textContent)) {
          n.textContent = n.textContent.replace(/\[#[^\]]+#\]/g, '');
        }
      });
    }
  }

  customElements.define('my-card', MyCard);
}
</script>
```

---

### 五、写进输入框（最容易错的一步）

旧页的输入框是 **`.chatMsgTextarea` 里的 textarea**，`value=` 直接赋值发不出去。
上面骨架里已经有 `getComposer` / `appendToInput`，这里单独拆开讲清楚：

```js
function getComposer() {
  return document.querySelector('.chatMsgTextarea textarea')
      || document.querySelector('.chat-input-scope textarea')
      || document.querySelector('textarea');
}

function appendToInput(text) {
  const el = getComposer();
  if (!el) return;
  const proto = el.tagName === 'TEXTAREA'
    ? HTMLTextAreaElement.prototype
    : HTMLInputElement.prototype;
  const setter = Object.getOwnPropertyDescriptor(proto, 'value').set;
  const old = String(el.value || '');
  setter.call(el, old.trim() ? old.replace(/\s+$/, '') + '\n' + text : text);
  el.dispatchEvent(new Event('input', { bubbles: true }));   // 让框架同步
  el.dispatchEvent(new Event('change', { bubbles: true }));
}
```

三点：

1. **取到容器就废了**：`.chatMsgTextarea` 本身是 DIV，`value` 是 undefined
2. **必须派发 `input` 事件**，否则界面显示了、框架状态没变，点发送还是空的
3. 用原生 setter 而不是 `el.value =`，才能绕过受控组件

---

### 六、侧边栏 / 悬浮按钮

固定定位 + 竖排文字 + 滑出面板，这是所有侧栏的通用结构：

```css
.sb-trigger{
  position:fixed; right:0; top:38%; z-index:99999;   /* 旧页用 99999 没问题 */
  writing-mode:vertical-rl; letter-spacing:2px;
  padding:10px 6px; background:#5a4035; color:#d4a878;
  border-radius:6px 0 0 6px; cursor:pointer; font-size:12px;
}
.sb-panel{
  position:fixed; right:0; top:38%; z-index:99998;
  width:230px; max-height:70vh; overflow-y:auto;
  transform:translateX(105%); transition:transform .28s ease;
  background:rgba(30,28,26,.97); border-radius:8px 0 0 8px; padding:12px;
}
.sb-panel.open{ transform:translateX(0); }
```

```js
document.querySelector('.sb-trigger').onclick = function (e) {
  e.stopPropagation();
  document.querySelector('.sb-panel').classList.toggle('open');
};
```

- 面板和按钮 **z-index 差 1**，避免面板盖住按钮
- 竖排用 `writing-mode:vertical-rl`，不要去算 transform
- 点击事件一律 `stopPropagation()`，不然会冒泡到聊天气泡触发别的行为

---

### 七、全局美化

改的是这几个选择器（平台没有 `data-chat` 时就用它们）：

| 目标 | 选择器 |
|---|---|
| 页面背景 | `.chat` |
| AI 气泡 | `.chat .item .touch-scope .content.left` |
| 用户气泡 | `.chat .item .touch-scope .content.right` |
| 底部栏 | `.chat-bottom` |
| 输入框外壳 | `.chat-input-scope` |
| 发送按钮 | `.chat-bottom button` |

```css
.chat{ background:#1f1a14 !important; }
.content.left{
  background:linear-gradient(180deg,#2a2724,#221f1d) !important;
  color:#c8c0b8 !important;
  border:1px solid rgba(200,150,120,.35) !important;
  border-radius:12px !important;
}
.chat-bottom{ background:rgba(24,21,18,.98) !important; }
```

**规则**

- **颜色、背景、边框、圆角、阴影全部加 `!important`**；布局和尺寸尽量不加
- 用 CSS 变量集中管理配色，换肤只改一处：
  ```css
  :root{ --ink:#c8c0b8; --paper:#2a2724; --gold:#c89578; }
  ```
- 一个组件一条 `<style>` 规则，别把十几种美化塞进同一条（会顶到 20000 上限）

---

### 八、正则 JSON 的结构

导入文件只有这几个键：

```json
{
  "pageDepth": 2,
  "statusbar": "【美化】<GC_SCRIPT>",
  "beginning": "开场白",
  "personality": "人设",
  "regex_scripts": [
    {
      "id": 1,
      "scriptName": "美化",
      "findRegex": "【美化】",
      "replaceString": "<style>…</style>"
    }
  ]
}
```

**硬上限**

| 项 | 上限 | 超了会怎样 |
|---|---|---|
| `replaceString` | 20000 字符 | 编辑器静默拒存 |
| `findRegex` | 1000 字符 | —— |
| 规则数 | 500 条（2026-12 实测；旧 130） | —— |
| `scriptName` | 20 字 | —— |
| `statusbar` | 200 字 | —— |
| `beginning` | 4000 字 | —— |
| `personality` | 10000 字 | —— |

**拆分原则**：一条替换超过 18000 就拆成两条，用不同 token（`【美化】` / `【美化1】`）。

---

### 九、常见 BUG 对照

| 现象 | 原因 | 修法 |
|---|---|---|
| 卡片完全不出现 | AI 没输出 `<GC_UI>`，或 token 不在 statusbar | 查 AI 输出 + 查 statusbar |
| 数据全是空 | 数据层正则没匹配 | 检查 `[#键=值#]` 是否紧贴、值里有没有 `[]#` |
| 页面残留 `[#xx=xx#]` | 同上 | 同上 |
| 卡片被裁一半 | 少了气泡高度兜底 CSS | 加 `.content:has(gc-live-widget)` 那段 |
| 点选项输入框没反应 | 直接用 `value=` 赋值 | 用原生 setter + `input` 事件 |
| 刷新后组件重复 | 没有幂等哨兵 | `if(!window.__X){window.__X=1;…}` |
| 预览时出现两个卡 | 没判 `this.rendered` | `connectedCallback` 开头 return |
| 头像撑满面板 | 平台全局 `img{width:100%}` | `width:30px!important` 等 |
| 侧栏点一下就没 | 事件冒泡到气泡 | `ev.stopPropagation()` |
| 台面文字变源码 | 反引号里放了 HTML | 反引号只包 CSS 字符串 |

---

### 十、自检清单

- [ ] 每个 token 都在 statusbar 里，且都有对应规则
- [ ] 数据层正则与第二节一字不差
- [ ] `<GC_UI>` 那条带气泡高度兜底
- [ ] 脚本有 `window.__X` 幂等哨兵
- [ ] `connectedCallback` 有 `this.rendered` 判断
- [ ] 数据只用 `textContent`，不用 `innerHTML`
- [ ] 输入框走原生 setter + `input` 事件
- [ ] 所有可点元素 `stopPropagation()`
- [ ] 单条 replaceString < 18000
- [ ] 规则总数 < 130
- [ ] 清理残留时跳过 `.z-live-data`


---

# 8. 送审清单：平台三条退回标准

## 送审清单（按平台退回标准整理）

> 来源：平台审核通知原文（MMD 角色卡审核）。跟着本 skill 写，基本只会撞这三类。
> 每条都给了「审核怎么判」和「怎么改」，提交前逐条对。

---

### 一、有效设定字数不足 3000

**审核原文**

> 有效设定字数不足：实际有效设定少于 3000 字，需补充实质性内容。
> 世界观及背景设定过于简略：缺少具体的场景、地图区域、势力组织、社会背景、规则机制等内容，难以支撑角色互动与剧情发展。
> 角色人设过于简略：缺少对角色性格、经历、行为动机、人物关系及互动逻辑的具体设定。
> **注意：排版美化、状态栏、叙述规则、破甲、输出模板、示例、特化机制等辅助模块不计入有效设定字数。**

**怎么判**

数一数「真正描写世界和角色」的字数，**不含**：

- 美化 / 样式 / 状态栏协议
- 叙述规则、「禁止 OOC」这类行为准则
- 破甲句、输出模板、示例
- 特化机制（数值系统、战斗规则）

**怎么改**

按审核给的清单补，每条都要具体：

| 项 | 补什么 |
|---|---|
| 外貌 / 穿着 | 体型、面部特征、常见装扮风格 |
| 性格特征 | 核心性格、情绪倾向、应激反应 |
| 行为模式 | 说话方式、肢体习惯、处事风格 |
| 日常习惯 | 作息、爱好、忌讳 |
| 亲密 / 性设定 | 态度、边界、偏好倾向（成人向卡） |
| 互动关系 | 与主角/其他角色的关系定位、相处模式、情感逻辑 |

世界观侧补：具体场景、地图区域、势力组织、社会背景、规则机制。

**经验值**：单角色日常卡，人设正文 3000~4000 字比较稳；多角色卡每多一个核心角色加 1500 左右。这些字数最好放蓝灯（算有效设定），别堆在协议里。

---

### 二、长段连续叙述 / 小说化表达

**审核原文**

> 当前设定 / 世界书中部分内容存在连续叙述、信息混杂或小说化表达的问题，需要进一步整理。
> **注意小说化整改并非需要你减少字数描述。**

重点检查四种情况：

1. 大量内容以连续自然段展开，需要从整段文字中自行提取具体设定；
2. 一个段落中混合了多种不同信息（背景经历、性格、关系、能力、行为逻辑、世界规则等）；
3. 使用较多环境描写、动作描写、心理描写、过程描写或故事复述来间接表达设定；
4. **虽然已经换行或拆成多个短段，但每段仍属于连续叙述，没有进一步整理成独立设定。**

第 4 条是最容易漏的：换了行不等于拆开了，只要一段里还在讲「事情怎么发生」，就还是叙述。

**审核给的修改建议**

- 按类型整理：基本信息 / 外貌 / 性格 / 背景经历 / 人物关系 / 能力 / 行为逻辑 / 世界观 / 历史 / 社会规则 / 特殊机制
- 同一模块内部继续分点，**每条尽量只表达一类明确的信息**
- 剧情和背景可以保留，但改成**简洁的事件概述**，不要完整小说故事段落展开
- 不要求表格、不要求固定模板，重点是不同类型能清楚区分、直接读取

**改法对照**

❌ 小说式（一段混了性格+经历+关系）
```
她从小生活在严格的家庭里，父母对她要求很高，她从来没有体会过真正的自由，
这让她养成了把自己锁起来的习惯，也让她在面对关心时总是先退一步。
```

✅ 拆成三条，每条一类信息
```
性格：不主动开口，被搭话先低头。
经历：父母管得严，成绩不能掉出前三，交朋友要经过审核。
行为逻辑：被关心时先退一步，过几秒才回应。
```

---

### 三、缺少成年声明

**审核原文**

> 凡出现外貌看似、看上去、外表年龄等未满 18 岁的年龄描述，均须在标题或简介明确标注：**所有角色均已成年**。

**怎么改**

- 在**标题或简介**里写「所有角色均已成年」，不是写在人设里
- 只要卡里出现「高中生」「学生」「少女」「看起来十六七岁」这类描述，就必须加
- 人设里也交代一句更稳：「本卡所有角色均为成年人」

---

### 四、提交前逐条过

- [ ] 有效设定（不含美化/协议/规则/示例）≥ 3000 字
- [ ] 世界观有具体场景、区域、势力、社会背景、规则机制
- [ ] 角色有外貌、性格、行为模式、日常习惯、关系逻辑
- [ ] 没有连续叙述段落，每条只讲一类信息
- [ ] 剧情是事件概述，不是小说段落
- [ ] 有「所有角色均已成年」标注（标题或简介）
- [ ] 没有 `#` `*` `-` `>` 等 Markdown 符号
- [ ] 人设里没有和世界书重复的设定


---

# 9. 源码级事实（2026-12-14）

## 魅魔岛（MMD）源码级事实 · 2026-12-14

> 来源：`sexyai.ai` 线上产物（99 个 chunk，10MB）+ 沙箱分站 `c{roleId}.sbx.sexyai.ai`。
> 本文件为亲自扒的源码事实，不是转述。

### 1. 域名与分站

| 域名 | 用途 | 状态 |
|---|---|---|
| `sexyai.ai` / `www.sexyai.ai` | 主站（uni-app 壳） | 可访问 |
| `sexyai.top` | 旧域名 | DNS 已挂 |
| `meimoai3.com` | 永久地址发布页 | 可访问 |
| `meimoai14.com` | 备用（移动用户推荐） | 发布页列出 |
| `meimoai15.com` | 免翻 | 发布页列出 |
| `admin.aitchat.org` | 管理后台 | 可访问 |
| `h5.aitchat.org` | H5 分站 | 当前打不开 |
| `c{roleId}.sbx.sexyai.ai` | **沙箱分站**（每个角色一个源） | 可访问 |
| `c{roleId}.sbx.aitchat.org` | 旧沙箱子域 | 打不开 |

沙箱地址模板（`main.js` 的 `Ej()` 函数）：
```js
function Ej({protocol, hostname}){
  // 本地 localhost/127.0.0.1 → 本地沙箱
  // 否则 → protocol + "//c{roleId}.sbx." + topDomain
}
```
即线上 `https://c{roleId}.sbx.sexyai.ai/`。

### 2. 沙箱 iframe（源码 `pages-chat-host.CJo7U3Bp.js`）

```html
<iframe id="sbx" class="chat-iframe"
  sandbox="allow-scripts allow-same-origin allow-forms allow-modals
           allow-downloads allow-popups allow-popups-to-escape-sandbox"
  allow="clipboard-read"
  referrerpolicy="no-referrer"
  frameborder="0">
```

**与绮梦社沙箱的差别**：MMD 给了 `allow-same-origin`、`allow-popups`、`allow-popups-to-escape-sandbox`，还给了 `clipboard-read`。→ 沙箱里能读剪贴板、能弹窗。

### 3. 沙箱壳 CSP（`c{id}.sbx.sexyai.ai/` 的 meta，原文）

```
script-src 'self' 'unsafe-inline' 'unsafe-eval' https:;
style-src 'self' 'unsafe-inline';
img-src 'self' data: blob: https:;
media-src 'self' data: blob: https:;
font-src 'self' data: https:;
worker-src 'self';
frame-src 'none';
form-action 'none';
base-uri 'none';
object-src 'none';
```

- `frame-src 'none'` → **沙箱里不能嵌 iframe**。
- `worker-src 'self'` → 不能起 blob worker。
- `connect-src` 不写在 meta 里（注释说：meta 写了会和响应头取交集，掐掉按 Host 推的 r2.）。
- `script-src` 放行 `https:` 外链。

### 4. SDK 实现（`mmd-sbx.js` 里的 `globalThis.sdk`）

**文档没写的**（`pages-docs-ChatVersionGuide` 只列了 30 来个）：
- `sdk.loadScript(url, {timeoutMs})` — 动态加载外链脚本
- `sdk.loadScripts([url...], {timeoutMs})` — 批量加载
- `sdk.whenReady()` — 返回 Promise（等 SDK 就绪）
- `sdk.debug.log(...)` — 写调试面板
- `sdk.version` — `'1'`

**完整成员**：

```js
sdk.input      get / set / add / insert / clear / focus / blur / getCursor / setCursor
sdk.composer   show / hide / visible
sdk.message    send / edit
sdk.cache      get / set / remove
sdk.save       get / set / remove / keys
sdk.stage      open(kind) / close / el / visible
sdk.chrome     favorite / share / comments / back
sdk.role       get() → {name, avatarUrl}
sdk.user       get() → {nickname, avatarUrl}
sdk.on(name, fn)
sdk.loadScript / loadScripts
sdk.whenReady()
sdk.debug.log
sdk.version
```

**事件（源码 `cg(...)` 调用名）**：
`ready`、`message:new`、`message:done`、`message:stream`、`message:mount`、`message:unmount`、`input:change`、`conversation:switch`、`theme:change`、`back`、`stage:close`、`dispose`、**`script:error`**（文档没列）。

**错误码（源码出现）**：`INVALID_ARGS`、`HOST_DENIED`、`NOT_SUPPORTED`、`BUSY`、`UNAUTHORIZED`、`RATE_LIMITED`、`NETWORK`、`HO…`（存档未预载）。

**限频**：`message.send` / `message.edit` 有令牌桶（`RATE_LIMITED`）。

### 5. 硬上限（源码常量，`create.CZTB0d2d.js`）

| 字段 | 上限 | 出处 |
|---|---|---|
| 第一句话 `beginning` | **4000** | `wordCountTotal1:4e3` |
| 消息示例 `example` | **1000** | `wordCountTotal2:1e3` |
| 角色人设 `personality` | **10000** | `wordCountTotal3:1e4` |
| 功能栏 `statusbar` | **200** | `wordCountTotal4:200` |
| 角色描述 | **500 字** | `roleDesc.length>500` |
| 正则规则条数 | **500** | `regex.list.length>=500` |
| 正则名称 | **20** | `wordCount1>20` |
| 正则匹配式 | **1000** | `wordCount2>1e3` |
| 正则替换内容 | **20000** | `wordCount3>2e4` |
| 世界书条目标题 | **20 字** | 提示文案 |
| 世界书 Token 总预算 | **15000** | 提示文案 |

**注意**：旧资料写的「130 条正则」在当前编辑页已改成 **500**。

### 6. 导入 / 导出格式（源码 `validateRegexImportFormat` / `exportRegex`）

**导入校验（必填）**：
```js
// 顶层 4 键
["pageDepth", "beginning", "statusbar", "regex_scripts"]
// 每条规则 4 键
["id", "replaceString", "scriptName", "findRegex"]
```

**导入逻辑（`importRegex`）**：
```js
pageDepth = d.pageDepth === 1 ? 1 : 2;
chatVersion = (d.chatVersion != null && !(roleId > 0))
                ? (Number(d.chatVersion) >= 1 ? 1 : 0)
                : ...;
beginning = d.beginning;
statusbar = d.statusbar;
regex_scripts → parseRegexByPng
```
- 只接受 `.json` 文件。
- `chatVersion` 可选：在新建卡（roleId ≤ 0）导入时才生效——写 `1` 即新页/沙箱。

**导出格式（`exportRegex`）**：
```js
{
  pageDepth: 1 | 2,
  statusbar: "...",
  beginning: "...",
  regex_scripts: [{ id:-1, replaceString, scriptName, findRegex }]
}
```
**导出不含 chatVersion**。

### 7. 沙箱加载流程

```
pages-chat-host.CJo7U3Bp.js
  → <iframe id="sbx" sandbox="...allow-same-origin allow-popups...">
  → Ee({ iframe, roleId, sandboxOrigin: template.replace("{roleId}", roleId),
         userScope, theme, 回调一堆（openRecharge/openConversations/...） })
  → 宿主 ↔ 沙箱 postMessage 桥接
  → 沙箱壳里 globalThis.sdk = {...}; 卡片脚本用 sdk.*
```

### 8. 沙箱壳的 HTML 净化配置（DOMPurify，`mmd-sbx.js`）

源码里的 `th` 对象：

```js
ALLOWED_TAGS: [
  p,b,a,div,span,h1-h6,ul,li,ol,strong,em,br,img,pre,font,i,
  button,table,th,tr,td,input,textarea,label,select,option,
  video,script,user,summary,details,code,blockquote,hr,del,
  thead,tbody,s,
  svg,g,path,circle,ellipse,rect,line,polyline,polygon,text,tspan,
  defs,use,linearGradient,radialGradient,stop,clipPath,title
]
ALLOWED_ATTR: [
  href,src,alt,title,class,style,id,width,height,target,rel,
  colspan,rowspan,align,color,type,value,placeholder,checked,
  disabled,readonly,controls,poster,loop,muted,preload,open,
  datetime,lang,viewBox,xmlns,fill,stroke,stroke-width,
  stroke-linecap,stroke-linejoin,d,cx,cy,r,rx,ry,x,y,x1,y1,x2,y2,
  points,transform,offset,stop-color,stop-opacity,opacity,
  gradientUnits,clip-path,text-anchor,font-size,font-family
]
ALLOW_DATA_ATTR: false        // ← 自己写的 data-* 会被删
ALLOW_ARIA_ATTR: false
ALLOW_UNKNOWN_PROTOCOLS: false
FORBID_TAGS: [style, iframe, object, embed, link, meta, base, form]
KEEP_CONTENT: true
FORCE_BODY: true
```

要点：
- `data-*` 全部会被删（`ALLOW_DATA_ATTR:false`）→ 用 class / id。
- `<style>` / `<iframe>` / `<form>` 等不在白名单。
- `script` 在白名单里（但会被单独抽出来执行，不直接跑在消息节点里）。
- SVG 标签和属性单独放开一批（配色/绘图可用）。

### 9. 宿主 ↔ 沙箱的桥接配置（`sandbox-security-config`）

- API 路径白名单（部分）：`/api/message2/history`、`/api/message/history/page/any`、`/api/message/regenerate`、`/api/message2/regenerate`、`/api/message/edit`、`/api/chat2/completions/stream`、`/api/role/regexp/list`、`/api/regexp/list`、`/api/instruction/list`、`/api/user/info`、`/api/user/global/info`、`/api/user/model/usage/log/record`、`/api/summary/anchor/delete` 等。
- 消息类型：`IFRAME_READY`、`STREAM_REQUEST`、`DOWNLOAD_FILE`、`TOGGLE_ANDROID_KEYBOARD_FIX` 等。
- storage key 白名单（几十个前缀/精确名）。
- 禁止透传：`cookie`、`set-cookie` 等。

### 10. 平台主题变量（`--chat-*`）

- `--chat-modal-bg` `--chat-modal-surface` `--chat-modal-text` `--chat-modal-muted` `--chat-modal-accent` `--chat-modal-input-bg` `--chat-modal-input-text` `--chat-modal-cancel-bg` `--chat-modal-btn-bg` `--chat-modal-btn-border`
- 文档里还有：`--chat-bg` `--chat-text` `--chat-accent` `--chat-bubble-ai-bg` `--chat-bubble-user-bg` `--chat-bubble-text` `--chat-composer-*` `--chat-input-*` `--chat-shortcut-*`

### 11. 真机探测（2026-12-14 用户实测，新页 + 旧页）

### 新页（沙箱）· `c320285.sbx.sexyai.ai`
```
UA: Chrome/158 Android, 视口 394x734
节点 116 | script 1 | iframe 0 | sdk: object
sdk keys: input, composer, message, cache, save, stage, chrome, role, user,
          on, loadScript, loadScripts, whenReady, debug, version
sdk.version: 1
role.get(): {"name":"万里方程","avatarUrl":"https://r2.sexyai.ai/..."}
user.get(): {"nickname":"黑白琴键","avatarUrl":"..."}
```
`data-chat` 实测：
```
root, header, header-back, header-title, header-actions, messages, list,
list-spacer×2, message-frame, author-stage, composer, shortcut,
instruction-bar, instruction-back, instruction-chip×31, assistant,
input, model-chip, send, author-css
```
`data-slot` 实测：`header-extra, left, right, toolbar`
关键节点：`.item 0` / `.mes_text 0` / `[data-chat="message"] 0`（没发消息时）/ `textarea 1` / `[data-chat="input"] 1` / `[data-chat="send"] 1` / `.lt-send 0`

### 旧页 · `www.sexyai.ai/#/pages/chat/...`
```
节点 1097 | script 8 | iframe 1 | sdk: undefined
data-chat 统计: 空
```
class 频次（前 25 实测）：
```
u-popup ×39, u-popup__trigger ×39, instruction-chip ×31,
vditor-tooltipped ×28, vditor-toolbar__item ×25, vditor-reset ×4,
option-item ×8, shortcut-btn ×6, sb-icon ×6, sb-text ×6,
header-meun ×4, btn-icon ×4, icon-box ×4
```
data-* 实测：`data-type ×46, data-value ×14, data-key ×8, data-tag ×6, data-mode ×3, data-page ×1`（其余是 Vue 的 `data-v-*`）
关键节点：`.item 3` / `.mes_text 0` / `textarea 2` / `.chatMsgTextarea 2` / `.lt-send 0`
→ **旧页也改版了，`.mes_text` 不再存在；消息容器仍是 `.item`，渲染用 vditor。**

### 两代对照（实测）
| 项 | 新页（沙箱） | 旧页 |
|---|---|---|
| 源 | `c{roleId}.sbx.sexyai.ai` | `www.sexyai.ai` |
| SDK | ✅ `window.sdk` | ❌ undefined |
| 选择器体系 | `[data-chat]` / `[data-slot]` | 普通 class（`.item` 等） |
| 消息 | `[data-chat="message-frame"]` + assistant | `.item` |
| 输入 | `[data-chat="input"]` | `.chatMsgTextarea` / `textarea` |
| 发送 | `[data-chat="send"]` | 待细查 |
| 渲染 | 未知 | vditor-reset |
| 节点量 | 116 | 1097 |

### 12. 真机 DOM 结构（2026-12-14 第二轮实测）

### 新页（沙箱，有 sdk）

```
[data-chat="root"] (div)
 ├─ header[data-chat="header"]
 │    header-back / header-title(img+span名) / header-actions(4 button)
 │    + [data-slot="header-extra"]
 ├─ main[data-chat="messages"]
 │    └─ div[data-chat="list"]
 │         ├─ div > div "角色名"
 │         ├─ div[data-chat="list-spacer"]
 │         ├─ div[data-chat="message-frame"]
 │         │    └─ article[data-chat="message"][data-from="ai"][data-state="done"]
 │         │         ├─ div[data-chat="message-avatar"]
 │         │         ├─ div[data-chat="message-name"]
 │         │         ├─ div[data-chat="message-body"]  ← 卡片 HTML 在这
 │         │         └─ time[data-chat=…]
 │         ├─ div[data-chat="list-spacer"]
 │         ├─ div[data-slot="left"] / div[data-slot="right"]
 │         └─ div[data-chat="author-stage"][data-stage="closed"]
 ├─ footer[data-chat="composer"]
 │    ├─ div[data-slot="toolbar"]
 │    ├─ div.composer-shortcut-wrap > div[data-chat="shortcut"]（6 个 button）
 │    │    + div.hidden[data-chat="instruction-bar"] > instruction-back + instruction-scroll > instruction-chip ×31
 │    ├─ div.composer-row
 │    │    ├─ div.assistant-anchor > button[data-chat="assistant"][data-action="assistant"]
 │    │    ├─ div.composer-field
 │    │    │    ├─ textarea[data-chat="input"]  placeholder="快来聊天吧~" maxlength="2000"
 │    │    │    ├─ button[data-chat="model-chip"]
 │    │    │    └─ button[data-chat="send"]   ← 初始带 disabled
 │    │    └─ button > img
```

关键点：
- `[data-chat="message"]` 是 `<article>`，属性 `data-from="ai"|user`、`data-state="done"|streaming`；消息体在 `[data-chat="message-body"]`。
- **`textarea[data-chat="input"]` 的 `maxlength="2000"`**。
- `[data-chat="send"]` 初始 `disabled=""`。
- `[data-chat="author-css"]` 在 `<head>` 里。
- `[data-chat="shortcut"]` 的 6 个按钮：模型设置 / 对话设置 / 选择指令 / 总结剧情 / 新的聊天 / 用户人设。
- 顶部 `header-extra`，底部 `left` / `right` / `toolbar` 是给卡片留的 slot。

### 旧页（无 sdk）

**消息**：
```
uni-view.item.Ai.avatar-body
  uni-view.touch-scope
    uni-view.content.left
      文本（直接是文本节点！）
```
→ 旧页**没有 `.mes_text`**；消息文本直接是 `.content.left`（`.item.Ai` 下）。

**输入区**：
```
uni-view#chat-input-scope.chat-input-scope.has-toolbar
  ├─ uni-image.btn-icon.chat-send-proxy     ← 发送键
  ├─ uni-textarea.chatMsgTextarea
  ├─ uni-view.chat-input-collapsed-row
  │    └─ uni-view.chat-input-collapsed-display
  ├─ uni-view.chat-input-bottom-row
  └─ uni-view.more-options-scope > uni-image.btn-icon
```

**shortcut-btn 文本**：模型设置 / 对话设置 / 选择指令 / 总结剧情 / 新的聊天 / 用户人设

**option-item 文本**：复制 / 删除 / 回溯 / 开启新的故事 / 简转繁 / 繁转简 / 去除异常符号 / 去除异常文字

**iframe**：只有 1 个，`<iframe id="vditorExportIframe" style="width:100%;height:0;border:0">`（vditor 导出用，不是聊天）

**注意**：旧页是 **uni-app 的 `<uni-view>` / `<uni-image>` 自定义标签**，不是普通 `div`。选择器要用 `.item` / `.content.left` / `.chatMsgTextarea` 这些 class，不要用 `div` 打头。

### 13. 世界书 / 总结 / 规则执行（API 层）

### 世界书
```
/api/role/lorebooks/info
/api/role/lorebooks/entry/batch/save
```
- 世界书内容随角色走，挂在角色上（`/api/role/...`）。
- 世界书条目批量保存端点存在；客户端没有 worldbook 字段解析，注入逻辑在服务端（**未证实**，属于推测）。

### 总结（summary）· 10 个端点
```
/api/summary/execute              /api/summary/status
/api/summary/panel                /api/summary/settings/save
/api/summary/anchor/save          /api/summary/anchor/delete
/api/summary/content/edit         /api/summary/content/restore
/api/message/summary/switch       /api/message2/summary/switch
```
字段：`summaryModelId`、`summaryPrompt`、`summaryChars`、`introSummary`、`summaryState`、`summaryAnchorSaveReq`、`summaryAnchorDeleteReq`、`summaryContentEditReq`、`summaryContentRestoreReq`、`summarySettingsSaveReq`、`summaryPanelReq`、`summaryExecuteReq`、`summaryStatusReq`。

### 会话 / 存档
```
/api/conv/extra/info   /api/conv/extra/copy   /api/conv/profile/info
/api/role/conversation/kv/remove   /api/conversation2/list   /api/conversation2/edit
```

### 流式
```
/api/chat2/completions/stream     （新页）
/api/chat/completions             （旧接口）
/api/message/history/page/any     /api/message2/history
/api/message/regenerate           /api/message2/regenerate
/api/message/edit                 /api/message2/edit
```

### 规则执行位置（2026-12-15 更正）
- 客户端 chunk 里**没有** `findRegex` / `regex_scripts` 的运行时代码（只在编辑器 `create.CZTB0d2d.js` 里出现过）。
- ~~结论：正则替换由服务端在下发消息前完成~~ **这条结论撤回**：没有证据。
- 对照绮梦社（hearthroom）官方开源代码：规则**在读者浏览器里跑**（`web/src/lib/regex-rules.ts`：「規則在看的人的瀏覽器裡跑」；沙箱模式在壳的 Worker 里跑，`src/sandbox.ts`）。
- MMD 是否同样在浏览器端执行**未证实**；只能确认客户端没找到实现代码。

### 14. 流式与消息数据（2026-12-14 第三轮实测）

### 旧页：window.postMessage
```json
{"type":"STREAM_MESSAGE","requestId":"req_1797..._16","data":{"message":"<token>"}}
{"type":"STREAM_DONE","requestId":"req_1797..._16"}
```
- 逐 token 发送（每个 token 1~5 字），最后一条 `STREAM_DONE`。
- 拼接所有 `data.message` = 完整 AI 输出。
- 流式开始前先插一条占位消息：
  ```json
  {"sendMessageId":436203518,"replyMessageId":436203519,"id":436203519,
   "roleId":293333,"userId":454851,"conversationId":10631450,"modelId":21,
   "type":1,"direction":2,
   "content":"消息生成中，请勿重复发送消息，两分钟后点击右上角刷新即可。若10分钟仍无消息，可点击“重新生成”",
   "consumption":0,"isValid":1,"createTime":1797273227185}
  ```

### 新页：SDK 事件（`sdk.on`）
```js
sdk.on('message:stream',  m => ...)   // m = {id, role, content}
sdk.on('message:done',    m => ...)
sdk.on('message:new',     m => ...)
sdk.on('message:mount',   m => ...)
sdk.on('message:unmount', m => ...)
```
- `message:stream` 的 `content` 是**累计全文**（不是增量）——最后一次 stream / done 的 content 就是完整输出。
- `id` 形如 `l2`（实时 live）、`h436189919`（历史 history）、`h-1`（开场白）。
- 新页流式**不走 window.postMessage**，所以 hook `window.message` 抓不到，必须 `sdk.on`。

### AI 输出格式（是卡协议，不是平台协议）
两页的模型输出结构一致（`<dream_plot>` 外壳），但状态段因卡而异：

旧卡「夏，鸣蝉，童年」：
```
<dream_plot>
<dream_body>正文…</dream_body>
<dream_after_format>
<GC_UI>
[#姓名=小满#]
[#生命值=100#]
[#金币=兜里三颗弹珠#]
[#当前位置=自家院子、方桌旁#]
[#本段概括=…]
[#选项1=去后院看那箱子#|放下碗筷，往后院棚子走#]
[#选项2=…|…]
</GC_UI>
</dream_after_format>
</dream_plot>
```
新卡「万里方程」：
```
<dream_plot>
<dream_body>正文…</dream_body>
<dream_after_format>
〔选项〕
A｜跟白芷去院务翻柜台上的登记表，和这张对一遍。
B｜留下来把这箱暂存物资清点一遍，看里面到底是些什么。
</dream_after_format>
</dream_plot>
```

**结论**：`<dream_plot>` / `GC_UI` / `[#…#]` / `〔选项〕` 都是**卡作者约定 + 正则渲染**的，平台不解析语义，只把整段文本交给前端。渲染方式 = 正则替换（绮梦社开源实现是浏览器端；MMD 未证实）。

### 初始化数据（新页 bridge）
- 指令列表：`{list:[{id,name,content,sort,...}]}` （用户的快捷指令）
- 存档配额：`{entries:[], used:0, quota:10}`
- 总结面板状态：`{showBubble, execRunning, memoryBlocked}`
- 聊天数据：`{value:{v:2, messages:[{id, from, content, createdAt, type}]}}`
- 消费：`{deductNum:20}`

### 初始化数据（旧页）
- 总结设置：`{enabled, autoEnabled, threshold:8, currentNum, summaryModelId, capacityLimitChars:20000, minRounds:6, maxRounds:10, bubbleRounds:8, remindInterval:5, models:[…]}`
- 总结状态：`{status:"IDLE", reason, timestamp, summaryChars, wordLimit}`
- 历史消息：`{total, content:[{id, roleId, userId, conversationId, modelId, type, direction, content, …}]}`
- 角色：`{id, name, roleDesc, beginning, beginningZh, example, personality, …}`
- 会话列表、生图模型配置

---

# 9. 交付前自检

- [ ] 人设条目化，不是散文
- [ ] 去过小说化：叙述拆条目、形容词换行为、情绪换动作
- [ ] 无 Markdown 符号（协议里的 `[#键=值#]` 例外）
- [ ] 行为准则在最后，编号，每条一句
- [ ] 蓝灯 `constant:true` + `key:"[]"`，绿灯带具体关键词
- [ ] 蓝灯里有绿灯关键词名录
- [ ] 人设 + 蓝灯 ≤ 15000（超了过不了审核）
- [ ] 协议键名与界面读取一致
- [ ] 关系用文字档位
- [ ] 选项方向不同
- [ ] 文风规则与该题材匹配
- [ ] 每条设定只讲一件事
