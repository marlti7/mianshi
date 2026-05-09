## vue的数据劫持是怎么实现的

    this.data.name = 'er';


vue2 Object.defineProperty

vue3 proxy

1. 监听范围

    - defineProperty 是递归监听所有对象的属性
    - proxy 是监听对象整体，而不是某个属性

2. 数组支持

    - vue2 defineProperty 无法监听数组长度以及数组某一项的变化

    ```js
    arry[index] = "xxx"
    arry.length = 100
    ```


### vue3为什么使用proxy拦截数据

#### 深层监听
Proxy
- 自动监听嵌套对象和数组的变化

Object.defineProperty
- 需要递归遍历对象

#### 新增 或 删除属性
Proxy
- 支持直接监听

Object.defineProperty
- 需要手动调用 Vue.set Vue.delete

#### 数组索引修改
Proxy
- 支持直接监听


Object.defineProperty
- 需要重写数组方法 push，slice等

#### 性能
Proxy
- 惰性代理 仅在访问触发

Object.defineProperty
- 初始化 全量劫持 内存占用高
