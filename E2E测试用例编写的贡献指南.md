本项目使用 Playwright 的 Node API 实现 E2E 测试。

## 一、安装本地测试环境
1. 先安装好项目的npm依赖
在项目根目录下：
```bash
pnpm install
```

2. 安装测试用的浏览器
在项目根目录下：
```bash
pnpm install:browser
```
或者参考Playwright官网：[浏览器安装教程](https://playwright.dev/docs/browsers#install-browsers)，[使用浏览器 channels](https://playwright.dev/docs/browsers#google-chrome--microsoft-edge)

3. 安装vscode插件（推荐）

推荐给vscode安装拓展：[Playwright Test for VSCode](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright)，方便开发时使用。

## 二、编写E2E测试用例
1. 目录说明

我们目前使用官网文档上示例作为 E2E 测试用例的场景，每个示例文件对应着一个 E2E 测试文件。

以 PC 端的 alert 组件为例，它的**测试文件和示例文件**分别是：`examples/sites/demos/pc/app/alert/**.spec.ts`、`examples/sites/demos/pc/app/alert/**.vue`。

官网示例**对应的本地页面地址**是 `http://localhost:3101/tiny-vue/zh-CN/os-theme/components/alert#[demoId]`，测试用例将会运行在这个地址的页面上。

**Playwright 配置文件**在`internals/playwright-config/src/index.js`和`examples/vue3/playwright.config.js`。

2. 编写测试用例

用现有的测试用例`examples/sites/demos/pc/app/alert/basic-usage.spec.ts`以及demo文件`examples/sites/demos/pc/app/alert/basic-usage.vue`来说明:
```vue
<template>
  <div>
    <tiny-alert description="type 为默认值 info"></tiny-alert>
    <tiny-alert type="error" description="type 为 error"></tiny-alert>
    <tiny-alert type="success" description="type 为 success"></tiny-alert>
    <tiny-alert type="warning">
      <template #description> type 为 warning </template>
    </tiny-alert>
  </div>
</template>

<script>
import { Alert } from '@opentiny/vue'

export default {
  components: {
    TinyAlert: Alert
  }
}
</script>

```

```ts
import { test, expect } from '@playwright/test'

test('Alert 基本用法', async ({ page }) => {
  page.on('pageerror', (exception) => expect(exception).toBeNull())
  await page.goto('alert#base')

  // 警告可见
  const alertSuccess = page.locator('.tiny-alert--success')
  await expect(alertSuccess).toBeVisible()

  // 状态图标存在
  const icon = alertSuccess.locator('.tiny-alert__icon').first()
  await expect(icon).toBeVisible()

  // 提示内容存在
  const content = alertSuccess.locator('.tiny-alert__content')
  await expect(content).toBeVisible()

  // 点击关闭按钮，警告消失
  const close = alertSuccess.locator('.tiny-alert__close')
  await expect(close).toBeVisible()
  await close.click()
  await expect(alertSuccess).toBeHidden()
})

```

3. 使用Playwright的录制生成代码

可以使用命令启动：`pnpm codegen`

或者用Playwright Test for VSCode。点击vscode左侧侧边栏的“Testing”标签，在展开的面板下点击“Record new”

