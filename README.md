## Tr存档转换

在线使用：https://yimu889.github.io/tr-converter/

## 功能

- 心动与国际服之间的 `.wld`、`.map` 和 `.plr` 双向转换。
- `config.json` `"Language"` 改 `7`（切换简体中文）。

**注意事项**

- 转换只会生成带 `XD_` / `IS_` 前缀的新文件，不会改动原存档（替换 `config.json` 时建议先备份并删除原文件，避免 iOS「文件」App 自动改名为 `config.json 2` 导致游戏无法识别）。
- 跨服或跨版本导入时，因版本号差异、国服专属数据或角色名敏感词校验规则不同，可能出现部分高版本物品丢失或提示需要重命名的情况，属游戏本身机制。

## 致谢

- 转档的想法受 **akihofuyuka** 的 [签名互转页](https://akihofuyuka.github.io/terraria-guide/map-converter.html) 启发，本工具代码为重写并扩展。
- 界面中的树图标与物品图标取自 [Official Terraria Wiki](https://terraria.wiki.gg/)，原游戏本体与美术素材版权归 **Re-Logic** 所有。
- 图标与场景图构建阶段借助了开源工具 [jenissimo/unfake.js](https://github.com/jenissimo/unfake.js)（MIT）做调色板量化（运行时无外部依赖）。
- 存档版本号识别、世界分段指针 / Footer 完整性校验及 `.plr` 加密结构参考了社区公开的泰拉瑞亚存档格式规范（[Official Terraria Wiki](https://terraria.wiki.gg/)、[TEdit](https://github.com/TEdit/Terraria-Map-Editor) 等），相关实现均为独立编写。
- 感谢泰拉瑞亚玩家与开源社区的分享资料。

## 使用说明与声明

- 本工具为非官方玩家自制交流作品，与 Re-Logic 及心动网络（XD Inc.）无关联。
- 本项目采用自定义「非商免费许可」（All Rights Reserved + 免费个人非商使用授权），仅限非商业用途免费使用，详见 [LICENSE](./LICENSE)。
