# AGENTS.md — 题库贡献与自动化

本文件面向外部贡献者和 AI Coding Agent，说明本仓库的数据规范、题源政策与自动化工作流。

## 一句话许愿

> 给 `001046` 数值分析补题。
> 把某本教材第 3 章习题录进来。
> 给 `001548` 补一套 2025 期末。

看到这类请求就直接开始：确定课号、查重、选题源、读题、入库、校验并交付。不要只返回资料链接，也不要先让用户列出题源、年份、题数或 OCR 工具。用户指定的范围优先；没指定时按「题源与选题顺序」自行决定。只有课号无法确定、同名课程无法区分，或来源权限确实需要用户处理时才问。多课程任务逐门推进，某门找不到可靠题源时说明缺什么，再继续其余课程。

### 协作方式

- 默认在当前会话完成。题量大时可以按课程或批次拆分给 subagent 并行录入，并用独立上下文核查；最后由主对话汇总、运行校验并交付。
- 不强制把主对话与题目正文隔离开。环境不支持 subagent 时，在同一会话内分批录入并独立复核即可。

## 题源与选题顺序

1. **用户指定或提供的来源优先。** 用户给的 PDF、链接、课件、教材或习题集直接使用。教材习题要记录书名、版次或作者、章节与题号（或页码），`source.kind` 标 `book`，并按情况标 `third_party_textbook` 或 `third_party_textbook_and_community`。
2. **也西书架是首选索引，不是唯一入口。** 按需读[课程索引](https://twinjades.github.io/USTC_Study_Materials_Navigation/data/agent/index.json)；已有准确课号可直接读单课 JSON：在 `https://twinjades.github.io/USTC_Study_Materials_Navigation/data/agent/courses/` 后加 `encodeURIComponent(encodeURIComponent(课号) + '.json')`。先找试题与解析，再查作业和讲义；沿条目的 `locations` 打开原页或文件，确认题面、答案、课程与年份。书架是索引，不是原件，也不授予转载许可。评课社区、校内网盘等需登录的来源，默认直接通过已登录的浏览器会话从原帖访问并获取文件；找不到已登录会话、缺权限或触发验证时，再请用户兜底处理或提供原件，不把附件标题当成看过正文。
3. **其他公开来源同样可用。** 教师主页、课程官网、公开试卷站、开源题库、公开笔记等，只要确认课号、年份与题面即可录入，不要求先在也西书架收录。自行发现的来源可以顺手[向也西书架推荐原始链接](https://github.com/TwinJades/USTC_Study_Materials_Navigation/issues/new?template=suggest-source.yml)，但待审 Issue 不阻断 Bank 录入。
4. **不碰盗版或付费渠道。** 不从 zlib、网盘转卖、付费群等获取教材或付费资料；只处理用户本地已有、用户直接提供或合法公开可访问的原件。
5. **不混淆来源身份。** 真题、课程作业、讲义习题和教材习题分别标注，不把作业或讲义冒充真题。默认探查顺序为真题、作业与习题、讲义例题；用户明确指定教材章节时按用户要求处理。

## 执行步骤

1. **确定课号并查重。** 先看 `manifest.json` 与现有 `courses/<课号>/` 的 `meta.json`、题目和来源批次。旧课号只有在课程记录或来源明确对应时才合并。同名不同层次或无法确定课号时才问用户。比对年份、学期、卷别、题号和题面，避免把同一试卷、镜像或答案附件重复计入。
2. **读源与录题。** 可提取的 PDF 先读文字层，再对照卷面看公式和配图；扫描件可走 OCR，也可由 AI 逐页看图识别。`source.ref` 写清书名或卷名与原题号，`source.url` 优先填可核对的原出处，`source.rights` 和 `NOTICE.md` 如实记录。保留回忆版身份；缺图、缺关键数值或只有考点的不补猜、不当完整题入库。
   - **扫描图直读的自查与登记**：AI 直接看图录入后，先逐页对照扫描图自查题干、公式、符号、数值、配图与答案（优先用独立核查 subagent）。随后在 `courses/<课号>/meta.json` 的 `known_notes` 注明该批次「扫描图直读，已自查，待人工复查」，对含手写、模糊字迹或复杂公式的题目设置较低的 `quality.confidence`（如 `0.7`–`0.8`），并在 `quality.note` 标注 `扫描图直读，待复查`，保持 `quarantined: false`。
   - **录题与补解分开**：已有官方答案标 `official`（原卷参考答案、评分细则、教材书末答案），已有非官方书面解答标 `community`，没有可靠答案时独立求解并标 `answer.origin: "ai"`。若只有标答，保留标答来源，在 `answer.origin_detail` 说明分步解析另行推导。逐题对照原材料，能用代入、边界例或独立计算复核的就复核。`answer.origin` 不证明题干来源，也不能代替 `source`。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
3. **版权与来源分级。** 有明确开放许可（如 MIT、CC）的资料，按许可保留署名与说明后收录；无明确许可证的校内公开往年真题、作业、讲义与教材习题，按本仓库结构化规范录入或独立重述题意与独立推导，严禁提交原始扫描 PDF、整本教材原文或未经整理的整页复制，并在 `NOTICE.md` 完整署名。来源明确禁止转载时，仅独立重述并记录依据。权利人提出异议时按 [NOTICE.md](NOTICE.md) 的侵删流程处理。
4. **按现有格式与课程名片规范入库。**
   - **已有课与新课**：已有课复用知识点树，补写 `questions.jsonl`、`meta.json` 的批次说明及 `NOTICE.md`；新课对照 `schema/meta.schema.json`、`schema/taxonomy.schema.json`、`schema/question.schema.json` 和相近课程，编写 `meta.json`、`taxonomy.json`、`questions.jsonl` 并补充 `NOTICE.md`，有图再建 `assets/`。一个稳定题目 ID 对应一个可作答题目，每行一个 UTF-8 JSON 对象，不手改生成统计，不建空课程。无独立题面的实验报告不当题目；原创练习需另有明确要求，不拿它填真题缺口。
   - **选择题答案格式**：单选题（`single`）的 `answer.md` 仅填单个大写字母（如 `A`），多选题（`multi`）仅填选项字母组合（如 `ACD`），不要附带「选 A」或选项正文。
   - **课程名片（`meta.json`）官方查询来源**：新增课程时 `category` 仅允许 `common`（公共课）或 `professional`（专业课）；不要凭猜测编写中英文课名与开课学院，优先从以下公开免登录入口核对：
     - **中科大官方课程目录**（[catalog.ustc.edu.cn/catalog](https://catalog.ustc.edu.cn/catalog) / [plan](https://catalog.ustc.edu.cn/plan)）：`GET https://catalog.ustc.edu.cn/api/teach/course/search?keyword=<课号或课名>` 返回官方 `number`（课号）、`name`（中文名）、`ename`（英文名）、`dept`（开课学院）；`POST https://catalog.ustc.edu.cn/api/teach/course/infos`（请求体 `{"codes": ["<课号>"]}`）可查课程简介、教学大纲与参考教材。
     - **也西书架单课 JSON**：`data/agent/courses/<课号>.json` 的 `kind` 字段可对照 `meta.json` 的 `category`（`common` / `professional`）。
5. **题源字段速查。** 单题题源在 `questions.jsonl` 的 `source`：`kind`（`exam_paper` / `book` / `notes` / `dataset`）、`ref`、`url`、`rights`、`batch`、`year` / `term` / `exam_kind`；每课题源批次汇总在 `meta.json` 的 `batches`（`id`、`count`、`rights`、`description`）；署名与许可见 `NOTICE.md`。
6. **验证并交付。** 跑下方检查，报告录入题数、来源、AI 补解数量、跳过项与原因。用户明确要求提 PR 时，先同步上游最新 `main` 并从其切出独立分支，再把通过检查的变更提交到 fork 分支并向上游 `main` 开 Draft PR，附各批次的出处与验证结果。首次外部 PR 的 CI 若待维护者批准，如实报告；不擅自发版或合并。没要求发布就保留本地变更。

## 仓库约定与红线

- **禁止提交原始扫描件与大体积二进制文件**：严禁提交 `.pdf`、`.jpg`、`.jpeg`、`.sqlite`、`.zip`、`.rar`。
- **题图资产**：仅允许放在 `courses/<course_code>/assets/`（`.svg` 首选、`.webp`、`.png`，单图 `<= 500 KB`），且必须在题目 `figures` 中声明；CI 会拦截孤儿图或超限图。
- **题目 ID**：必须以 `<course_code>-` 开头且全局唯一，仅允许 `[A-Za-z0-9._-]`。
- **元数据与校验和**：不要手工计算或硬改 SHA-256；修改 `courses/` 后请统一运行同步脚本。

## 提交前检查

在仓库根目录运行（Python ≥ 3.10，无需先安装题库包）：

```bash
python scripts/sync_bank.py --update-readme
python scripts/validate.py
python scripts/sync_bank.py --check --update-readme
python -m unittest discover -s tests -v
python scripts/build_sqlite.py -o dist/ustc-question-bank.sqlite
```

补录题目和新增课程都要更新 README 统计；同步脚本不替代来源署名。校验通过不代表题面和解析正确，仍须对照原材料复核。

## 仓库自动化工作流（`.github/workflows/`）

1. **PR 检验（`ci.yml` + `pr-comment.yml`）**
   - 对 `main` 与所有 PR 自动执行 `validate.py`、`sync_bank.py --check`、`unittest` 及 SQLite FTS5 构建冒烟测试。
   - 自动在 PR 下发表或更新变更摘要评论（涉及课程、增删题数与 `origin`/`quarantined` 变化、配图改动、是否遗漏 `sync_bank.py` 同步、敏感脚本改动提示），并按需添加提示标签。
2. **全自动发版与 Hero 刷新（`release.yml`）**
   - 通过 GitHub Actions `workflow_dispatch`（输入 `patch`/`minor`/`major` 或指定版本号）全自动执行：`sync_bank.py --update-readme` → `scripts/render_hero.py` 重绘 `.github/assets/hero*.svg` → 校验与单测 → 提交并推送 `vX.Y.Z` tag → 构建 `ustc-question-bank.sqlite`、`SHA256SUMS.txt` 与 Python 分发包发布 GitHub Release → 更新仓库简介 → 联动触发 GitLab 镜像同步。
   - 手动推送 `v*` tag 时也会自动触发构建与发版。
3. **USTC GitLab 全量镜像同步（`mirror-ustc-gitlab.yml`）**
   - 推送 `main` / `v*` tag 或由 `release.yml` 联动调用时，同步推送分支与标签至 `git.ustc.edu.cn`，同步更新 GitLab 项目简介，并将构建产物与 Release 说明同步挂载到 GitLab Release。
4. **Issue 勘误核验与自动隔离（`errata-quarantine.yml`）**
   - 提交或编辑 `[勘误]` Issue 时，Bot 自动只读核验 `题目 ID` 是否存在、所属课程与当前隔离状态并回复。
   - 经维护者复核后，给 Issue 打上 `confirm-quarantine` 标签或在评论发送 `/quarantine`（支持可选 `/quarantine <ID>`），Bot 将自动置 `quality.quarantined = true`、写入 `[Issue #N]` 说明、运行 `sync_bank.py` 重算哈希、通过校验后自动创建带 `Closes #N` 的 PR。
