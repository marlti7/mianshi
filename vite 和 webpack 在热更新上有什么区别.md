## vite 和 webpack 在热更新上有什么区别

1. webpack 热更新

找依赖 -> 重新打包 -> 替换bundle

慢的点在于： 打包范围

依赖链： webpack 要找到谁依赖了这个文件？ 

button.vue 被 page.vue 引用， page.vue 被 main.js 引用

button -> page -> main

重新打包相关的模块： button.vue 自己和相关依赖链上文件都重新编译，最终产出一个 更新片段（hot update chunk）

发送一个更新请求并替换：通过 websocket 把更新片段发送给浏览器，在浏览器里替换掉旧的bundle, 再触发一次组件重新渲染


2. vite 热更新

精准定位 -> 单文件编译 -> 原生替换

vite 原生ESM机制

监听文件变化： chokidar 直接监听 button.vue 瞬间直接定位 button.vue

编译阶段：vite不分析依赖链，直接button.vue进行编译，编译结果就是ESM文件

发送更新指令: websocket告诉浏览器 button.vue变了 重新请求一下

替换：原生ESM 只替换一个文件，button.vue 这一个ESM文件， 再重新渲染

总结： vite 为什么块？不全量打包，精准打包，并且依赖了原生ESM能力实现单文件的替换；webpack 为什么慢，分析依赖链，对于依赖链重新打包生成bundle文件，并替换bundle文件重新渲染