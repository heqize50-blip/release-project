# MediaPipe TouchDesigner

一个基于 TouchDesigner 和 MediaPipe 的交互视觉项目，包含人脸、手部、姿态、物体追踪、图像分割与图像分类等可复用组件。

## 基本信息

- **运行环境：** TouchDesigner
- **核心依赖：** MediaPipe
- **主工程：** `MediaPipe TouchDesigner.toe`
- **组件目录：** `toxes/`

## 在线演示

无需安装即可访问网页版演示：[Hand Frame Live](https://hand-frame-live.heqize50.chatgpt.site/)。

## 下载项目

在 GitHub 项目页面点击 **Code**，选择 **Download ZIP** 下载并解压。

如果使用 Git 下载，请先安装 Git LFS，再运行：

```powershell
git lfs install
git clone https://github.com/heqize50-blip/release-project.git
```

## 使用方法

1. 安装与本项目兼容的 TouchDesigner。
2. 使用 TouchDesigner 打开 `MediaPipe TouchDesigner.toe`。
3. 在 `toxes/` 中导入或参考所需模块，例如 `face_tracking.tox`、`hand_tracking.tox` 或 `pose_tracking.tox`。
4. 按需要配置摄像头输入及 MediaPipe 相关参数。

## 目录说明

- `MediaPipe TouchDesigner.toe`：主项目文件。
- `toxes/`：可复用的 TouchDesigner 组件。
- `Backup/`：本地历史备份，不纳入版本库。

## 版本控制说明

大型 `.tox` 文件通过 Git LFS 管理；克隆后请确保已安装 Git LFS。
