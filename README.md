# 货运界面原型

这是基于 Figma 设计稿整理的 13 个物流/货运相关界面原型。

## 打开方式

直接双击 `index.html`，或者在当前目录启动一个本地静态服务后访问。

部署到 Vercel 时，请保持当前目录结构不变，尤其是 `screens/` 文件夹必须和 `index.html`、`app.js` 放在同一层级。

## 已实现内容

- 13 个界面的纯手机比例预览
- 热区跳转与按钮流程联动
- 长页面上下滚动
- 图片资源多路径兜底，适配本地静态访问和 Vercel 部署
- `window.logisticsPrototype` 全局跳转 API

## 控制台可用接口

```js
window.logisticsPrototype.navigateTo("match-driver-whole");
window.logisticsPrototype.getCurrentScreen();
window.logisticsPrototype.toggleGuides(true);
window.logisticsPrototype.registerActionHandler("invoice", (ctx) => {
  console.log("invoice", ctx.currentScreen.slug);
});
```
