在main.js中，增加以下代码：

// 这是一行全局配置！为了让弹出层能随着页面上滚动而移动， 那么监听所有的scroll事件，避免停留在原处。
`import PopupManager from '@huawei/tiny-vue-renderless/common/deps/popup-manager'`

`PopupManager.globalScroll = true`

组件正常使用即可！不需要有变化



