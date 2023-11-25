原则：主题变量的命名需要携带关键字，没有关键字则不会通过代码合入；
从以下表中查找对应关键字，并放入变量名字中；
主要分为两部分：需要拆分成多个主题变量的的样式属性，和只需要一个主题变量的样式属性；

【整体风格】前缀-组件名- 需带项-类型[可选]-状态[可选]（配置项可以直接写成以下对应的关键字：必须有以下关键字，才能是合格的命名）

【背景色 需带-bg-color】例如：--ti-button-bg-color-primary-hover
【文本色 需带-text-color】例如：--ti-button-text-color-primary-hover
【边框色 需带-border-color】例如：--ti-button-border-color-primary-active
【字族 需带-font-family】 例如：--ti-button-font-family
【字号 需带-font-size】 例如：--ti-button-font-size
【字重 需带-font-weight】 例如：--ti-button-font-weight
【边框样式 需带-border-style】例如：--ti-button-border-style-primary
【边框粗细 需带-border-weight】例如：--ti-button-border-weight-primary
【边框圆角 需带-border-radius】例如：--ti-button-border-radius-danger
【阴影 需带-box-shadow】例如：--ti-iconbutton-box-shadow
【尺寸 需带-size】例如：--ti-button-primary-size
【行高 需带-line-height】例如：--ti-validation-line-height-pwd-tips

【圆角 需带： border-radius】
【边框色 需带：border-color】
【边框尺寸 需带：border-weight】
【边框样式 需带: border-style】
【背景色 需带：bg-color或者background-color】
【字重 需带： font-weight】
【文本色 需带：text-color】
【字号 需带: font-size】
【行高 需带: -line-height】
【阴影 需带: -box-shadow】
【大尺寸 需带： large-】
【中号尺寸 需带：middle-】
【小号尺寸：small-】
【XS号尺寸 需带： xs-】
【图标尺寸：icon-size】

注意：有些样式的变量需要拆分，规则如下：
【比如内边距拆分成水平方向和垂直方向的两个变量；对应：
水平方向的内边距 需带：padding-horizontal 或者再拆成两个变量，需带 padding-top + padding-bottom
垂直方向的内边距 需带：padding-vertical 或者再拆成两个变量，需带 padding-left  +padding-right】

【外边距尺寸，需要拆分成：
水平方向的外边距 需带：margin-horizontal 或者 margin-top + margin-bottom
垂直方向的外边距 需带：margin-vertical 或者 margin-left+padding-right】

需要拆分的组合属性有：如padding, margin，border等；

不需要拆分的组合属性：如box-shadow，transition等不用拆分；

注！！！如果表中没有相应的样式属性关键字，比如display属性：需要携带display关键字：示例：--ti-button-display;即可