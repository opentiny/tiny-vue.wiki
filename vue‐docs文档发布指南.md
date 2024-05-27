步骤：
1. TinyVue官网文档在 examples/sites 目录，包名：@opentiny/vue-docs
2. 发布前先更新 changelog(demos/pc/webdoc/changelog.md)
3. 然后修改版本号：pacakge.json 文件中的 version，比如：2.2.21(先看下上一个版本：https://www.npmjs.com/package/@opentiny/vue-docs?activeTab=versions)
4. 直接在 sites 下执行：pnpm pub 命令
5. 执行完再看下新版本是否已发布：https://www.npmjs.com/package/@opentiny/vue-docs?activeTab=versions
