## react 和 vue 的区别

1. 数据的可变性与数据修改

    ```js
    const a = {
        name: '11'
    }
    ```
- react 数据不可变，单向数据流，要通过setState生成新引用地址数据

    ```js
    setState({
        ...a,
        name: '22'
    })
    ```

- vue 数据可变，直接原对象修改，双向数据绑定

  ```js
  a.name == '22'
  ```

2. 模板与jsx

- 页面结构表达的区别
- html的区别


    vue通过模板 Vue源码实现是把options挂载到Vue核心类上，然后再new Vue({options})拿到实例 通过各种api 所以开发起来很快速

    react 函数式编程思想 只关注底层 减少this引起的副作用

3. 性能优化

- react 需要前端做更多 useMemo,react.memo,useCallback
- vue 需要做的优化很少
- vue性能要比react好（dom diff算法有差异 vue是双向链表，边对比，边更新DOM； react是patch diff单向链表，统一操作批量更新DOM）