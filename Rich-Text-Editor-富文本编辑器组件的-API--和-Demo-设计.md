
- props
- events
- methods
- slots

## API 设计

props

| 名称 | 类型 | 默认值 | 描述 |
| -- | -- | -- | -- |
| v-model | string | '' | 富文本编辑器内容，是一段 HTML 字符串 |
| toolbar-config | IRichToolbarConfig | ? | 配置工具栏 |
| editor-config | IRichEditorConfig | ? | 配置编辑器 |

```
interface IRichToolbarConfig {
  menus: string[][]
  xxx: yyy
}
```

events

| 名称 | 类型 | 默认值 | 描述 |
| -- | -- | -- | -- |
| change |Function | '' | 富文本编辑器内容变化 |


methods

slots

## Demo 设计

最基本用法：

```
const editorValue = ref('<div><b>OpenTiny</b>是一个<sp</div>')

<tiny-rich-text-editor v-model="editorValue"></tiny-rich-text-editor>
```

占位符

```vue
<tiny-rich-text-editor v-model="editorValue" placeholder="请输入描述内容"></tiny-rich-text-editor>
```

