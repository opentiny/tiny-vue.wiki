主要修改以下三处：

- `packages/theme/src/svgs/my-icon.svg`
- `packages/vue-icon/index.ts`
- `packages/vue-icon/src/my-icon/index.ts`

只写 pc 模板的代码，saas 的通过以下脚本自动生成（生成 `vue-icon-saas/index.ts` 中的代码）。

```bash
pnpm create:icon-saas
```

`packages/theme/src/svgs` 里的 xxx.svg 需要拷贝一份到 `packages/theme-saas/src/svgs` 中。

参考：[#3357](https://github.com/opentiny/tiny-vue/pull/3357)