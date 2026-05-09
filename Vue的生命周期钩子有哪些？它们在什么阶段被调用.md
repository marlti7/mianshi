## Vue 的生命周期钩子有哪些？它们在什么阶段被调用？

### Vue2 生命周期
1. 创建阶段

- beforeCreate 实例初始化之后，数据观测和事件尚未设置

- created 实例创建完成 dom 未生成

2. 挂载阶段
- beforeMount 挂载之前调用 模板已经编译成渲染函数
- mounted 挂载完成 dom已生成

3. 更新阶段
- beforeUpdate 数据更新后，视图更新前调用
- updated 视图更新后调用

4. 销毁阶段
- beforeDestroy 实例销毁前调用 仍可访问实例
- destroyed 事件监听、子实例均被移除
5. keep-alive 特有生命周期钩子
- activated 组件被激活时调用
- deactivated 组件被停止时调用


### Vue3 生命周期
1. 创建阶段
- onBeforeMount => vue2 beforeMount
- onMounted => vue2 mouted
2. 更新阶段
- onBeforeUpdate => vue2 beforeUpdate
- onUpdated => vue2 updated
3. 销毁阶段
- onBeforeUnmounted => vue2 beforeDestory
- onUnmounted =》 vue2 destoryed
4. 新增钩子
- onRenderTracked: 响应式依赖被收集时触发
- onRenderTriggered: 响应式依赖更新时触发
- onActivated: vue2 activated
- onDeactivated: vue2 deactivated