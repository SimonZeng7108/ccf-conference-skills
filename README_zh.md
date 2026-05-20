# CCF 会议技能包

<div align="center">

<img src="paper_accept.png" width="260" alt="CCF 会议技能包 — AI 学术论文写作神器" />

![CCF-A](https://img.shields.io/badge/CCF-A-38bdf8?style=flat-square&labelColor=1e293b)
![CCF-B](https://img.shields.io/badge/CCF-B-818cf8?style=flat-square&labelColor=1e293b)
![CCF-C](https://img.shields.io/badge/CCF-C-a78bfa?style=flat-square&labelColor=1e293b)
![109 个技能](https://img.shields.io/badge/-109%20%E4%B8%AA%E6%8A%80%E8%83%BD-34d399?style=flat-square&labelColor=1e293b)
![115+ 模板](https://img.shields.io/badge/-115%2B%20%E6%A8%A1%E6%9D%BF-fbbf24?style=flat-square&labelColor=1e293b)
![428 个会议](https://img.shields.io/badge/-428%20%E4%B8%AA%E4%BC%9A%E8%AE%AE-f472b6?style=flat-square&labelColor=1e293b)

**学术论文写作的"外挂"工具箱。** 每个会议都有自己的脾气——页数限制啦、双盲规则啦、参考文献格式啦、终稿检查清单啦……这仓库把这些坑全给你标好了，打包成 Cursor Agent 技能，让你的 AI 助手秒变"会议老油条"。

**[会议技能](#会议技能) · [快速上手](#快速上手) · [全部会议](ccf-conference-list.md) · [LaTeX 模板](ccf-latex-templates/README.md) · [贡献指南](CONTRIBUTING.md) · [English](README.md)**

</div>

---

## 它是干啥的

简单说：你发癫写论文，AI 不知道你在投哪个会。
它给你整个 `article` + `hyperref` 大礼包，
然后你的论文喜提 **desk reject**。

加上这个技能包之后：

```
你（小白）：
  "帮我调一下论文格式"

你的 AI（没技能）：
  → 给你一堆通用 LaTeX 命令
  → 恭喜，喜提 desk reject

你的 AI（装了技能）：
  → 检测到你在投 AAAI 2026
  → 自动切换匿名模式 \def\aaaianonymous{true}
  → 知道要用 aaai2026.cls，times/helvet/courier 字体
  → 知道 natbib 引用，\citet 不是 \cite
  → 知道 authblk 和 hyperref 绝对不能用
  → 知道终稿要去掉匿名 flag + 加版权声明
  → 你的论文：Reviewer: "格式不错" ✅
```

> [!TIP]
> 论文被 desk reject 的时候，格式问题占 30%。
> 这个仓库，把这 30% 给你焊死。

---

## 会议技能

| 领域 | 会议 | CCF | 技能数 |
|---|---|---|---|
| AI / 机器学习 | AAAI, NeurIPS, ICML, ICLR, CVPR, ICCV, ECCV, IJCAI, ACL, EMNLP, NAACL, COLING, MICCAI | A / B | 13 个技能 |
| 网络与系统安全 | CCS, S&P, USENIX Security, NDSS, Eurocrypt, CHES, Crypto, RAID | A / B | 8 个技能 |
| 系统软件 | OSDI, SOSP, Eurosys, OOPSLA, PLDI, POPL, ICFP, ASPLOS, VEE, ISSTA, FSE | A | 11 个技能 |
| 计算机网络 | NSDI, SIGCOMM, IMC, INFOCOM, HotNets, CoNEXT, SenSys | A | 8 个技能 |
| 体系结构 | ISCA, MICRO, HPCA, PPoPP, SC, ICS, RTAS | A | 7 个技能 |
| 数据库与检索 | VLDB, SIGMOD, ICDE, PODS, SIGIR, WSDM, CIKM | A / B | 7 个技能 |
| 人机交互与图形 | CHI, UIST, SIGGRAPH, VR, ICME, ICASSP | A / B | 6 个技能 |
| 软件工程 | ICSE, ASE, ICPC, ISSTA | A / B | 4 个技能 |
| 其他 CS 方向 | TCC, LICS, STOC, FOCS, SOCG, SIGKDD, ICDM 等 | A / B / C | 45 个技能 |

> [!NOTE]
> **109 个技能**覆盖 CCF-A/B/C 全部级别。更多会议和技能详见 [会议总表](ccf-conference-list.md)，共 428 个会议。

### 各大会议"地狱程度"一览

| | AAAI | NeurIPS | ICML | CVPR | CCS | OSDI |
|---|---|---|---|---|---|---|
| 页数 | 7+1 ref | 9 | 12 | 8 | 16 | 14 |
| 审稿 | 双盲 | Open | 双盲 | 双盲 | 双盲 | Open |
| 出版社 | AAAI | MIT Press | ACM | CVF/IEEE | ACM | USENIX |
| 参考文献 | AAAI style | natbib | ACM style | IEEE style | ACM style | USENIX style |

---

## 快速上手

**第一步：找到你的会议**

去 [会议总表](ccf-conference-list.md) 搜索，带 ✅ 标记的就是有技能包的会议。

**第二步：让 Cursor 加载技能：**

```
用 AAAI 技能帮我调一下论文格式，我投 AAAI 2026
```

**第三步：把模板复制过来：**

```bash
cp -r ccf-latex-templates/AAAI ./my-paper/
```

每个技能都覆盖：LaTeX 模板配置、页数限制、双盲匿名规则、提交元信息、参考文献格式、写作规范、终稿检查清单。

---

## 技能里到底写了啥

以 AAAI 技能为例，给你看看里面有啥"骚操作"：

### 匿名提交 vs 终稿模式（一键切换）

```latex
% 投稿模式：加上这行 → 作者信息自动隐藏
\def\aaaianonymous{true}

% 终稿模式：把这行注释掉 → 作者信息和版权声明就出来了
% \def\aaaianonymous{true}
```

### 参考文献（AAAI 用 natbib，别搞错了）

```latex
\usepackage{natbib}  % 注意：不能加任何选项！

% 引用命令：
\citet{key}         % (作者 年份)
\shortcite{key}     % (年份)
\citeauthor{key}    % 只显示作者
\citeyear{key}      % 只显示年份

% ⚠️ 双盲模式下，自引用要第三人称：
% ✅ "Smith 等人表明..."
% ❌ "我们之前表明..." （暴露身份）
```

### AAAI 明令禁止的包（用了就拒稿）

```
authblk  ❌   hyperref  ❌   geometry  ❌
wrapfig   ❌   titlesec  ❌   ulem      ❌
multicol  ❌   CJK       ❌   color     ❌
```

### 终稿 Checklist

- [ ] 注释掉匿名 flag
- [ ] 把作者姓名和单位填全
- [ ] 加 `\begin{links}` 填代码/数据集链接
- [ ] 签 AAAI 版权协议
- [ ] 提交单个 `.tex` 文件（不要用 `\input` 引入章节）
- [ ] 附上独立的 `.bib` 文件

---

## 项目结构

```
ccf-conference-skills/
├── ccf-conference-skills/      # 109 个会议写作技能
├── ccf-latex-templates/        # 115+ 会议专属 LaTeX 模板
├── ccf-conference-list.md       # 428 个 CCF-A/B/C 会议
└── CONTRIBUTING.md              # 贡献指南
```

---

## 支持的 AI 平台

技能就是 `.md` 文件，丢进任意支持技能的 AI 助手的技能目录就能用。

| Cursor | Claude Code | Codex | Windsurf |
|---|---|---|---|
| `.cursor/skills/` | `.claude/skills/` | `$CODEX_HOME/skills/` | `.windsurf/skills/` |

---

## 致谢

- [CCF 官网](https://www.ccf.org.cn/Academic_Evaluation/By_category/) — CCF 推荐国际学术会议和期刊目录（第七版，2026）
- [Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) — 彭思达教授的 ML/CV/NLP 论文写作技能
- [Anthropic Skills](https://github.com/anthropics/skills) — 技能创建框架

LaTeX 模板来自各会议官网、出版社仓库和社区维护的 GitHub 仓库。

---

<div align="center">

**科研人的科研魂，祝大家的论文都 Accept！**

[English](README.md) · [中文](README_zh.md)

<img src="writing_paper.jpeg" width="240" alt="Writing Paper" />

</div>
