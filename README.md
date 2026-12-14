# AURA NOEL · 3D 冰晶极光圣诞树 (CrystalNoel3D)

> **纯单文件 · 零依赖 · 离线秒开** 的 3D WebGL2 HDR 冰晶圣诞树互动网页应用。
> 50,000 颗超细冰川蓝钻石粒子 × 7 层羽状松枝雕塑 × 开场双连冰面水漂动画 × 5 套极光主题 × 3D 悬浮照片墙 × 隔空手势控树 × 一键导出专属离线贺卡。

![冰晶蓝实机预览](docs/preview_ice.png)

| 香槟星光金主题 | 极光玫瑰 · 星河炸散互动 |
|---|---|
| ![香槟金](docs/preview_gold.png) | ![星河散开](docs/preview_galaxy.png) |

---

## ✨ 豆包电脑版（工作模式）一句话自动部署

在豆包电脑版切换至 **工作** 模式，直接发送下面任意一句即可自动拉取并创建桌面快捷方式：

```text
豆包你好，帮我安装GitHub上的https://github.com/Chiu1st/CrystalNoel3D并创建桌面快捷方式
```

或者简洁版：

```text
帮我把 github 上 Chiu1st 的 CrystalNoel3D 部署到桌面并打开
```

也可以顺手让豆包帮你定制专属名字：

```text
帮我把 github 上 Chiu1st 的 CrystalNoel3D 下载到桌面，把祝福语改成“Merry Christmas, 小美”并打开
```

---

## 🤖 AI Agent / 自动化工具运行指南（极速 1 秒启动）

本项目为 **零构建、零第三方依赖、纯静态单文件 HTML**（无需安装 Python、Node.js 或任何依赖包）：

1. 克隆或下载仓库到本地目录（例如桌面 `CrystalNoel3D`）：
   ```bash
   git clone https://github.com/Chiu1st/CrystalNoel3D.git
   ```
2. 直接使用系统默认浏览器打开 `index.html`（Windows 也可直接运行 `一键打开冰晶圣诞树.bat`）：
   - Windows: `start "" "CrystalNoel3D\index.html"`
   - macOS: `open "CrystalNoel3D/index.html"`
3. （可选）如需修改默认主/副标题或默认主题（`0` 冰晶蓝 / `1` 香槟金 / `2` 玫瑰粉 / `3` 极光绿 / `4` 星夜紫），只需修改 `index.html` 中的 `<script id="embedded-config" type="application/json">...</script>` 字段即可。

---

## 🎮 核心玩法与快捷键

- **水漂破冰开场**：打开即自动播放「双连冰面水漂涟漪 → 螺旋流光盘旋 → 树顶超新星炸裂点亮 7 层冰晶圣诞树 → 光笔手写 `Merry Christmas`」
- **✦ 添加照片**：上传 1~12 张合照，自动生成发光 3D 水晶相框环绕圣诞树，点击任意照片放大预览
- **🖐 隔空手势**：开启摄像头，张开五指粒子炸散成 3D 漫天星河、握拳瞬间凝聚回圣诞树、挥手 360° 旋转视角（无网环境自动切换离线体感模式）
- **≡ 主题与音乐**：5 套电影级极光配色一键流转；内置 Web Audio 水晶风铃音效，也支持导入本地 MP3 实现**低音鼓点实时律动**
- **</> 导出专属贺卡**：把当前配色、自定义名字祝福语和上传的照片完整打包成一个独立 `.html` 单文件贺卡，直接发给朋友/对象双击即看
- **快捷键**：`R` 重播开场 · `1`~`5` 秒切 5 种极光主题 · 长按 `空格` 星河散开 · `H` 隐藏界面纯净全屏
