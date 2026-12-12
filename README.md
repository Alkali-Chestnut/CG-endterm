# 烟花粒子系统 · Fireworks

中山大学《计算机图形学》期末大作业 · 选题 3「实现烟花粒子系统」

使用 **OpenGL 3.3 Core + GLFW + GLAD + GLM** 实现。烟花完全在 CPU 上模拟，
每轮自动随机发射 1–3 发不同样式的烟花；爆炸中心会产生同色点光源照亮地面，
再经过 HDR 辉光后处理。程序不含 HUD、不需要命令行参数，只保留鼠标移动视角。

![烟花演示](demo/02_bursts.png)

## 功能

- **CPU 粒子系统**：位置、速度、颜色、寿命、阻尼、重力都在 CPU 上更新，
  GPU 只负责实例化绘制。
- **烟花形态**（每轮随机）：Peony 牡丹、Willow 柳树、Ring 环形、
  Chrysanthemum 菊花。
- **递归烟花**：新增一种"多重爆裂"烟花。球体炸开后约 1/8 的星火带引信，
  飞到一半时在各自位置二次炸裂；子代中约 10% 会再递归一次，形成层层绽放
  的小簇。同时最多保留 2 朵，控制粒子预算。
- **黑夜天空盒**：程序化生成带星星的 cubemap，天空渐变在着色器中计算。
- **球面地面**：地面是半径 8000 的巨大球体的外表面，只渲染简单的深色地面
  颜色，远处与地平线雾融合。
- **烟花光照**：每次爆炸在中心创建一个与烟花同色的点光源，亮度随寿命平方
  衰减，熄灭后删除；地面使用 Blinn-Phong 光照。
- **辉光**：场景渲染到 `RGBA16F`，半分辨率亮度提取 + 可分离高斯模糊 +
  ACES 色调映射。
- **爆炸音效**：启动时程序化合成 Boom 和两层递归音色，由自写的 `waveOut`
  软件混音器播放。多个爆炸可以自然叠加，新爆炸会把仍在响的旧爆炸短暂压低
  （ducking）；递归烟花每层只打一声——第一层低沉圆润，第二层更短更干——
  不同烟花的同层声音再通过混音器叠在一起（无需音频素材）。
- **自动演出**：每 1.4–2.6 秒随机发射一轮，每轮 1–3 发，同时最多 5 发火箭。

## 操作

程序启动后自动播放，不需要任何操作：

| 输入 | 功能 |
| --- | --- |
| 鼠标左键拖动 | 旋转视角 |
| 滚轮 | 拉近 / 拉远 |

关闭窗口即退出。没有其他键鼠操作。

## 构建

需要 Windows 64 位、Visual Studio（含 C++ 桌面开发）和 CMake ≥ 3.20。
所有依赖已放在 `third_party/`，构建不需要联网。

在 Visual Studio 的“x64 Native Tools Command Prompt”中执行：

```bat
cmake -S . -B build -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

或者使用本机默认的 Visual Studio 生成器：

```bat
cmake -S . -B build -A x64
cmake --build build --config Release
```

Release 可执行文件会直接输出到 `release\fireworks.exe`。

## 运行

```bat
release\fireworks.exe
```

`release/` 中只需要这一个 exe：GLFW 和 C/C++ 运行库都采用静态链接，
不依赖 VC++ Redistributable 或其他 DLL。

## 目录结构

```
endterm/
├─ CMakeLists.txt
├─ README.md
├─ code/
│  ├─ main.cpp          # 窗口、相机、粒子、烟花、天空、地面、后处理
│  ├─ audio.h           # 混音器接口
│  ├─ audio.cpp         # waveOut 软件混音器 + 程序化音效
│  └─ shaders.h         # 所有 GLSL 源码（字符串常量）
├─ third_party/
│  ├─ glfw/             # GLFW 3.5.1 头文件 + Release x64 静态库
│  ├─ glad/             # glad 0.1.36 生成的 OpenGL 3.3 Core 加载头
│  └─ glm/              # GLM 0.9.9.8 头文件
├─ release/
│  └─ fireworks.exe
└─ demo/
   ├─ 01_ring.png
   ├─ 02_bursts.png
   ├─ 03_pink.png
   ├─ 04_recursive.png
   └─ fireworks_demo.mp4
```

## 实现概要

**粒子与烟花**：`Particle` 保存位置、速度、颜色、尺寸、寿命、阻尼和重力；
每帧用半隐式欧拉积分并移除寿命耗尽的粒子。火箭在重力下上升，到达最高点时
按随机类型炸开，不同形态使用不同的速度分布、颜色、寿命和重力参数。
火箭飞行时持续留下短的拖尾粒子。

**递归烟花**：`Particle` 另外带一根 `fuse`（引信）和剩余递归层数
`splitGen`。引信烧完时父粒子被消耗，它的位置、速度、颜色先记入一个
`pending` 列表；遍历结束后再统一生成 20–28 颗子星火。子代继承 35% 母速度
并混入金色，约 10% 的子代带下一层引信。"先收集、后生成"既避免了遍历中
`push_back` 导致的 vector 失效，也保证新粒子不会在同一帧被再次处理。

**渲染**：场景先画到 `RGBA16F` 的 HDR 帧缓冲：先画全屏天空（由逆视图投影
矩阵反投影出视线方向并采样 cubemap），再画球面地面，最后用实例化 billboard
加法混合绘制粒子。粒子顶点着色器会在视图空间沿速度方向拉伸，让火花呈现
拖影。之后做半分辨率亮度提取，横向和纵向两次 9-tap 高斯模糊，最后合成、
ACES 色调映射和 gamma 编码到窗口。

**地面**：球心在 `(0, -8000, 0)`，半径 8000，摄像机位于球顶上方。只保留
简单的深色底色和一点环境光，点光源按 `1/(1+0.05d+0.004d²)` 衰减并做
Blinn-Phong 高光；距离较远时混入地平线雾色，避免出现硬边。

**音效**：不再使用 `PlaySound`（同一时刻只能播一个声音）。[audio.cpp](code/audio.cpp)
用 `waveOut` 维护一条 44100 Hz 立体声输出流（8 个 256 帧缓冲），每个声音是
一个独立声部：预渲染的 Boom 与两层递归音色按各自的包络、音高和等功率声像
相加，`tanh` 软限幅防止叠加削波。新爆炸触发时，仍在响的旧爆炸会被压低到
62% 并保持 150 ms，再平滑恢复。

递归烟花不再铺一层连续的噼啪噪声：每个壳层只发一次声音，由 `splitGen`
区分——第一层是 1.30 s 的低沉圆润爆音（低频 thump + 带限噪声 + 5 个软爆点），
第二层是 1.10 s 的低沉短答（92–97 Hz thump + 280–1200 Hz 带限噪声 +
5 个中低频软爆点）。`shellId` 保证同一朵烟花的同一层只响一次，而不同烟花
的同层声音仍然通过混音器自然叠加。

## 第三方库与许可

| 库 | 版本 | 用途 | 许可 |
| --- | --- | --- | --- |
| [GLFW](https://www.glfw.org/) | 3.5.1 | 窗口、输入、OpenGL 上下文 | zlib |
| [GLAD](https://glad.dav1d.de/) | 0.1.36（gl=3.3 core） | OpenGL 3.3 函数加载 | MIT / CC0 |
| [GLM](https://github.com/g-truc/glm) | 0.9.9.8 | 向量、矩阵、投影数学 | MIT / Happy Bunny |

## 演示

- `demo/01_ring.png`、`demo/02_bursts.png`、`demo/03_pink.png`：
  从演示视频中截取的画面。
- `demo/04_recursive.png`：递归烟花二次绽放时的画面。
- `demo/fireworks_demo.mp4`：16 秒、1280×720 的实时录屏（录制于加入递归
  烟花与混音器之前）。

## 代码导读

[`docs/代码导读.md`](docs/代码导读.md) 按数据流逐段解释 `main.cpp` 和
`shaders.h` 的结构、公式与修改入口，方便复习和答辩；它不是提交要求的文件。
