任务清单：https://github.com/orgs/opentiny/projects/8/

## 本地启动和验证

```
git clone git@github.com:opentiny/tiny-vue.git
git checkout ospp-2024/004-nuxt-support
pnpm i
pnpm dev:nuxt
```

访问：[http://localhost:3000/](http://localhost:3000/)。

验证功能点：
1. 增加tiny-vue-nuxt模块
2. 改造TinyVue代码，以适应Nuxt环境
3. 支持Vue2和Vue3，在Vue2和Vue3项目中走通nuxt插件使用流程
4. 完善对应的自动化测试
5. 补充对应的使用文档

## 发布 alpha 版本验证

发布 @opentiny/nuxt 测试包，并在 Nuxt3 项目中安装和使用 TinyVue。

## 问题