# 手势互动 Demo（复制即用）

## 怎么用

1. 把整个文件夹复制到任何地方（路径随意，不要只拷 index.html）。
2. 双击 `启动手势demo.bat`（需要电脑装了 Python；没有的话在该目录执行任意静态服务器也行）。
3. 浏览器打开 http://localhost:8123/index.html
   - **键盘 1-7** 或屏幕左侧按钮区之外的按键切动作（1待机 2走路 3跳跃 4挥手跳舞 5打招呼 6兴奋 7起身）
   - 点「开启摄像头」后可用手势（MediaPipe Hands，需要联网加载识别库）：
     握拳=待机　1根=走路　2根=跳跃　3根=挥手跳舞　4根=打招呼；没识别到手自动回待机
   - 开场自动先播一遍「打招呼」，播完回待机

## 为什么必须用 localhost 打开

摄像头权限 + ES Module 都不允许 `file://` 双击打开；`启动手势demo.bat` 就是起一个本地 http 服务器。
浏览器必须用 Chrome / Edge（需要 WebGL + 摄像头权限）。

## 文件

- `index.html`：页面 + three.js 场景 + 手势逻辑
- `vendor/`：three.js 0.160 本地副本（three.module.js、GLTFLoader、BufferGeometryUtils），**不依赖外网 CDN**
- `models/qban_7动作.glb`：v7 人物模型（7 个动作合并版）
- `启动手势demo.bat`：一键起本地服务器并打开页面

## 换自己的模型

把 `models/qban_7动作.glb` 替换成同名的「单文件多动画」glb 即可；动画名需是 7 个中文动作名。
需要不同动作？见上一级 `01_7个动作_分开/`。
