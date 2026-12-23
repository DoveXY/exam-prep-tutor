# exam-prep-tutor

按课件精讲，等你说「继续」后生成刷题双册，再按题号答疑。

**[下载 ZIP](https://github.com/DoveXY/exam-prep-tutor/releases/latest/download/study-skills.zip)** · [所有版本](https://github.com/DoveXY/exam-prep-tutor/releases) · [技能说明](skills/exam-prep-tutor/SKILL.md)

## 三步复习

1. **精讲**。跟随课件页码解释知识和随堂例题。讲完停下，给你留出追问时间。
2. **独立训练**。回复「继续」后，调用 [handout-generator](https://github.com/DoveXY/handout-generator) 制作训练册和答案册。封存卷不参与选题。
3. **按题号答疑**。告诉 Codex 哪一题卡住了，逐步订正，更新进度和错题笔记。

## 安装

### 下载 Release

合装包包含两个同级目录 exam-prep-tutor 和 handout-generator。已安装讲义技能时，可只下载 [复习技能单包](https://github.com/DoveXY/exam-prep-tutor/releases/latest/download/exam-prep-tutor.zip)。

下载上面的 ZIP，解压后将技能目录放入 Codex 的 skills 目录。默认位置为 Windows 的 `%USERPROFILE%\.codex\skills` 或 macOS / Linux 的 `~/.codex/skills`。若自定义了 CODEX_HOME，使用其下的 skills。确保 `skills/exam-prep-tutor/SKILL.md` 直接存在，避免多套一层目录。更新前备份同名目录中的个人修改。

### 从仓库安装

在空目录用 Git Bash、macOS 或 Linux 终端执行以下命令。适用于默认路径、首次安装。

```bash
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/DoveXY/handout-generator.git
cp -R handout-generator/skills/handout-generator "$HOME/.codex/skills/"
git clone https://github.com/DoveXY/exam-prep-tutor.git
cp -R exam-prep-tutor/skills/exam-prep-tutor "$HOME/.codex/skills/"
```

也可以下载 GitHub 的 Source code，取出其中的 `skills/exam-prep-tutor/`。完整双册流程还需要把讲义技能放在同一层。

## 开始使用

重启 Codex，打开存有学习材料的工作区，发送下面的提示词。

```text
用 $exam-prep-tutor 复习当前目录的 Lecture 1–3。用中文讲，保留英文术语。Mock/ 留作模考，不要读取。精讲结束后等我说继续。
```

## 使用条件

这是供 Codex 读取的技能指令。请自备有权使用的材料。PDF 输出需要可用的文档渲染工具、中文字体和数学排版支持（如本地 LaTeX 或 KaTeX）。压缩包不含运行时、教材或试卷。生成的答案请对照课程资料核验。

支持下载、安装并使用本仓库的技能。
