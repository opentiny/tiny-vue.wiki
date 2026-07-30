## 一、先确定需要发布版本的内容范围
* 确定本次版本需要发布哪些新特性
* 确定本次版本需要修复的bug范围
* 拉取release-3.x.0分支   ----------实际操作时，建议先跑完 **测试和版本号** 之后，再拉release分支

## 二、需要跑通所有的e2e测试用例
* 使用github-action跑通所有测试用例：https://github.com/opentiny/tiny-vue/actions/workflows/test-e2e-all.yml
* 排查和修复报错的测试用例

## 三、发布测试包，构建测试官网，跑通测试官网所有e2e测试用例
### 1、发布所有测试包
* 使用正则搜索批量替换版本号 `"version": "3.25.\d{1,2}"`，替换为3.26.0,  合入`dev`分支后，发布测试包。 【vue-docs也要升版本号】
* 发布所有测试包流水线（组件、vue-docs、theme、renderless等）：https://github.com/opentiny/tiny-vue/actions/workflows/dispatch-all-publish-alpha.yml 
* 排查和修复发布测试包发现的组件库发布问题, 通过：https://opentiny.github.io/tiny-vue/zh-CN/os-theme/overview ，仅证明**源码发的官网**没问题。
 
### 2、如果需要发补丁包可以使用如下流水线
* 组件补丁包流水线：https://github.com/opentiny/tiny-vue/actions/workflows/dispatch-ui-publish-alpha.yml
* renderless、theme、vue-docs补丁包流水线：https://github.com/opentiny/tiny-vue/actions/workflows/dispatch-renderless-theme-publish-alpha.yml
* 排查和修复发布测试包发现的组件库发布问题
### 3、构建发布测试官网，并跑通所有测试用例
* 修复完成相关问题后，重新发布最新vue-docs包（若无相关修改可无需更新）后发布测试官网：
* 测试官网web-doc构建发布流水线：https://github.com/opentiny/tiny-vue-web-doc/actions/workflows/auto-deploy-site.yml
* 排查和修复发布测试官网中发现的构建问题. （在线测试官网: https://opentiny.github.io/tiny-vue-web-doc， 随便点击浏览是否正常），证明**发的alpha包**没问题
* 排查和修复所有未通过的e2e测试用例. （回到步骤2地址，打开E2E Test All， 从右上Run workflow时，复制测试官网地址进去后测试。）

## 四、所有问题都修复后,打tag并自动发布正式包和生成releaseNote
* 使用dev分支拉取release分支`release-3.25.0` 并打tag
* 执行命令`git tag -a v3.25.0 -m '发布3.25.0版本'`  生成tag
* 执行命令`git push origin v3.25.0` 推送tag
* 执行完前两步后会自动触发自动发布脚本：https://github.com/opentiny/tiny-vue/actions/workflows/auto-all-publish.yml

## 五、发布TinyVue正式官网
* 更新 tiny-vue/examples/site/package.json 的**版本号**
* 将对应版本生成的releaseNote复制到**官网更新日志** `changelog.md` `changelog-en.md`： https://github.com/opentiny/tiny-vue/tags
* 删除最旧版本的更新日志信息，仅保留三个版本。  推送到release分支上，再同步回dev分支。
* **更新playground组件**版本。
```javascript
- const VERSION = 'tiny-vue-version-3.24'
+ const VERSION = 'tiny-vue-version-3.25'
const NOTIFY_KEY = 'tiny-vue-playground-notify'
const LAYOUT = 'playground-layout'
const LAYOUT_REVERSE = 'playground-layout-reverse'

const searchObj = new URLSearchParams(location.search)
const tinyMode = searchObj.get('mode')
const tinyTheme = searchObj.get('theme')
const isMobileFirst = tinyMode === 'mobile-first'
const isSaas = tinyTheme === 'saas'
const isPreview = searchObj.get('openMode') === 'preview' // 是否多端弹窗预览

- const versions = ['3.24', '3.23', '3.22']
+ const versions = ['3.25', '3.24', '3.23']
```
* 等TinyVue包都入库后发布正式官网
* 发布vue-docs 包： 在github action **Dispatch Renderless Theme Runtime**中，分支一定选择 **release分支**， run workflow时填写：**docs** 即可发包。
* 执行完再看下新版本是否已发布：https://www.npmjs.com/package/@opentiny/vue-docs?activeTab=versions

1. **组件示例的文档 更新**：  找志超，其和来更新“数据库”中的版本  【华为云控制台上，更新版本号】 
2. **文档页面与changelog 更新**: 需要更新 `https://github.com/opentiny/docs` 仓库，本地启动命令执行后， 进入`tiny-vue`目录再执行：
```bash
git checkout dev
git pull origin dev
```


后续，请到内部发部官网，伏羲先上车，再变更、流水线。

## 六、后续正式包补丁版本发布
* 后续所有的补丁版本发布都要打tag并生成releaseNote

