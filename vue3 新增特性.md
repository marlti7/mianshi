## vue3 新增特性
- fragments
- Teleport
- composition api
- createRenderer

### fragments
- 多个根节点
```js
<template>
    <header></header>
    <main></main>
    <footer></footer>
</template>
```

### Teleport
任意门

modals、toast等
```js
<button @click="showToast">
    open toast
</button>

//to 目标位置
<template to="#teleport-targer">
    <div v-if="visible">
        <div class="toast-msg">
            hello toast
        </div>
    </div>
</template>
```

### createRenderer
创建自定义渲染器

如canvas
```js
import {createRenderer} from "@vue/runtime-core"
const { render, createApp } = createRender({
    patchProp,
    insert,
    remove,
    createElement,
})

export { render, createApp }
```

### composition api
