## 如何实现primise

1. 搭建基础机构： 定义 pending/fulfilled/rejected 三种状态，和两个回调函数队列 onFulfilledCallbacks、onRejectedCallbacks。

2. 实现状态变更： 实现 resolve 和 reject 方法，
确保状态只能从 pending 单向流转，并在状态变更后，执行所有缓存的回调。

3. 实现核心 then 方法： then 方法必须返回一个新的promise。根据当前状态，选择是异步执行回调（使用微任务 queueMicrotask）, 还是将回调存入队列。同时处理好值穿透。

4. 实现 Promise 解析过程： 编写 resolvePormise 函数，严格按照A+规范，分类处理 then 回调返回的各种值，包含循环引用、Promise、thenable对象和普通值。