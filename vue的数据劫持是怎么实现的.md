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