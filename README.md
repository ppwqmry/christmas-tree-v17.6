# christmas-tree-v17.6

Grand Luxury Tree v17.6.5 —— 单文件 3D 蓝色粒子圣诞树网页，纯 `index.html`，无需构建、无需后端，直接托管即可访问。

![预览](preview.png)

## 在线地址

GitHub Pages 启用后访问：`https://<用户名>.github.io/christmas-tree-v17.6/`

## 功能

- **3D 粒子圣诞树**：Three.js 渲染冰蓝光点堆叠树体，带呼吸光晕与飘雪粒子
- **场景定制**：祝福语录文字、字体风格（书法/衬线/字体库）、字号与颜色、背景音乐与音量
- **粒子控制**：装饰密度、星尘密度、雪花数量/大小、下落速度，支持一键重置场景
- **交互中控**：`SPACE` 聚合、`Z` 散开、`X` 抓取照片、方向键控制旋转
- **资源管理**：上传自定义照片、管理照片、上传背景音乐、隐藏桌面 UI
- **摄像头手势控制**：允许摄像头权限后可用手势操控（页面右下角显示连接状态）
- **全屏显示 / 隐藏界面**：右上角按钮，适合投屏或当作桌面摆件

## 本地运行

```bash
# 直接双击 index.html 也能打开，但 ES Module 会被浏览器拦截，建议起个本地服务
python3 -m http.server 8765
# 浏览器访问 http://127.0.0.1:8765/index.html
```

## 依赖

- Three.js `0.160.0`，通过 importmap 从 jsDelivr CDN 加载，首次打开需联网
- 字体通过 Google Fonts 加载，网络不通时会回退到系统字体

## 配色

主页当前为蓝色（冰蓝）主题：粒子树 `#7cc3ff`、深海军蓝装饰块 `#14314f`、青蓝点缀 `#4fe0ff`、雾蓝飘雪 `#e6f4ff`，UI 同步为蓝色系。

同目录保留了两份历史配色，需要时覆盖 `index.html` 即可切换：

- `index.gold.bak.html`：金色原版
- `index.pink.bak.html`：粉色版

## 来源

页面源码取自 GitHub 开源仓库 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（源自一份飞书文档中流传的 v17.6.5 版本），原样保留单文件结构，仅补充本 README 与 Pages 相关配置。