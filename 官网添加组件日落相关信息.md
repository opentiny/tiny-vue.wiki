本文关于官网组件的日落信息实现的细节以及用法。

[实现PR](https://github.com/opentiny/tiny-vue/pull/977)
[使用PR](https://github.com/opentiny/tiny-vue/pull/987)

## 实现说明
采用 **数据** 和 **显示控制** 分离的思路。

### 理由
可以达到数据冗余的效果。通过显示控制来控制要显示哪些数据内容，此时的数据的声明可以冗余，即不一定都是用来显示的，这些冗余数据在一些场景是有价值的，比如可追溯、提供给低代码等。

### 效果一：给官网目录的组件项打标签，显示组件维护的状态。

[效果：声明组件Beta状态](#Beta版本)

在我们的官网菜单配置文件中，可以添加以下格式对官网菜单项打标签，给用户浏览提示： sites/demos/pc/menus.js#mark
```ts
mark: {
  type: typeof TinyTag.type,
  text: string
}
```


### 效果二：给组件页面以及组件API显示版本信息。
[效果：deprecated组件](#deprecated-组件)
[效果：deprecated api](#deprecated-api)

在我们的每个组件的API文档下，添加以下属性，对组件进行版本的说明：examples/sites/demos/pc/app/[component]/webdoc/[component].js#metaData

```ts
enum STAGE {
  experimental = 'experimental',
  stable = 'stable',
  deprecated = 'deprecated',
  removed = 'removed'
}

interface IStageVersionMetaData {
  version: string
}

interface IVersionMetaData {
  [STAGE.experimental]?: IStageVersionMetaData | string
  [STAGE.stable]?: IStageVersionMetaData | string
  [STAGE.deprecated]?: IStageVersionMetaData | string
  [STAGE.removed]?: IStageVersionMetaData | string
}
```
这个 metaData 字段计划可能不止有版本信息，但对于本文实现的功能，只关注版本信息。


### 实现：显示以上数据的组件

透传给显示版本信息的组件选项：examples/sites/demos/pc/app/[component]/webdoc/[component].js#versionTipOption

[组件的实现](https://github.com/opentiny/tiny-vue/blob/dev/examples/sites/src/views/components/VersionTip.vue)

有几个比较常用的属性需要说明：
1. stages

声明着组件有哪些版本状态
```ts
stages: {
  type: Array as PropType<STAGE[]>,
  default: () => [STAGE.experimental, STAGE.deprecated, STAGE.removed]
}
```

2. briefStage

声明组件目前处于哪个版本状态，这个属性会对应一个 computed 值，这个 computed 值才是真正显示当前版本状态的值。

如果不声明，会通过 stages 和 metaData 计算出这个值。
```ts
briefStage: {
  type: Object as PropType<STAGE>
}
```
3. tip

如果声明了，会覆盖计算出的版本的描述信息。

4. extendTip

版本提示描述中额外的说明。


## 使用例子

### Beta版本

```js
// examples/sites/demos/pc/menus.js
...
{
  'nameCn': '富文本',
  'name': 'RichTextEditor',
  'key': 'rich-text-editor',
  'mark': {
    'type': 'warning',
    'text': 'Beta',
  },
}
...
// examples/sites/demos/pc/app/rich-text-editor/webdoc/rich-text-editor.js
{
...
  metaData: {
    experimental: '3.11.0'
  },
...
}
```
![image](https://github.com/opentiny/tiny-vue/assets/104079404/74801f44-be61-46d9-9bb4-594ce3ae2815)
![图片](https://github.com/opentiny/tiny-vue/assets/104079404/87850507-4360-46e1-af21-0d45d468ddc0)



### 新版本

```js
// examples/sites/demos/pc/menus.js
...
{
  'nameCn': '二维码',
  'name': 'QrCode',
  'key': 'qr-code',
  'mark': {
    'text': 'New'
  }
},
...
// examples/sites/demos/pc/app/qr-code/webdoc/qr-code.js
{
...
  metaData: {
    stable: '3.12.0'
  },
  versionTipOption: {
    stages: ['stable']
  },
...
}
```
这个示例为什么要加`stages: ['stable']`，因为单独的`metaData.stable`不能计算出当前是不是要作为新版本，还是已经是稳定版（默认）。
![图片](https://github.com/opentiny/tiny-vue/assets/104079404/1cfb7e5c-53e0-43e0-8fdd-8b630dcad210)
![图片](https://github.com/opentiny/tiny-vue/assets/104079404/e04002a5-1cd8-45a3-b575-0d5df2d8c5d4)



### Deprecated 组件
```js
// examples/sites/demos/pc/menus.js
...
{
  'nameCn': '信用卡表单',
  'name': 'CreditCardForm',
  'key': 'credit-card-form',
  'mark': {
    'type': 'danger',
    'text': 'Del'
  }
},
...
// examples/sites/demos/pc/app/credit-card-form/webdoc/credit-card-form.js
{
...
  metaData: {
    deprecated: '3.12.0',
    removed: '3.15.0'
  }
...
}
```
![图片](https://github.com/opentiny/tiny-vue/assets/104079404/21e26b33-a7bd-4e19-a811-8174d3e12dff)
![图片](https://github.com/opentiny/tiny-vue/assets/104079404/fbc75b29-4975-4a38-a217-24de312435a9)

### Deprecated Api
```js
// examples/sites/demos/pc/app/credit-card-form/webdoc/credit-card-form.js#apis.props
{
...
  name: 'background-image',
  metaData: {
    experimental: '3.6.0'
    stable: '3.8.0',
    deprecated: '3.12.0',
    removed: '3.15.0'
  },
  versionTipOption: {
    extendTip: {
      'zh-CN': '建议使用 background 代替',
      'en-US': 'xxx',
    }
  },
...
}
```

![图片](https://github.com/opentiny/tiny-vue/assets/104079404/ac5969ef-f27c-4f21-82d8-8cd2919da8a4)

