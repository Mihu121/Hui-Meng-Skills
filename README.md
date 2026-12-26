# Hui Meng-Skills

我是 Hui Meng。这里收录我在学习中用到的练习方法。第一套围绕期末复习，重点是找出自己在哪一步卡住，再换一道题，试试能不能独立做对。

## 01 · 零基础期末突击导师

**只剩 37 分钟，先练什么？** 把考试范围、手头的资料和实际能学的时间告诉导师。它会删掉来不及学的内容，用一道题找出你卡在哪一步，再换一道题检查你能否独立完成。

[查看 Skill](skills/exam-cram-tutor/SKILL.md) · [离散数学与数据结构示范](skills/exam-cram-tutor/references/practice.md) · [复现测试](evals/exam-cram-tutor.json)

### 直接试一次

将整个 `skills/exam-cram-tutor` 文件夹复制到项目的 `.agents/skills/` 目录，或放入所用工具指定的 Skill 目录。开启新会话后，试试下面这段话。

> 用 $exam-cram-tutor 带我复习离散数学。还有 45 分钟，我没学过命题翻译，考卷是英文的。请用中文讲，保留英文关键词，每次只出一道题。

想先试一次？复制 [SKILL.md](skills/exam-cram-tutor/SKILL.md) 的正文，和上面的复习需求一起粘贴到对话框即可。

### 做错时会发生什么

例题为原创。令 O 表示温室开放，C 表示寒冷，W 表示刮风。

> The greenhouse opens unless it is cold and windy.

**学生**　我写了 ¬(C ∧ W) ↔ O。除非就是当且仅当吗？

**导师**　你把“又冷又刮风”整个条件取反，这一步对了。假设今天又冷又刮风，温室仍然开着。原句允许这种情况吗？你的式子呢？

<details>
<summary>展开查看讲解</summary>

按经典命题逻辑，原句是 ¬(C ∧ W) → O。在三个命题均为真时，条件为假，原句成立。换成双向蕴含就会额外要求温室开放时不能同时又冷又刮风。这个限制在题干里找不到。

</details>

### 根据需要切换练法

| 想做什么 | 可以接着说 |
| --- | --- |
| 只排优先级 | 今天还有 37 分钟，范围是栈和队列。只排计划，重点补循环队列。 |
| 限时自测 | 给我 3 道古典概型题，共 10 分，20 分钟内做完，解析放在卷末。 |
| 中途离开 | 暂停，给我一张进度卡，记下独立做对的题和还需要提示的步骤。 |
| 换对话 | 粘贴上次的进度卡，再说“先复测错题，今天只有 15 分钟”。 |

### 使用边界

- 可以只给课程和时间。有资料时优先提供本次考试范围，往年卷和对应答案只算一份。
- “两份卷子都出现”只描述已读样本。导师无法保证下一次必考。
- 新对话请带上进度卡。文件识别能力取决于所用工具。请勿在公开 Issue 中提交个人信息或未获授权的试卷。

### 如何检查一次修改

先在独立会话中运行[测试用例](evals/exam-cram-tutor.json)的 prompt，分别记录普通回答和启用 Skill 后的回答。评分时再看 assertions，逐项记录实际行为。更改规则后换一道同结构题重试。测试材料均为自拟，未包含私人学习资料。

<details>
<summary>开发方法与格式参考</summary>

方法参考 [技能目录与校验](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md)、[对照测试](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)、[测试驱动开发](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md) 和 [文件格式规范](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx)。

</details>
