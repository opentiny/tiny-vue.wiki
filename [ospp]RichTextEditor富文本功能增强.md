## 启动和验证

```
git clone git@github.com:opentiny/tiny-vue.git
git checkout ospp-2024/003-rich-text-editor-enhancement
pnpm i --registry=https://registry.npmmirror.com
pnpm site
```

访问：http://localhost:3101/，进入 RichTextEditor 组件的 demo。

验证功能点：
- 工具栏
- 表格
- 粘贴
- 斜杆菜单
- 浮动菜单（选择文本之后出现浮动菜单工具栏）
- 协同编辑
- E2E测试用例
- API/Demo文档

还需要验证之前的功能是否受到影响。

## 发布 alpha 版本验证

在 Vite+Vue3+TinyVue 和 Webpack(VueCLI)+Vue2+TinyVue 项目中安装和使用。

## 问题

## 后续优化点
