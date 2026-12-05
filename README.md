# Petrel 井资料整理技能

这组 Codex 技能帮助将用户提供的资料整理成 Petrel 井头、井斜、井轨迹、测井曲线和分层底深导入文件。

| 技能 | 用途 |
| --- | --- |
| dizhen | 综合协调以下五个技能 |
| daotou | 井头与井口坐标 |
| jingxie | 井斜：Well、MD、AZIM、INCL |
| jingguiji | 井轨迹：MD、DX、DY、TVD |
| cejing | 测井曲线 LAS |
| fenceng | 地层底深 |

## 安装到 Codex

需要 Node.js 和 npm。把下面的仓库地址替换成这个项目的实际 GitHub 地址，在终端执行：

```powershell
npx skills add https://github.com/你的用户名/你的仓库名 --skill '*' -a codex -g --copy -y
```

请安装全部六个技能：`dizhen` 需要同目录下的其余五个技能。公开仓库可供其他人直接访问；私有仓库需要相应 GitHub 访问权限。已有同名技能的用户请先备份原有版本，安装可能覆盖同名文件。安装后重启 Codex 或开始新的会话以识别技能。

也可以把仓库地址发给 Codex，并要求：“使用 skill-installer 安装这个仓库的 skills/dizhen、skills/daotou、skills/jingxie、skills/jingguiji、skills/cejing、skills/fenceng 六个技能。”

## 使用

在 Codex 中输入：

```text
使用 dizhen 整理我提供的 Petrel 井资料。
```

也可单独调用某个技能。综合处理时成果按“井头、井斜、井轨迹、测井曲线、分层”分别存放。中文井名默认转换为拼音首字母缩写；缩写冲突时，对冲突井采用全拼。始终核查井名映射、输入单位、基准、地层层序和最终文件；是否适用于实际资料及 Petrel 版本需自行验证。

## 说明

这些技能包含针对特定导入样例的格式约定，不附带用户的实际井数据或原始样例文件。使用者应先确认格式与自己的 Petrel 项目一致。技能只提供工作说明，不包含 Petrel 软件，也不能代替专业审核。
