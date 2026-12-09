# E2 制作 Skill 与入口配置重构报告

- 日期：2026-12-09
- 依据：GitHub main 上的 system-b-decisions.md v1.0.11，E1 已批准方案及 R3.6、R4、R5 规则
- 同步基线：dbf3ebfa848f22775282122d3c49a837dcd767e0
- 范围：仅重构现有 Hammy 制作 Skill、其 6 份参考文件、入口配置及本报告

## 实际修改文件

1. .agents/skills/hammy-video-preproduction/SKILL.md
2. .agents/skills/hammy-video-preproduction/agents/openai.yaml
3. .agents/skills/hammy-video-preproduction/references/account-positioning.md
4. .agents/skills/hammy-video-preproduction/references/episode-brief-and-state.md
5. .agents/skills/hammy-video-preproduction/references/storyboard-and-mode-selection.md
6. .agents/skills/hammy-video-preproduction/references/reference-selection-and-keyframes.md
7. .agents/skills/hammy-video-preproduction/references/google-flow-workflow.md
8. .agents/skills/hammy-video-preproduction/references/video-prompt-handoff.md
9. docs/e2-skill-restructure-report.md

项目内的 .agents/skills/hammy-video-preproduction/SKILL.md 是 Codex Skill 的本地发现入口；agents/openai.yaml 提供界面名称、短描述和默认启动语。docs/chat-project-instructions.md 属于 Chat 创作中心 Project 指令，本次只读核对，未修改。

## 职责迁移与保留

- 移除从用户灵感独立撰写单集简报、故事、场景、分镜、对白和艺术 Prompt 的 Codex 制作入口；制作工作从 Chat 与用户已确认的创作交付及明确授权开始。
- Codex 保留 R4 阶段 03、04、05、06、08 对应的技术职责：可生成性和风险评估、本地候选图实际查看与技术选图、母提示词接入、授权范围内关键帧技术制作、技术验收与反馈、Flow 技术事实核查和逐镜输入包整合、技术成果版本归档。
- 明确技术备选不得擅自改变批准分镜或艺术目标；艺术修改由 Chat 提出并由用户确认后执行。Codex 技术验收、Chat 艺术验收和用户最终采用分别处理。
- 保留 R3.6 三层权限、五个确认节点、阶段授权继承范围、超范围停止与异常反馈规则；工具成功不等于验收通过。
- 六份 references 现分别规定正式知识单一来源、系统 B 阶段/版本/确认原则、技术可行性、素材职责和关键帧 QA、Flow 动态技术核验与操作边界、Chat 视频艺术 Prompt 到 Flow 技术包的映射。
- 入口默认语改为接收已由用户确认并授权的制作交付包；保留 allow_implicit_invocation: true。
- 明确 R5 的交付模板、项目目录与持久化状态接口仍待 F 阶段实施；E3 本地选图和关键帧能力仍待验证；不将设计规则表述为已运行能力。

## 检查结果

- 实施前工作区干净；使用 git pull --ff-only origin main 快进同步到上述基线。
- 远程 origin 地址为 https://github.com/Dear-XiaoBai/Hammy-IP.git；GitHub 仓库元数据确认 visibility 为 private，当前连接具备 push 权限，默认分支为 main。
- 所有 SKILL.md 与 references 中的仓库内 Markdown 相对链接均解析到现有文件。
- git diff --check 通过；变更范围限于上列 8 个 Skill/配置文件及本报告。
- 变更未涉及角色圣经、共享角色知识、视觉规范、统一图片母提示词、素材库、素材索引、Excel、.gitignore 或其他项目指令。
- 未生成图片、未上传视觉素材、未操作 Google Flow，也未改动 Git 历史中的旧版本。
- 入口 YAML 内容已按既有结构检查字段和值；本机没有 PyYAML，skill-creator 附带 quick_validate.py 因缺少 yaml 模块未能运行。未为校验安装额外依赖。Skill frontmatter、文件引用及职责规则已进行静态核对。
- 未对单集生产、关键帧生成、Flow 操作或跨对话状态持久化做运行验证；这些不属于 E2，分别待 E3、F 与后续真实流程验证。

## 待验收事项

请 Chat 创作中心核对新的入口描述、各阶段 Codex 职责、确认门槛、技术/艺术验收边界及 E3/F 尚未实施的状态。当前 YAML 未经专用解析器验证；如目标运行环境可提供 YAML 解析器，可在验收时补做解析验证。

本报告不代表 E2 已由 Chat 或用户验收，也不启动 E3、F 或 G。