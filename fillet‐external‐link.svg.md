/**
* Copyright (c) 2022 - present TinyVue Authors.
* Copyright (c) 2022 - present Huawei Cloud Computing Technologies Co., Ltd.
*
* Use of this source code is governed by an MIT-style license.
*
* THE OPEN SOURCE SOFTWARE IN THIS PRODUCT IS DISTRIBUTED IN THE HOPE THAT IT WILL BE USEFUL,
* BUT WITHOUT ANY WARRANTY, WITHOUT EVEN THE IMPLIED WARRANTY OF MERCHANTABILITY OR FITNESS FOR
* A PARTICULAR PURPOSE. SEE THE APPLICABLE LICENSES FOR MORE DETAILS.
*
*/

.component-css-vars-button() {
  // 按钮圆角
  --ti-button-border-radius: var(--ti-common-border-radius-normal);
  // 按钮字号
  --ti-button-font-size: var(--ti-common-font-size-base);
  // 朴素类按钮禁用文本色(非默认)
  --ti-button-plain-disabled-text-color: var(--ti-common-color-text-disabled);
  // 按钮边框尺寸
  --ti-button-border-width: var(--ti-common-border-weight-normal);
  // 按钮边框样式
  --ti-button-border-style: var(--ti-common-border-style-solid);
  // 按钮加载时背景色
  --ti-button-loading-bg-color: rgba(255, 255, 255, 0.35);

  // 默认按钮最小宽度
  --ti-button-size-normal-min-width: var(--ti-common-size-width-normal);
  // 默认按钮最大宽度
  --ti-button-size-normal-max-width: var(--ti-common-size-width-medium);
  // 默认按钮的高度
  --ti-button-size-normal-height: var(--ti-common-size-height-normal);
  // 默认按钮水平内边距
  --ti-button-size-normal-padding-horizontal: var(--ti-common-size-5x);
  // 默认按钮最小宽度
  --ti-button-size-normal-min-width: var(--ti-common-size-20x);

  // 超大按钮的最小宽度
  --ti-button-size-large-min-width: var(--ti-common-size-width-normal);
  // 超大按钮高度
  --ti-button-size-large-height: var(--ti-common-size-height-large);
  // 超大按钮字号
  --ti-button-size-large-font-size: var(--ti-common-font-size-2);
  // 超大按钮水平内边距
  --ti-button-size-large-padding-horizontal: var(--ti-common-size-8x);
  // 超大按钮最小宽度
  --ti-button-size-large-min-width: var(--ti-common-size-24x);
  // 超大按钮左侧外边距
  --ti-button-size-large-margin-left: 8px;

  // 中等尺寸的最小宽度
  --ti-button-size-medium-min-width: var(--ti-common-size-width-normal);
  // 中等按钮高度
  --ti-button-size-medium-height: var(--ti-common-size-height-medium);
  // 中等按钮字号
  --ti-button-size-medium-font-size: var(--ti-common-font-size-1);
  // 中等按钮水平内边距
  --ti-button-size-medium-padding-horizontal: var(--ti-common-size-7x);
  // 中等按钮最小宽度
  --ti-button-size-medium-min-width: var(--ti-common-size-22x);
  // 中等按钮左侧外边距
  --ti-button-size-medium-margin-left: 8px;

  // 小尺寸的最小宽度
  --ti-button-size-small-min-width: var(--ti-common-size-width-normal);
  // 小型按钮高度
  --ti-button-size-small-height: var(--ti-common-size-height-small);
  // 小型按钮字号
  --ti-button-size-small-font-size: var(--ti-common-font-size-1);
  // 小尺寸按钮水平内边距
  --ti-button-size-small-padding-horizontal: var(--ti-common-size-3x);
  // 小尺寸按钮最小宽度
  --ti-button-size-small-min-width: var(--ti-common-size-18x);
  // 小尺寸按钮左侧外边距
  --ti-button-size-small-margin-left: 8px;

  // 迷你尺寸的最小宽度
  --ti-button-size-mini-min-width: var(--ti-common-size-width-normal);
  // 迷你尺寸按钮高度
  --ti-button-size-mini-height: var(--ti-common-size-height-mini);
  // 迷你尺寸按钮字号
  --ti-button-size-mini-font-size: var(--ti-common-font-size-base);
  // 迷你尺寸按钮水平内边距
  --ti-button-size-mini-padding-horizontal: var(--ti-common-size-2x);
  // 迷你尺寸按钮最小宽度
  --ti-button-size-mini-min-width: var(--ti-common-size-16x);

  // 默认按钮文本色
  --ti-button-normal-text-color: var(--ti-common-color-text-primary);
  // 默认按钮边框色
  --ti-button-normal-border-color: var(--ti-common-color-border);
  // 默认按钮背景色
  --ti-button-normal-background-color: var(--ti-common-color-light);
  // 默认按钮悬浮文本色
  --ti-button-normal-hover-text-color: var(--ti-common-color-primary-normal);
  // 默认按钮悬浮边框色
  --ti-button-normal-hover-border-color: var(--ti-common-color-primary-normal);
  // 默认按钮悬浮背景色
  --ti-button-normal-hover-bg-color: var(--ti-common-color-light);
  // 默认按钮点击瞬间文本色
  --ti-button-normal-active-text-color: var(--ti-common-color-primary-normal);
  // 默认按钮点击瞬间边框色
  --ti-button-normal-active-border-color: var(--ti-common-color-primary-normal);
  // 默认按钮点击瞬间背景色
  --ti-button-normal-active-bg-color: var(--ti-common-color-hover-background);
  // 默认按钮禁用文本色
  --ti-button-normal-disabled-text-color: var(--ti-common-color-text-disabled);
  // 默认按钮禁用边框色
  --ti-button-normal-disabled-border-color: var(--ti-common-color-line-disabled);
  // 禁用类默认按钮背景色
  --ti-button-normal-disabled-bg-color: var(--ti-common-color-bg-disabled);

  // 文字按钮文本色
  --ti-button-text-color: var(--ti-common-color-primary-normal);
  // 文字按钮悬浮文本修饰(hide)
  --ti-button-text-hover-text-decoration: none;
  // 文字按钮悬浮文本色
  --ti-button-text-color-hover: var(--ti-common-color-text-link-hover);
  // 文字按钮悬浮文本字重
  --ti-button-text-hover-weight: var(--ti-common-font-weight-4);
  // 文字按钮点击瞬间文本色
  --ti-button-text-color-active: var(--ti-common-color-primary-active);
  // 文字按钮禁用文本色
  --ti-button-text-color-disabled: var(--ti-common-color-text-disabled);
  // 文字按钮图标宽度
  --ti-button-text-svg-width: 1em;
  // 文字按钮图标高度
  --ti-button-text-svg-height: 1em;
  // mini文字按钮图标宽度
  --ti-button-text-size-mini-svg-width: 1em;
  // 文字按钮悬浮背景色
  --ti-button-text-hover-bg-color: transparent;
  // 文字按钮只有图标悬浮背景色
  --ti-button-text-only-icon-hover-bg-color: transparent;
  // 文字按钮悬浮圆角
  --ti-button-text-hover-border-radius: 0px;
  // 文字按钮图标填充色
  --ti-button-text-svg-fill-color: var(--ti-common-color-text-secondary);
  // 文字按钮图标悬浮填充色
  --ti-button-text-svg-hover-fill-color: var(--ti-button-text-color-hover);
  // 文字按钮禁用时图标填充色
  --ti-button-text-svg-disabled-fill-color: var(--ti-common-color-text-disabled);
  // 图标加文字按钮图标右侧外边距
  --ti-button-text-has-svg-icon-margin-right: var(--ti-common-size-2x);
  // 图标加文字按钮字体颜色
  --ti-button-text-has-svg-text-color: var(--ti-common-color-text-primary);
  // 图标加文字按钮悬浮时字体颜色
  --ti-button-text-has-svg-hover-text-color: var(--ti-common-color-text-link);
  // 文字按钮只有svg时水平内边距
  --ti-button-text-svg-padding-horizontal: var(--ti-common-size-2x);

  // 主要按钮的主题类背景色+朴素类文本边框色
  --ti-button-primary-normal-bg-color: var(--ti-common-color-primary-normal);
  // 主要按钮的主题类边框色
  --ti-button-primary-normal-border-color: var(--ti-common-color-primary-normal);
  // 主题类主要按钮悬浮背景色
  --ti-button-primary-hover-bg-color: var(--ti-common-color-primary-hover);
  // 主题类主要按钮悬浮边框色
  --ti-button-primary-hover-border-color: var(--ti-common-color-primary-hover);
  // 主要按钮点击瞬间背景色
  --ti-button-primary-active-bg-color: var(--ti-common-color-primary-active);
  // 主要按钮的禁用主题类背景色+禁用朴素类边框色
  --ti-button-primary-disabled-bg-color: var(--ti-common-color-primary-disabled-bgcolor);
  // 主题类主要按钮文本色
  --ti-button-primary-text-color: var(--ti-common-color-light);
  // 禁用主题类主要按钮文本色
  --ti-button-primary-disabled-text-color: var(--ti-common-color-primary-disabled-text);
  // 禁用主题类主要按钮边框色
  --ti-button-primary-disabled-border-color: var(--ti-common-color-primary-disabled-border);
  // 朴素类主要按钮文本色
  --ti-button-primary-plain-text-color: var(--ti-common-color-primary-normal);
  // 朴素类主要按钮悬浮文本色
  --ti-button-primary-plain-hover-text-color: var(--ti-common-color-light);
  // 朴素类主要按钮背景色
  --ti-button-primary-plain-bg-color: var(--ti-common-color-prompt-bg);
  // 朴素类主要按钮悬浮背景色
  --ti-button-primary-plain-hover-bg-color: var(--ti-common-color-primary-normal);
  // 朴素类主要按钮边框色
  --ti-button-primary-plain-border-color: var(--ti-common-color-primary-normal);
  // 朴素类主要按钮悬浮边框色
  --ti-button-primary-plain-hover-border-color: var(--ti-common-color-primary-normal);
  // 禁用朴素类主要按钮背景色
  --ti-button-primary-plain-disabled-bg-color: var(--ti-common-color-primary-plain-disabled-bg-color);

  // 成功按钮的主题类背景色+朴素类文本边框色
  --ti-button-success-normal-bg-color: var(--ti-common-color-success-normal);
  // 成功按钮的主题类边框色
  --ti-button-success-normal-border-color: var(--ti-common-color-success-normal);
  // 成功按钮悬浮背景色
  --ti-button-success-hover-bg-color: var(--ti-common-color-success-hover);
  // 成功按钮悬浮边框色
  --ti-button-success-hover-border-color: var(--ti-common-color-success-hover);
  // 成功按钮点击瞬间背景色
  --ti-button-success-active-bg-color: var(--ti-common-color-success-active);
  // 成功按钮的禁用主题类背景色+禁用朴素类边框色
  --ti-button-success-disabled-bg-color: var(--ti-common-color-success-disabled-bgcolor);
  // 成功按钮文本色
  --ti-button-success-text-color: var(--ti-common-color-light);
  // 禁用主题类成功按钮文本色
  --ti-button-success-disabled-text-color: var(--ti-common-color-success-disabled-text);
  // 禁用主题类成功按钮边框色
  --ti-button-success-disabled-border-color: var(--ti-common-color-success-disabled-border);
  // 朴素类成功按钮文本色
  --ti-button-success-plain-text-color: var(--ti-common-color-success-normal);
  // 朴素类成功按钮悬浮文本色
  --ti-button-success-plain-hover-text-color: var(--ti-common-color-light);
  // 朴素类成功按钮背景色
  --ti-button-success-plain-bg-color: var(--ti-common-color-success-bg);
  // 朴素类成功按钮悬浮背景色
  --ti-button-success-plain-hover-bg-color: var(--ti-common-color-success-normal);
  // 朴素类成功按钮边框色
  --ti-button-success-plain-border-color: var(--ti-common-color-success-normal);
  // 朴素类成功按钮悬浮边框色
  --ti-button-success-plain-hover-border-color: var(--ti-common-color-success-normal);
  // 禁用朴素类成功按钮背景色
  --ti-button-success-plain-disabled-bg-color: var(--ti-common-color-success-plain-disabled-bg-color);

  // 警告按钮背景色|朴素类警告按钮悬浮背景色
  --ti-button-warning-normal-bg-color: var(--ti-common-color-warning-normal);
  // 警告按钮的主题类边框色
  --ti-button-warning-normal-border-color: var(--ti-common-color-warning-normal);
  // 警告按钮悬浮背景色
  --ti-button-warning-hover-bg-color: var(--ti-common-color-warning-hover);
  // 警告按钮悬浮边框色
  --ti-button-success-hover-border-color: var(--ti-common-color-success-hover);
  // 警告按钮点击瞬间背景色
  --ti-button-warning-active-bg-color: var(--ti-common-color-warning-active);
  // 警告按钮的禁用主题类背景色+禁用朴素类边框色
  --ti-button-warning-disabled-bg-color: var(--ti-common-color-warning-disabled-bgcolor);
  // 警告按钮文本色
  --ti-button-warning-text-color: var(--ti-common-color-light);
  // 禁用警告按钮文本色
  --ti-button-warning-disabled-text-color: var(--ti-common-color-warning-disabled-text);
  // 禁用主题类警告按钮边框色
  --ti-button-warning-disabled-border-color: var(--ti-common-color-warning-disabled-border);
  // 朴素类主要按钮文本色
  --ti-button-warning-plain-text-color: var(--ti-common-color-warning-normal);
  // 朴素类主要按钮悬浮文本色
  --ti-button-warning-plain-hover-text-color: var(--ti-common-color-light);
  // 朴素类警告按钮背景色
  --ti-button-warning-plain-bg-color: var(--ti-common-color-warn-bg);
  // 朴素类警告按钮悬浮背景色
  --ti-button-warning-plain-hover-bg-color: var(--ti-common-color-warning-normal);
  // 朴素类警告按钮边框色
  --ti-button-warning-plain-border-color: var(--ti-common-color-warning-normal);
  // 朴素类警告按钮悬浮边框色
  --ti-button-warning-plain-hover-border-color: var(--ti-common-color-warning-normal);
  // 禁用朴素类警告按钮背景色
  --ti-button-warning-plain-disabled-bg-color: var(--ti-common-color-warning-plain-disabled-bg-color);

  // 危险按钮默认背景色|朴素类危险按钮边框色
  --ti-button-danger-normal-bg-color: var(--ti-common-color-danger-normal);
  // 危险按钮的主题类边框色
  --ti-button-danger-normal-border-color: var(--ti-common-color-danger-normal);
  // 危险按钮悬浮背景色
  --ti-button-danger-hover-bg-color: var(--ti-common-color-danger-hover);
  // 危险按钮悬浮边框色
  --ti-button-danger-hover-border-color: var(--ti-common-color-danger-hover);
  // 危险按钮点击瞬间背景色
  --ti-button-danger-active-bg-color: var(--ti-common-color-danger-active);
  // 危险按钮的禁用主题类背景色+禁用朴素类边框色
  --ti-button-danger-disabled-bg-color: var(--ti-common-color-danger-disabled-bgcolor);
  // 危险按钮文本色
  --ti-button-danger-text-color: var(--ti-common-color-light);
  // 禁用主题类危险按钮文本色
  --ti-button-danger-disabled-text-color: var(--ti-common-color-danger-disabled-text);
  // 禁用主题类危险按钮边框色
  --ti-button-danger-disabled-border-color: var(--ti-common-color-danger-disabled-border);
  // 朴素类危险按钮文本色
  --ti-button-danger-plain-text-color: var(--ti-common-color-danger-normal);
  // 朴素类危险按钮悬浮文本色
  --ti-button-danger-plain-hover-text-color: var(--ti-common-color-light);
  // 朴素类危险按钮背景色
  --ti-button-danger-plain-bg-color: var(--ti-common-color-error-bg);
  // 朴素类危险按钮悬浮背景色
  --ti-button-danger-plain-hover-bg-color: var(--ti-common-color-danger-normal);
  // 朴素类危险按钮边框色
  --ti-button-danger-plain-border-color: var(--ti-common-color-danger-normal);
  // 朴素类危险按钮悬浮边框色
  --ti-button-danger-plain-hover-border-color: var(--ti-common-color-danger-normal);
  // 禁用朴素类危险按钮背景色
  --ti-button-danger-plain-disabled-bg-color: var(--ti-common-color-danger-disabled-bgcolor);
  // 禁用朴素类危险按钮边框色
  --ti-button-danger-plain-disabled-border-color: var(--ti-common-color-danger-disabled-bgcolor);

  // 信息按钮背景色|朴素类信息按钮边框色
  --ti-button-info-normal-bg-color: var(--ti-common-color-info-normal);
  // 信息按钮的主题类边框色
  --ti-button-info-normal-border-color: var(--ti-common-color-info-normal);
  // 信息按钮悬浮背景色
  --ti-button-info-hover-bg-color: var(--ti-common-color-info-hover);
  // 信息按钮悬浮边框色
  --ti-button-info-hover-border-color: var(--ti-common-color-info-hover);
  // 信息按钮点击瞬间背景色
  --ti-button-info-active-bg-color: var(--ti-common-color-info-active);
  // 信息按钮的禁用主题类背景色+禁用朴素类边框色
  --ti-button-info-disabled-bg-color: var(--ti-common-color-info-disabled-bgcolor);
  // 信息按钮文本色
  --ti-button-info-text-color: var(--ti-common-color-light);
  // 禁用信息按钮文本色
  --ti-button-info-disabled-text-color: var(--ti-common-color-info-disabled-text);
  // 禁用信息按钮边框色
  --ti-button-info-disabled-border-color: var(--ti-common-color-info-disabled-border);
  // 朴素类信息按钮文本色
  --ti-button-info-plain-text-color: var(--ti-common-color-info-normal);
  // 朴素类信息按钮悬浮文本色
  --ti-button-info-plain-hover-text-color: var(--ti-common-color-light);
  // 朴素类信息按钮背景色
  --ti-button-info-plain-bg-color: var(--ti-common-color-info-bg);
  // 朴素类信息按钮悬浮背景色
  --ti-button-info-plain-hover-bg-color: var(--ti-common-color-info-normal);
  // 朴素类信息按钮边框色
  --ti-button-info-plain-border-color: var(--ti-common-color-info-normal);
  // 朴素类信息按钮悬浮边框色
  --ti-button-info-plain-hover-border-color: var(--ti-common-color-info-normal);
  // 禁用朴素类信息按钮背景色
  --ti-button-info-plain-disabled-bg-color: var(--ti-common-color-info-plain-disabled-bg-color);

  // 按钮垂直内边距
  --ti-button-padding-vertical: var(--ti-common-space-0);
  // 默认圆形按钮内边距
  --ti-button-size-normal-padding: var(--ti-common-space-2x);

  // 纯文本按钮超大尺寸最小宽度
  --ti-button-text-size-large-min-width: var(--ti-common-size-24x);
  // 纯文本按钮超大尺寸高度
  --ti-button-text-size-large-height: var(--ti-common-size-height-large);
  // 纯文本按钮超大尺寸图标宽度
  --ti-button-text-size-large-svg-width: 1em;
  // 纯文本按钮超大尺寸图标高度
  --ti-button-text-size-large-svg-height: 1em;
  // 纯文本按钮水平内边距
  --ti-button-text-padding-horizontal: var(--ti-common-space-0);
  // 纯文本按钮中等尺寸最小宽度
  --ti-button-text-size-medium-min-width: var(--ti-common-size-22x);
  // 纯文本按钮中等尺寸高度
  --ti-button-text-size-medium-height: var(--ti-common-size-height-medium);
  // 纯文本按钮中等尺寸图标宽度
  --ti-button-text-size-medium-svg-width: 1em;
  // 纯文本按钮中等尺寸图标高度
  --ti-button-text-size-medium-svg-height: 1em;

  // 纯文本按钮默认尺寸最小宽度
  --ti-button-text-size-default-min-width: var(--ti-common-size-20x);
  // 纯文本按钮默认尺寸高度
  --ti-button-text-size-default-height: var(--ti-common-size-height-normal);
  // 纯文本按钮默认尺寸图标宽度
  --ti-button-text-size-default-svg-width: 1em;
  // 纯文本按钮默认尺寸图标高度
  --ti-button-text-size-default-svg-height: 1em;

  // 纯文本按钮小尺寸最小宽度
  --ti-button-text-size-small-min-width: var(--ti-common-size-18x);
  // 纯文本按钮小尺寸高度
  --ti-button-text-size-small-height: var(--ti-common-size-height-small);
  // 纯文本按钮小尺寸图标宽度
  --ti-button-text-size-small-svg-width: 1em;
  // 纯文本按钮小尺寸图标高度
  --ti-button-text-size-small-svg-height: 1em;

  // 纯文本按钮迷你尺寸最小宽度
  --ti-button-text-size-small-min-width: var(--ti-common-size-16x);
  // 纯文本按钮迷你尺寸高度
  --ti-button-text-size-small-height: var(--ti-common-size-height-mini);
  // 纯文本按钮迷你尺寸图标宽度
  --ti-button-text-size-small-svg-width: 1em;
  // 纯文本按钮迷你尺寸图标高度
  --ti-button-text-size-small-svg-height: 1em;

  // 纯图标按钮最小宽度
  --ti-button-only-icon-min-width: unset;
  // 纯图标按钮水平内边距
  --ti-button-only-icon-padding-horizontal: 7px;
  // 纯图标按钮边框圆角
  --ti-button-only-icon-border-radius: 2px;
  // 纯图标按钮边框颜色
  --ti-button-only-icon-border-color: var(--ti-common-color-border);
  // 纯图标按钮悬浮时边框颜色
  --ti-button-only-icon-hover-border-color: var(--ti-common-color-primary-normal);
  // 纯图标按钮禁用时边框颜色
  --ti-button-only-icon-disabled-border-color: var(--ti-common-color-line-disabled);
}

---------------
export const tinyButtonSmbTheme = {
  'ti-button-normal-text-color': '#191919',
  'ti-button-normal-border-color': '#595959',
  'ti-button-border-radius': '25px',
  'ti-button-text-color': 'var(--ti-common-color-text-highlight)',
  'ti-button-text-hover-weight': 'var(--ti-common-font-weight-4)',
  'ti-button-text-color-hover': 'var(--ti-common-color-text-highlight)',
  'ti-button-normal-hover-border-color': 'var(--ti-common-color-border)',
  'ti-button-normal-disabled-border-color': 'transparent',
  'ti-common-color-primary-disabled-border': 'transparent',
  'ti-common-color-success-disabled-border': 'transparent',
  'ti-common-color-warning-disabled-border': 'transparent',
  'ti-common-color-danger-disabled-border': 'transparent',
  'ti-common-color-info-disabled-border': 'transparent',
  'ti-button-size-large-padding-horizontal': 'var(--ti-common-size-12x)',
  'ti-button-size-medium-padding-horizontal': 'var(--ti-common-size-8x)',
  'ti-button-size-normal-padding-horizontal': 'var(--ti-common-size-6x)',
  'ti-button-size-small-padding-horizontal': 'var(--ti-common-size-4x)',
  'ti-button-danger-plain-bg-color': 'transparent',
  'ti-button-size-large-min-width': 'var(--ti-common-size-31x)',
  'ti-button-size-medium-min-width': 'var(--ti-common-size-28x)',
  'ti-button-size-normal-min-width': 'var(--ti-common-size-24x)',
  'ti-button-size-small-min-width': 'var(--ti-common-size-18x)',
  'ti-button-danger-plain-hover-bg-color': 'transparent',
  'ti-button-danger-plain-hover-text-color': '#F76360',
  'ti-button-danger-plain-hover-border-color': '#F76360',
  'ti-button-danger-plain-disabled-border-color': 'transparent',
  'ti-button-normal-hover-border-color': '#C2C2C2',
  'ti-button-size-large-font-size': 'var(--ti-common-font-size-base)',
  'ti-button-size-mini-min-width': '24px',
  'ti-button-text-svg-width': '16px',
  'ti-button-text-svg-height': '16px',
  'ti-button-text-hover-bg-color': 'transparent',
  'ti-button-text-only-icon-hover-bg-color': '#0000000D',
  'ti-button-text-hover-border-radius': '4px',
  'ti-button-text-svg-fill-color': '#191919',
  'ti-button-text-svg-hover-fill-color': '#191919',
  'ti-button-text-has-svg-text-color': '#191919',
  'ti-button-text-has-svg-hover-text-color': '#191919',
  'ti-button-text-has-svg-icon-margin-right': '4px',
  'ti-button-text-svg-disabled-fill-color': '#C2C2C2',
  'ti-button-text-svg-padding-horizontal': '0px',
  'ti-button-size-small-font-size': '12px',
  'ti-button-loading-bg-color': 'rgba(255, 255, 255, 0.5)',
  'ti-button-size-mini-font-size': '12px',
  'ti-button-size-large-margin-left': '16px',
  'ti-button-size-medium-margin-left': '16px',
  'ti-button-size-small-margin-left': '8px',
  'ti-button-text-size-large-min-width': '56px',
  'ti-button-text-size-large-height': '56px',
  'ti-button-text-size-large-svg-width': '48px',
  'ti-button-text-size-large-svg-height': '48px',
  'ti-button-text-size-medium-min-width': '40px',
  'ti-button-text-size-medium-height': '40px',
  'ti-button-text-size-medium-svg-width': '32px',
  'ti-button-text-size-medium-svg-height': '32px',
  'ti-button-text-size-default-min-width': '24px',
  'ti-button-text-size-default-height': '24px',
  'ti-button-text-size-default-svg-width': '16px',
  'ti-button-text-size-default-svg-height': '16px',
  'ti-button-text-size-small-min-width': '24px',
  'ti-button-text-size-small-height': '24px',
  'ti-button-text-size-small-svg-width': '16px',
  'ti-button-text-size-small-svg-height': '16px',
  'ti-button-text-size-mini-min-width': '24px',
  'ti-button-text-size-mini-height': '24px',
  'ti-button-text-size-mini-svg-width': '16px',
  'ti-button-text-size-mini-svg-height': '16px',
  'ti-button-text-hover-text-decoration': 'underline',
  'ti-button-only-icon-min-width': 'unset',
  'ti-button-only-icon-padding-horizontal': '8px',
  'ti-button-only-icon-border-radius': '6px',
  'ti-button-only-icon-border-color': '#c2c2c2',
  'ti-button-only-icon-hover-border-color': '#191919',
  'ti-button-only-icon-disabled-border-color': '#dbdbdb'
}
--------------
/**
* Copyright (c) 2022 - present TinyVue Authors.
* Copyright (c) 2022 - present Huawei Cloud Computing Technologies Co., Ltd.
*
* Use of this source code is governed by an MIT-style license.
*
* THE OPEN SOURCE SOFTWARE IN THIS PRODUCT IS DISTRIBUTED IN THE HOPE THAT IT WILL BE USEFUL,
* BUT WITHOUT ANY WARRANTY, WITHOUT EVEN THE IMPLIED WARRANTY OF MERCHANTABILITY OR FITNESS FOR
* A PARTICULAR PURPOSE. SEE THE APPLICABLE LICENSES FOR MORE DETAILS.
*
*/

@import '../mixins/button.less';
@import '../custom.less';
@import './vars.less';

@button-prefix-cls: ~'@{css-prefix}button';
@svg-prefix-cls: ~'@{css-prefix}svg';

.@{button-prefix-cls} {
  .component-css-vars-button();

  display: inline-block;
  appearance: none;
  text-align: center;
  box-sizing: border-box;
  height: var(--ti-button-size-normal-height);
  line-height: calc(var(--ti-button-size-normal-height) - 2px);
  color: var(--ti-button-normal-text-color);
  fill: var(--ti-button-normal-text-color);
  font-size: var(--ti-button-font-size);
  min-width: var(--ti-button-size-normal-min-width);
  white-space: nowrap;
  text-overflow: ellipsis;
  cursor: pointer;
  user-select: none;
  border-width: var(--ti-button-border-width);
  border-style: var(--ti-button-border-style);
  border-color: var(--ti-button-normal-border-color);
  border-image: initial;
  border-radius: var(--ti-button-border-radius);
  background: var(--ti-button-normal-background-color);
  padding: var(--ti-button-padding-vertical) var(--ti-button-size-normal-padding-horizontal);
  overflow: hidden;
  transition:
    border 0.3s ease 0s,
    color 0.3s ease 0s,
    background 0.3s ease 0s;
  outline: 0;
  vertical-align: middle;

  .@{svg-prefix-cls} {
    vertical-align: text-top;
  }

  & > img {
    margin-right: 4px;
    vertical-align: middle;
  }

  &.is-only-icon {
    min-width: var(--ti-button-only-icon-min-width);
    padding: 0 var(--ti-button-only-icon-padding-horizontal);
    border-radius: var(--ti-button-only-icon-border-radius);
    border-color: var(--ti-button-only-icon-border-color);
    &:hover {
      border-color: var(--ti-button-only-icon-hover-border-color);
    }
    &.is-disabled {
      border-color: var(--ti-button-only-icon-disabled-border-color);
      &:hover {
        border-color: var(--ti-button-only-icon-disabled-border-color);
      }
    }
  }

  &::-moz-focus-inner {
    border: 0;
  }

  &:focus,
  &:hover {
    .button-color(
      var(--ti-button-normal-hover-text-color),
      var(--ti-button-normal-hover-border-color),
      var(--ti-button-normal-hover-bg-color)
    );
  }

  &:active,
  &.is-active,
  &.is-plain:active {
    .button-color(
      var(--ti-button-normal-active-text-color),
      var(--ti-button-normal-active-border-color),
      var(--ti-button-normal-active-bg-color)
    );
  }

  &.is-disabled,
  &.is-disabled:focus,
  &.is-disabled:hover {
    cursor: not-allowed;
    .button-color(
      var(--ti-button-normal-disabled-text-color),
      var(--ti-button-normal-disabled-border-color),
      var(--ti-button-normal-disabled-bg-color)
    );
  }

  &.is-plain:focus,
  &.is-plain:hover {
    .button-color(
      var(--ti-button-normal-hover-text-color),
      var(--ti-button-normal-hover-border-color),
      var(--ti-button-normal-hover-bg-color)
    );
  }

  &.is-disabled.is-plain,
  &.is-disabled.is-plain:focus,
  &.is-disabled.is-plain:hover {
    .button-color(
      var(--ti-button-normal-disabled-text-color),
      var(--ti-button-normal-disabled-border-color),
      var(--ti-button-normal-disabled-bg-color)
    );
  }

  & + & {
    margin-left: 8px;
  }

  &.is-loading {
    position: relative;
    pointer-events: none;
    overflow: initial;

    &:before {
      pointer-events: none;
      content: '';
      position: absolute;
      left: -1px;
      top: -1px;
      right: -1px;
      bottom: -1px;
      border-radius: inherit;
      background-color: var(--ti-button-loading-bg-color);
    }

    .@{svg-prefix-cls} {
      fill: var(--ti-button-info-text-color);
    }

    &.@{button-prefix-cls}--default {
      .@{svg-prefix-cls} {
        fill: var(--ti-button-normal-text-color);
      }
    }
  }

  &.is-round {
    border-radius: calc(var(--ti-button-size-normal-height, 30px) / 2);
  }

  &.is-icon {
    display: inline-flex;
    justify-content: center;
    align-items: center;
  }

  &:not(.is-circle) {
    .@{svg-prefix-cls}.is-text {
      margin-right: var(--ti-button-text-has-svg-icon-margin-right);
    }

    &.is-loading {
      .@{svg-prefix-cls} {
        margin-right: 4px;
        margin-top: 1px;
      }
    }
  }

  &.is-circle {
    border-radius: 50%;
    min-width: var(--ti-button-size-normal-height);
    min-height: var(--ti-button-size-normal-height);
    line-height: 1;
    padding: var(--ti-button-size-normal-padding);

    &.is-hide-boder {
      border: none;
    }
  }

  &.is-circle&--large {
    .button-circle-size(
      var(--ti-button-size-large-height),
      var(--ti-button-size-large-padding)
    );
  }

  &.is-circle&--medium {
    .button-circle-size(
      var(--ti-button-size-medium-height),
      var(--ti-button-size-medium-padding)
    );
  }

  &.is-circle&--small {
    .button-circle-size(
      var(--ti-button-size-small-height),
      var(--ti-button-size-small-padding)
    );
  }

  &.is-circle&--mini {
    .button-circle-size(
      var(--ti-button-size-mini-height),
      var(--ti-button-size-mini-padding)
    );
  }

  &&--primary {
    .button-type(
      var(--ti-button-primary-text-color),
      var(--ti-button-primary-normal-bg-color),
      var(--ti-button-primary-normal-border-color),
      var(--ti-button-primary-hover-bg-color),
      var(--ti-button-primary-hover-border-color),
      var(--ti-button-primary-active-bg-color),
      var(--ti-button-primary-disabled-text-color),
      var(--ti-button-primary-disabled-bg-color),
      var(--ti-button-primary-plain-text-color),
      var(--ti-button-primary-plain-hover-text-color),
      var(--ti-button-primary-plain-bg-color),
      var(--ti-button-primary-plain-hover-bg-color),
      var(--ti-button-primary-plain-border-color),
      var(--ti-button-primary-plain-hover-border-color),
      var(--ti-button-primary-plain-disabled-bg-color),
      var(--ti-button-primary-disabled-border-color),
    );
  }

  &&--success {
    .button-type(
      var(--ti-button-success-text-color),
      var(--ti-button-success-normal-bg-color),
      var(--ti-button-success-normal-border-color),
      var(--ti-button-success-hover-bg-color),
      var(--ti-button-success-hover-border-color),
      var(--ti-button-success-active-bg-color),
      var(--ti-button-success-disabled-text-color),
      var(--ti-button-success-disabled-bg-color),
      var(--ti-button-success-plain-text-color),
      var(--ti-button-success-plain-hover-text-color),
      var(--ti-button-success-plain-bg-color),
      var(--ti-button-success-plain-hover-bg-color),
      var(--ti-button-success-plain-border-color),
      var(--ti-button-success-plain-hover-border-color),
      var(--ti-button-success-plain-disabled-bg-color),
      var(--ti-button-success-disabled-border-color),
    );
  }

  &&--warning {
    .button-type(
      var(--ti-button-warning-text-color),
      var(--ti-button-warning-normal-bg-color),
      var(--ti-button-warning-normal-border-color),
      var(--ti-button-warning-hover-bg-color),
      var(--ti-button-warning-hover-border-color),
      var(--ti-button-warning-active-bg-color),
      var(--ti-button-warning-disabled-text-color),
      var(--ti-button-warning-disabled-bg-color),
      var(--ti-button-warning-plain-text-color),
      var(--ti-button-warning-plain-hover-text-color),
      var(--ti-button-warning-plain-bg-color),
      var(--ti-button-warning-plain-hover-bg-color),
      var(--ti-button-warning-plain-border-color),
      var(--ti-button-warning-plain-hover-border-color),
      var(--ti-button-warning-plain-disabled-bg-color),
      var(--ti-button-warning-disabled-border-color),
    );
  }

  &&--danger {
    .button-type(
      var(--ti-button-danger-text-color),
      var(--ti-button-danger-normal-bg-color),
      var(--ti-button-danger-normal-border-color),
      var(--ti-button-danger-hover-bg-color),
      var(--ti-button-danger-hover-border-color),
      var(--ti-button-danger-active-bg-color),
      var(--ti-button-danger-disabled-text-color),
      var(--ti-button-danger-disabled-bg-color),
      var(--ti-button-danger-plain-text-color),
      var(--ti-button-danger-plain-hover-text-color),
      var(--ti-button-danger-plain-bg-color),
      var(--ti-button-danger-plain-hover-bg-color),
      var(--ti-button-danger-plain-border-color),
      var(--ti-button-danger-plain-hover-border-color),
      var(--ti-button-danger-plain-disabled-bg-color),
      var(--ti-button-danger-disabled-border-color),
    );

    &.is-plain {
      &.is-disabled,
      &.is-disabled:active,
      &.is-disabled:focus,
      &.is-disabled:hover {
        border-color: var(--ti-button-danger-plain-disabled-border-color);
      }
    }
  }

  &&--info {
    .button-type(
      var(--ti-button-info-text-color),
      var(--ti-button-info-normal-bg-color),
      var(--ti-button-info-normal-border-color),
      var(--ti-button-info-hover-bg-color),
      var(--ti-button-info-hover-border-color),
      var(--ti-button-info-active-bg-color),
      var(--ti-button-info-disabled-text-color),
      var(--ti-button-info-disabled-bg-color),
      var(--ti-button-info-plain-text-color),
      var(--ti-button-info-plain-hover-text-color),
      var(--ti-button-info-plain-bg-color),
      var(--ti-button-info-plain-hover-bg-color),
      var(--ti-button-info-plain-border-color),
      var(--ti-button-info-plain-hover-border-color),
      var(--ti-button-info-plain-disabled-bg-color),
      var(--ti-button-info-disabled-border-color),
    );
  }

  &&--text {
    .button-text(
      var(--ti-button-text-color),
      var(--ti-button-text-color-hover),
      var(--ti-button-text-color-active),
      var(--ti-button-text-color-disabled),
      var(--ti-button-text-hover-weight),
    );

    &:hover {
      text-decoration: var(--ti-button-text-hover-text-decoration);
    }

    &.is-disabled:hover {
      text-decoration: none;
    }

    border-radius: var(--ti-button-text-hover-border-radius);

    padding: 0 var(--ti-button-text-padding-horizontal);

    &:has(.@{svg-prefix-cls}) {
      padding: 0 var(--ti-button-text-svg-padding-horizontal);
      color: var(--ti-button-text-has-svg-text-color);
    }

    &:has(.@{svg-prefix-cls}):hover {
      background: var(--ti-button-text-hover-bg-color);
      border-radius: var(--ti-button-text-hover-border-radius);
      color: var(--ti-button-text-has-svg-hover-text-color);
      & .@{svg-prefix-cls} {
        fill: var(--ti-button-text-svg-hover-fill-color);
      }
    }

    &:has(.@{svg-prefix-cls}).is-disabled {
      background: transparent;
      fill: var(--ti-button-text-svg-disabled-fill-color);
      color: var(--ti-button-text-color-disabled);

      & .@{svg-prefix-cls} {
        fill: var(--ti-button-text-svg-disabled-fill-color);
      }

      &:hover {
        fill: var(--ti-button-text-svg-disabled-fill-color);
        background: transparent;
      }
    }

    &.is-only-icon {
      &:hover {
        background: var(--ti-button-text-only-icon-hover-bg-color);
      }
    }

    & .@{svg-prefix-cls} {
      vertical-align: middle;
      fill: var(--ti-button-text-svg-fill-color);
    }

    &.@{button-prefix-cls}.@{button-prefix-cls}--large {
      min-width: var(--ti-button-text-size-large-min-width);
      height: var(--ti-button-text-size-large-height);
      line-height: calc(var(--ti-button-text-size-large-height) - 2px);

      svg {
        width: var(--ti-button-text-size-large-svg-width);
        height: var(--ti-button-text-size-large-svg-height);
      }
    }

    &.@{button-prefix-cls}.@{button-prefix-cls}--medium {
      min-width: var(--ti-button-text-size-medium-min-width);
      height: var(--ti-button-text-size-medium-height);
      line-height: calc(var(--ti-button-text-size-medium-height) - 2px);

      svg {
        width: var(--ti-button-text-size-medium-svg-width);
        height: var(--ti-button-text-size-medium-svg-height);
      }
    }

    &.@{button-prefix-cls} {
      min-width: var(--ti-button-text-size-default-min-width);
      height: var(--ti-button-text-size-default-height);
      line-height: calc(var(--ti-button-text-size-default-height) - 2px);

      svg {
        width: var(--ti-button-text-size-default-svg-width);
        height: var(--ti-button-text-size-default-svg-height);
      }
    }

    &.@{button-prefix-cls}.@{button-prefix-cls}--small {
      min-width: var(--ti-button-text-size-small-min-width);
      height: var(--ti-button-text-size-small-height);
      line-height: calc(var(--ti-button-text-size-small-height) - 2px);

      svg {
        width: var(--ti-button-text-size-small-svg-width);
        height: var(--ti-button-text-size-small-svg-height);
      }
    }

    &.@{button-prefix-cls}.@{button-prefix-cls}--mini {
      min-width: var(--ti-button-text-size-mini-min-width);
      height: var(--ti-button-text-size-mini-height);
      line-height: calc(var(--ti-button-text-size-mini-height) - 2px);

      svg {
        width: var(--ti-button-text-size-mini-svg-width);
        height: var(--ti-button-text-size-mini-svg-height);
      }
    }
  }

  &&--large {
    .button-size(
      var(--ti-button-size-large-font-size),
      var(--ti-button-size-large-height),
      var(--ti-button-size-large-padding-horizontal),
      var(--ti-button-size-large-min-width),
    );

    & + & {
      margin-left: var(--ti-button-size-large-margin-left);
    }
  }

  &&--medium {
    .button-size(
      var(--ti-button-size-medium-font-size),
      var(--ti-button-size-medium-height),
      var(--ti-button-size-medium-padding-horizontal),
      var(--ti-button-size-medium-min-width),
    );

    & + & {
      margin-left: var(--ti-button-size-medium-margin-left);
    }
  }

  &&--small {
    .button-size(
      var(--ti-button-size-small-font-size),
      var(--ti-button-size-small-height),
      var(--ti-button-size-small-padding-horizontal),
      var(--ti-button-size-small-min-width),
    );

    & + & {
      margin-left: var(--ti-button-size-small-margin-left);
    }
  }

  &&--mini {
    .button-size(
      var(--ti-button-size-mini-font-size),
      var(--ti-button-size-mini-height),
      var(--ti-button-size-mini-padding-horizontal),
      var(--ti-button-size-mini-min-width),
    );
  }
}

.@{css-prefix-iconfont}-loading {
  font-size: var(--ti-common-font-size-1);
  line-height: 1;
  animation: rotating 2s linear infinite;
}

@keyframes rotating {
  0% {
    transform: rotateZ(0deg);
  }

  100% {
    transform: rotateZ(360deg);
  }
}
---------------
packages/theme/src/button/aurora-theme.js

export const tinyButtonAuroraTheme = {
  'ti-button-normal-text-color': '#1890ff',
  'ti-button-text-has-svg-hover-text-color': '#40a9ff',
  'ti-button-only-icon-min-width': '80px',
  'ti-button-only-icon-padding-horizontal': '8px',
  'ti-button-only-icon-border-radius': '2px'
}

