## 对 vue 的响应式系统的理解，以及它是如何实现数据的双向绑定的

数据劫持 依赖追踪 实现视图和数据实时联动

### vue2的响应式原理
1. 数据劫持 Object.defineProperty getter setter 拦截属性的访问和修改 实现响应式
- getter 读取数据时，收集依赖 Watcher
- setter 修改数据 通知依赖更新

2. 依赖收集
- Dep 存储依赖该属性所有的 Watcher
- 属性被访问，将 Watcher 添加到 Dep 当中

3. 通知更新
- 属性发生变化时，触发 setter Dep通知所有Watcher执行更新逻辑
4. 模板更新
- Watcher 负责更新dom，vdom + diff算法 vue只更新必要的部分，提升性能

5. 总结

    Vue2 响应式 = 在 getter 收集依赖，在 setter 触发更新

### vue3的响应式原理
Proxy Object.defineProperty
1. Proxy优势（不是劫持某个属性，而是“代理整个对象”）

    可以监听动态的属性添加和删除
- 支持对数组，Map，Set等复杂的数据结构监控

2. Reactive 和 Ref
- reactive 将对象包装成响应式对象
- ref 包装基本数据类型 或者单个值为响应式

3. 依赖追踪和触发更新

    effect 函数收集依赖

4. 总结
   
    Vue3 响应式 = 用 Proxy 拦截读写，在 get 时 track，在 set 时 trigger，驱动 effect 重新执行
