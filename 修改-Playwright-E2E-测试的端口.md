E2E 测试用例启动和 codegen 启动的默认端口都是 3101，意味着需要先执行 pnpm site 命令启动本地工程，但是 pnpm site 默认启动的是全量的 demo，部分组件 demo 较多，使用 codegen 页面会比较卡，需要换成 pnpm dev 命令启动 7130 端口。

还有就是如果端口冲突了，pnpm site 未启动 3101，而是启动了 3102 或者别的端口，E2E 测试用例将会失败。

那么怎么修改 Playwright E2E 测试的端口呢？

修改 E2E 启动端口：
examples/vue3/playwright.config.js 中修改

```
const origin = 'http:localhost:7130'

const baseURL = `${origin}/pc/`
```

修改 codegen 端口：
examples/vue3/package.json 中的 codegen 脚本命令改成：`playwright codegen localhost:7130`
