
- props
- events
- methods
- slots

## API

props

| 名称 | 类型 | 默认值 | 描述 |
| -- | -- | -- | -- |
| v-model | string | '' | 富文本编辑器内容 |

## Demo

最基本用法：

```
const editorValue = ref('<div>OpenTiny</div>')

<tiny-rich-text-editor v-model="editorValue"></tiny-rich-text-editor>
```