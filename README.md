# Graduation Thesis Writing Skill

这是一个面向 Codex / Codex CLI 的毕业论文写作 skill 仓库。

它现在只保留一个核心 skill：

- `graduation-thesis-latex-writer`

这套 skill 是根据用户沉淀出的写作方法、改稿方法和论文结构偏好重新整理出来的。

## 这套 skill 的核心特点

- 先搭一级标题、二级标题、三级标题
- 再继续生成整本 LaTeX 论文
- 默认先判断章节功能，再写具体内容
- 默认做结构判断、关键问题分析、逐段点评和精修稿
- 默认强调真实边界，不夸大、不乱编
- 默认让图表服务正文论证链
- 许多示意图、流程图、结构图优先用 LaTeX 原生绘图完成
- 对适合原生绘图的图，默认直接给可编译的 LaTeX 图代码；若受模板宏包限制，再退回到接近可编译的骨架并说明缺少什么
- 若确实需要外部图源，且用户未明确禁止联网，允许检索相关图片，但要求图源可核验、可标注
- 参考文献必须真实，正文引用、图源引用和文末参考文献必须交叉对应
- 默认优先引用论文、学位论文、标准、官方文档等正式来源，普通网页只能作为必要补充
- 不能可靠生成的图，保留图题、图说明和插图占位
- 最后统一做一轮去模板化、降 AI 味收口
- 交付整章或整本论文时，默认还会做一轮终检，检查引用、图表、占位和摘要结论一致性

## 仓库结构

```text
skills/
  graduation-thesis-latex-writer/
```

skill 目录内包含：

- `SKILL.md`：主工作流
- `agents/openai.yaml`：技能展示名与默认调用提示
- `references/outline-and-writing-sequence.md`：章节骨架与写作顺序
- `references/style-derived-rules.md`：写作口径、改稿顺序、降 AI 味规则
- `references/latex-and-figure-playbook.md`：LaTeX、图题、表题、占位图处理规则
- `references/final-quality-checklist.md`：整本论文终检清单

## 安装方式

```bash
mkdir -p ~/.codex/skills
cp -R skills/graduation-thesis-latex-writer ~/.codex/skills/
```

## 使用方式

### 使用前先准备好这些材料

正式调用前，最好先把下面这些内容放进当前工作区，并且在提问时把关键路径说清楚：

- 学校模板或现有 `main.tex`
- 当前草稿、目录版或章节样稿
- 用户提供的参考材料、写作样本、结构样本
- 如果是续写或改稿，还要说明“从哪一章开始”或“只改哪一节”

如果路径不明确，这个 skill 仍然可以先给骨架和写法，但会影响它直接落到你的实际论文文件里。

### 方式 1：先搭三级标题，再继续整本生成

适合你已经有题目、学校模板和大概方向，但还没正式写正文的时候。

```text
请使用 $graduation-thesis-latex-writer 参考我的学校模板和写作样本，先搭好一级标题、二级标题、三级标题，再继续生成整本 LaTeX 论文。能画的图直接补，不能画的图给我留图题、图说明和占位。
```

### 方式 2：在现有 LaTeX 模板里继续写

适合你已经有 `main.tex` 或学校模板，不想让它重建格式，只想往里面继续填内容的时候。

```text
请使用 $graduation-thesis-latex-writer 在我现有的 LaTeX 模板里继续写整本论文。先判断目录结构是否合理，再补正文，再补图表和占位，最后统一做降 AI 味处理。
```

### 方式 3：只改某一章或某一小节

适合你已经有初稿，只想按你的写法继续精修的时候。

```text
请使用 $graduation-thesis-latex-writer 按我的写作方式继续改当前论文第 2 章。先做结构判断，再做逐段点评，再给我可直接替换的 LaTeX 正文；图题、表题和说明句直接嵌进原文。
```

### 方式 4：先出骨架，不立刻写全文

如果你只是想先确认目录，而不想立刻往下写，可以明确说：

```text
请使用 $graduation-thesis-latex-writer 只输出三级标题骨架和每一节的写作职责，先不要展开正文。
```

## 使用示例

```text
请使用 $graduation-thesis-latex-writer 参考我的学校模板和写作样本，先搭好一级标题、二级标题、三级标题，再继续生成整本 LaTeX 论文。能画的图直接补，不能画的图给我留图题、图说明和占位。
```

```text
请使用 $graduation-thesis-latex-writer 按我的写作方式继续改当前论文。先做结构判断，再做逐段点评，再给我可直接替换的 LaTeX 正文。
```

## 当前定位

这是一套更通用的毕业论文 / 毕业设计说明书写作 skill。

它更强调：

- 章节功能
- 论证链
- 真实边界
- 工科论文表达
- 图表和正文的自然衔接
