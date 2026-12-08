# Rainmeter 桌面待办

在桌面皮肤里添加、编辑、勾选和删除任务。清单自动保存在本机。

## 安装

双击 [DesktopTodo_1.2.rmskin](DesktopTodo_1.2.rmskin)，在 Rainmeter Skin Installer 中选择安装。安装完成后会加载皮肤。这个版本可以覆盖安装，现有待办会保留。

### 手动安装

1. 将整个 `DesktopTodo` 文件夹复制到 Rainmeter 的 `Skins` 文件夹。默认位置是 `文档\Rainmeter\Skins`。
2. 右键点击系统托盘的 Rainmeter 图标，选择「刷新全部」。
3. 打开 Rainmeter 管理窗口，展开 `DesktopTodo`，双击 `Todo.ini` 加载。

皮肤使用 Rainmeter 自带的 InputText。皮肤位置可以选「普通」或「置顶」。Rainmeter 的「始终置顶」（Stay Topmost）会影响输入框获取焦点。

## 让 150% 缩放下的文字更清晰

Rainmeter 4.5 会被 Windows 以位图方式放大。在本机 150% 缩放下，原来的 388 × 476 画面被放大到了 582 × 714，文字边缘会变软。

1. 找到 Rainmeter 的 `Rainmeter.exe`。默认位于 `C:\Program Files\Rainmeter`。
2. 右键打开「属性」，进入「兼容性」→「更改高 DPI 设置」。勾选「替代高 DPI 缩放行为」，下拉选择「应用程序」，然后重启 Rainmeter。这项设置会影响同一 Rainmeter 实例中的其他皮肤。
3. 右键待办皮肤，选择「布局大小：150%」。皮肤会直接绘制成 582 × 714 像素。若想用更小的尺寸，可以选回「布局大小：100%」。

## 使用

- 皮肤自动跟随 Windows「设置 → 个性化 → 颜色」里的浅色或深色模式。如果 Windows 使用「自定义」，皮肤跟随「默认应用模式」。正在输入任务时，会等保存或取消后再换色。
- 点击「添加任务」或已有任务的文字，直接在皮肤内输入。按 **Enter** 保存，按 **Esc** 取消。
- 点击左边方框切换完成状态。
- 点击「添加任务」右边的「编辑」，按住任务右侧的 **≡** 并拖到目标行，松开鼠标即可保存顺序。拖动时可以用滚轮翻页。
- 编辑模式下，点击任务左边的 **×** 删除，页脚的「撤销」可恢复最近删除的任务。点击「完成」退出编辑模式。
- 每页显示 6 项。使用页脚箭头或鼠标滚轮翻页。单条任务最多 240 个字符。

任务首次保存后会生成 `DesktopTodo\@Resources\Tasks.txt`。备份或迁移时可以复制这个文件，恢复前先卸载皮肤。相同目录中的 `Tasks.txt.bak` 保存上一个版本，主文件无法读取时皮肤会尝试读取备份。

如果皮肤目录包含中文或其他非 ASCII 字符，皮肤会将任务保存到 Rainmeter 设置目录中的 `DesktopTodo-tasks.txt`。如果设置目录路径也包含这类字符，请在 `Todo.ini` 的 `TaskDataPath` 中填写一个已有的纯 ASCII 目录下的完整文件路径，例如 `D:\RainmeterData\Tasks.txt`，然后刷新皮肤。
