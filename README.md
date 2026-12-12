<div align="center">

# 谢同学 · xie952

**用代码做「看得见的东西」。**

一个纯程序化生成的 3D 世界，一个数据驱动的游戏主页。<br>
共同点：不靠素材堆，靠算法和工程把它做出来。

</div>

---

## 🏕 Hollow Creek · 林间小屋

> 双击就能跑在浏览器里的实时 3D 场景。秋日暮色，林间空地，一间亮着灯的木屋。

**0 张图片、0 个模型文件、0 个网络字体。**
木屋的每一块木板、森林里的每一棵树、天空的每一层色阶、火焰的每一缕烟，全部在运行时由代码生成。

[![Hollow Creek 林间小屋](https://raw.githubusercontent.com/xie952/Hollow-Creek/main/shots/render-wide.png)](https://github.com/xie952/Hollow-Creek)

`Three.js` · `WebGL 2` · `程序化贴图` · `自定义着色器` · `景深 / Bloom / ACES 调色` · `实例化渲染` · `esbuild`

**看点**：单文件 IIFE 打包，`file://` 直接打开无需服务器；2048 阴影贴图 + PMREM 环境反射 + 指数雾构成空气透视；帧率不足时自动降 DPR、关景深、降 Bloom。

→ **[仓库 · 直接双击 `index.html` 即可运行](https://github.com/xie952/Hollow-Creek)**

---

## ⚔ 永劫无间 · 个人战绩主页

> 一个非官方的单页滚动个人站：战绩、常用英雄、武器与魂玉搭配、征神进度、招募入口。

[![永劫无间个人主页](https://raw.githubusercontent.com/xie952/yongjie-homepage/master/public/hero-poster.webp)](https://github.com/xie952/yongjie-homepage)

`React 18` · `Vite 6` · `GSAP ScrollTrigger` · `Lenis` · `motion` · `Vitest 断言验收`

**看点**：全站数据收敛在**一个** `stats.js` 里，换数据不用碰组件；水墨加载屏内联在 `index.html`（搬进 React 会自己闪白）；卡片 3D 翻面、磁性按钮、AnimatedList / MagicBento 全部内联实现，零新增运行时依赖。

→ **[仓库](https://github.com/xie952/yongjie-homepage)**

---

## 我在做什么

```
程序化生成   几何与贴图不用素材，用数学和 Canvas 现场算出来
渲染管线     自己接后处理链，调色调到"像电影截图"而不是"像网页"
动效工程     一个元素只有一个 transform 源；滚动不 setState
性能        先量再改：DPR 自适应、实例化、剪影替身、离屏视口暂停
验收         无头浏览器逐帧取证，用像素坐标和 RGB 值证明改对了
```

## 技术栈

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL_2-990000?style=flat-square&logo=webgl&logoColor=white)
![React](https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite_6-646CFF?style=flat-square&logo=vite&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

<div align="center">

**两个项目都是单人从 0 写到能跑、能看、能量。**<br>
如果你也对「用代码画出东西」感兴趣，欢迎提 Issue 聊。

</div>
