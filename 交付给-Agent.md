# 交付给 Agent

补充包生成后，迁移进入 Studio 中的实施阶段。该阶段由 Agent 完成；本工具的职责到此为止。

## 一、安装或更新 NarraLeaf Skills

Skills 是 Agent 执行迁移所依据的知识库。请在终端中执行：

```bash
npx skills add NarraLeaf/Skills -g
```

该命令由已安装的 Node.js 提供，无需额外配置。补充包开头亦已注明需先更新 Skills。

> **［截图｜`images/skills-install.png`］** 终端中安装 NarraLeaf Skills 的输出。

## 二、提供 Ren'Py 移植 Skill

Ren'Py 移植 Skill 随本工具发布，位于仓库的 `skills/narraleaf-port-renpy/` 目录，请一并提供给 Agent。该 Skill 建立在 `narraleaf-make-game` 之上：

| 参考章节 | 用于 | 文件 |
| --- | --- | --- |
| 语句映射 | 编写转换逻辑 | `references/statement-mapping.md` |
| 角色与配音 | 确定角色阵容 | `references/characters-and-voice.md` |
| 位置与 ATL | 舞台布置 | `references/positions-and-atl.md` |
| 素材与媒体 | 资源导入 | `references/assets-and-media.md` |
| 界面 | 重建界面 | `references/interface.md` |

> Ren'Py 迁移功能仍处于测试阶段。Agent 应在交接说明中列出其未能对齐的全部差异。

## 三、交付物

交付给 Agent 的内容为两项：

1. **游戏源码**——原 Ren'Py 工程（`game/` 及其脚本与素材）；
2. **迁移补充包**——[[导出补充包]]生成的 `<游戏名>-ren2leaf/` 文件夹。

Agent 会先读补充包中的 `README.md`，再按 Skill 的方法推进。补充包中标为**迁移者**的行是既定决定，标为**扫描**与**引擎**的行是证据，Agent 仍会自行复核。

Agent 接入 NarraLeaf Studio 的相关事宜，请参阅官方文档：<https://www.narraleaf.com/zh/docs/studio/agent>

## 四、补充包之外的部分

下列内容不在补充包内，交付时宜一并说明：

- `.rpa` 归档与仅存字节码的 `.rpyc` 不作解包，其中的脚本与界面不在补充包内；
- 素材只核对存在性、格式与重复，不读取内容：图像尺寸与透明边、音频时长与响度、视频帧率均不在检查范围；
- ATL 动画只统计用在何处，不解析其内容；
- 一个立绘 tag 下仅差属性的多条定义，具体哪一行用哪一条，须运行时方可确定。

补充包第 9 节逐项列出了本工具没有检查的内容。

---

遇到问题请查阅[[故障排查]]。
