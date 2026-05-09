## Vue 常用的修饰符有哪些，有什么应用场景

### 修饰符

- 表单修饰符
- 事件修饰符
- 鼠标按键修饰符
- 键值修饰符
- v-bind 修饰符


### 修饰符作用
- 表单修饰符

  input v-model

- lazy
```js
<input type="text" v-model-lazy="value" />
<p>{{value}}</p>
```
- trim
- number
```js
<input type="number" v-model-number="age" />
```


### 事件修饰符

事件捕获
- stop
    
    阻止事件冒泡 @click.stop（等价event.stopPropagation）
- prevent

    阻止默认行为 @click.prevent(event.preventDefault)
- self

    只有当前元素自身的时候触发处理函数 @click.selt
- once

    只触发一次 第二次不会触发 @click.once
- capture

    使事件触发从包含这个元素 顶层开始往下触发
- passive

    滚动 onscroll .lazy

```js
<div v-on:scroll.passive></div>
```
- native

    监听原生事件


### 鼠标按钮修饰符

左键 右键 中键
- left （@click.left）
- right
- middle

### 键盘修饰符

onkeyup onkeydown keycode



### v-bind 修饰符

- 属性进行操作
- async

    对 props 进行双向绑定
