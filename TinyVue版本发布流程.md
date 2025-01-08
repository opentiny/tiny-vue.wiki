## 一、先确定需要发布版本的内容范围
* 确定本次版本需要发布哪些新特性
* 确定本次版本需要修复的bug范围
* 拉取release-3.x.0分支

## 二、需要跑通所有的e2e测试用例
* 使用github-action跑通所有测试用例(https://github.com/opentiny/tiny-vue/actions/workflows/test-e2e-all.yml)
* 排查和修复报错的测试用例

## 三、发布测试包，构建测试官网
* 排查和修复发布测试包发现的组件库发布问题
* 排查和修复发布测试官网中发现的构建问题

## 四、所有问题都修复后,打tag并自动发布正式包和生成releaseNote
* git tag -a v3.21.0 -m '发布3.21.0版本'  生成tag
* git push origin v3.21.0
* 执行完前两步后会自动触发自动发布脚本：https://github.com/opentiny/tiny-vue/actions/workflows/auto-all-publish.yml

## 五、发布TinyVue正式官网
* 将生成的releaseNote复制到官网更新日志
* 等TinyVue包都入库后发布正式官网

