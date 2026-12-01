# Small Magic · 手势魔法

在浏览器里用摄像头和手势放法术的小游戏。整个游戏只有一个 HTML 文件，不用安装，打开就能玩。

**在线试玩 →** https://qiankuanggg-eng.github.io/small-magic/

▶ [演示视频](media/demo.mp4)

| | |
|---|---|
| ![Cleave](media/cleave.jpg) | ![Kun](media/kun.jpg) |
| ![Storm Wolf](media/wolf.jpg) | ![Shibuya 3D](media/shibuya3d.jpg) |

## 怎么玩

**摄像头手势**（电脑或 iPad，需要允许摄像头权限）

- **斩切 Cleave**：抬起手 → 食指指向，调出切线 → 捏合拇指和食指画切线 → 拖动后松开，完成切割
- **狐狸手势**：召唤水墨鲲
- **握拳保持 0.3 秒**：召唤雷暴巨狼，吞掉整张地图

**鼠标**：左键拖动画切线，松开施法；数字键 1–0 切换法术；R 重置，P 切换场景

**触屏**（手机 / iPad）：单指拖动画线或点按施法，双指转动视角，右上角 SCENE 按钮切换场景

## 场景

村庄、夜晚的涩谷街头，以及用 Tripo 生成的涩谷 3D 模型。模型可以被真实切开、炸碎、吞噬。

## 技术

- Three.js：渲染、自制刚体与碎裂物理、BatchedMesh 模型切块
- MediaPipe Hand Landmarker：识别 21 个手部关键点，配合 One Euro 滤波和预测
- 自定义漫画后期：网点、排线、描边，以及撕纸转场
- Web Audio：实时合成音效，并叠加采样

> 注：演示视频为离线录制，画面里的手势由模拟的手部关键点驱动。

© Qiankuan Gu
