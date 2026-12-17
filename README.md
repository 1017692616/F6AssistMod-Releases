# F6AssistMod · 记菜器

[下载最新正式版](https://github.com/1017692616/F6AssistMod-Releases/releases/latest) · [全部版本](https://github.com/1017692616/F6AssistMod-Releases/releases)

进入关卡后按 **F6** 打开记菜器和菜单设置。每个关卡的设置会单独保存。

### 记菜器
- 用图片查看本关菜谱。待上订单会置顶高亮，本轮已上过的菜会从列表中移除。
- 可以按分类或 1–4 号位分组，只看自己负责的菜。支持调整显示位置、缩放和不透明度。

### 主机菜单与镜头
- **仅主机**可按号位选择本关会出的菜，并指定前 N 道订单要排除哪些菜。
- 默认用方向键移动镜头，滚轮缩放，按 **L** 切换镜头锁定，按 **左 Ctrl + L** 恢复默认视角。

### 1.0.3 升级说明

记菜器使用独立的插件标识 `com.lianying.f6assistmod`，解决了与喷气背包共用 GUID 的问题。首次启动会读取旧配置中的记菜器和镜头设置。

### 安装独立版

退出游戏，移除本机的旧合并版和同名旧插件。安装 BepInEx 5 后，把下载的 DLL 放入游戏目录下的 `BepInEx/plugins/OC2F6AssistMod`。校验文件仅供核对，无需安装。

记菜器和镜头功能需登录 Steam 并联网验证。需要削减回拽时可另装[削减回拽](https://github.com/1017692616/Preduction-Releases/releases/latest)。
