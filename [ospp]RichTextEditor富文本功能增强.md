任务清单：https://github.com/orgs/opentiny/projects/6/views/1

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

1. 默认情况下，不应该开启选中文本之后的气泡菜单功能，参考Demo【基本用法】

![image](https://github.com/user-attachments/assets/135f29a6-fc5c-472f-a435-cd346c2ca0b7)


2. 行内代码样式不好看，应该在内容左右增加一些间距

![image](https://github.com/user-attachments/assets/a1e150b9-995d-4820-8b1a-770b5c8f3a90)

3. 代码块语言下拉框样式比较丑，需要优化

![image](https://github.com/user-attachments/assets/15804e70-4d66-4d0d-bc5a-c55ee9d2a9ab)

4. 代码块高亮样式不好看，行间距太小，有点挤

5. 工具栏按钮顺序不合理，建议参考业界富文本进行优化

![image](https://github.com/user-attachments/assets/6778b9f1-ee15-4a69-a48b-257ebccdf818)

6. 鼠标移到工具栏按钮上，缺少文字提示

7. 工具栏按钮取消超链接不需要，因为超链接再次点击就是取消超链接，功能上存在重复

8. 工具栏中的下拉列表（包括标题、字号、行距等）不好看，建议参考TinyVue组件的Select进行优化

![image](https://github.com/user-attachments/assets/b57203cf-fa4e-4214-964c-b89169d2f958)

Select: https://opentiny.design/tiny-vue/zh-CN/smb-theme/components/select

9. 没法对选中的内容设置字号，现在是会整行设置字号

## 后续优化点
