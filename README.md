# 深渊骑行者 · ABYSS RIDER

一款打开网页就能玩的海底飞行器游戏。你穿上水肺装备，跨上一台 2.2 米长的八推进器 ROV，从珊瑚礁盘一路穿越沉船峡谷，下潜到深渊热泉区。

单文件实现：全部模型、贴图、音效在运行时程序化生成，不依赖任何外部资源，也不联网。

![桌面](screenshot-desktop.jpg)

## 开始玩

- **在线**：开启 GitHub Pages 后访问仓库对应的网址，根路径即游戏。
- **本地**：直接双击 `index.html`，或用任意静态服务器打开（不需要构建）。

需要支持 WebGL2 的浏览器（Chrome / Edge / Safari 15+ / Firefox 新版）。

## 操作

| 电脑 | 手机 |
| --- | --- |
| `W` / `S` 油门、倒推 | 左摇杆上下 = 油门 |
| `A` / `D` 转向（同时侧倾） | 左摇杆左右 = 转向 |
| `Space` 上升、`Ctrl` 下潜 | 右摇杆上下 = 升潜 |
| `Shift` 冲刺（消耗推进能量） | `BOOST` 按钮 |
| 鼠标右键拖动环视 | 手指拖动画面环视 |
| `R` 复位、`Esc` 暂停 | 屏幕右缘 ⏸ 按钮暂停 |

页面收到触摸事件会自动切到双摇杆布局，接回键盘后自动切回键鼠布局。

## 内容

- **八推进器 ROV**：两具尾部主推负责前进，两具横向推进器负责侧移与转向，四条腿上的垂直推进器负责真正的上浮 / 下潜 —— 可以原地升沉、横移、悬停。
- **10 座顺序导航门环**，航线穿过三个深度层：0–20 m 珊瑚礁盘、20–60 m 沉船峡谷、60 m 以下深渊热泉区。雾色、光照、焦散随深度连续变化。
- **氧气与推进能量**双资源：越深消耗越快，沿航线有补给。
- 头顶能看到 Snell's window（随深度收缩的天窗），阳光以体积光柱的形式斜射下来。
- 三档画质（高画质 / 均衡 / 流畅），并带自适应分辨率兜底。

## 技术

- Three.js r187，单 HTML 内联打包，`index.html` 约 690 KB（gzip 后约 180 KB）。
- 资产全程序化：船体拉丝金属与板缝由 canvas 绘制；沙地有运行时生成的 albedo 与法线贴图；岩石用噪声位移 + 顶点色。
- 焦散通过 `onBeforeCompile` 注入 GLSL；水下雾为按深度插值的 `FogExp2`；后处理为自写 bloom / 色差 / 暗角 / ACES / 胶片颗粒 + 径向采样的 god-ray。
- 粒子与植被（碎石、珊瑚、海带、鱼群、气泡）走 `InstancedMesh` / `Points`；八具推进器的叶轮与尾焰也是实例化逐帧写矩阵。
- 载具专用三点光放在独立 layer 上，只照亮载具本身，不会把周围地形打爆。

实测：Apple M1 Pro / Chrome，1440×900 稳定 120 fps、约 180 draw call、24 万三角面。

## 部署到 GitHub Pages

```bash
cd abyss-rider-site
git init -b main
git add .
git commit -m "Abyss Rider: underwater vehicle game"
git remote add origin git@github.com:<你的用户名>/abyss-rider.git
git push -u origin main
```

推送后在仓库 **Settings → Pages** 里选择 `main` 分支、目录 `/ (root)`，保存后访问：

```
https://<你的用户名>.github.io/abyss-rider/
```

如果仓库名直接叫 `<你的用户名>.github.io`，则访问 `https://<你的用户名>.github.io/`。
`.nojekyll` 已放在目录里，用来跳过 Jekyll 处理。

## 说明

模型是程序化低多边形 + PBR，走写实风格化路线：没有扫描级材质与骨骼动画，驾驶员为分段刚体；生物只有鱼群、鲸鱼剪影与静态珊瑚。单机竞速，无联网与存档上传。
