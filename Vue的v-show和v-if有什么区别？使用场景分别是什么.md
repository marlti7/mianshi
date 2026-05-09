## Vue 的 v-show 和 v-if 有什么区别？使用场景分别是什么？


区别：
- v-show display dom 节点一直存在
- v-if 通过条件判断 是否渲染元素 false的话 不会渲染到dom中

使用场景:
- v-show 性能开销小 频繁切换
- v-if 条件变化不太频繁的场景使用 性能开销大