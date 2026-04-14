## vite 相比 webpack 有什么优势

1. 打包优势

    vite

    - vite通过 import 这种模块机制，动态加载需要的 js 或者 css 文件，不会将所有文件进行打包（按需加载）
    - vite 在开发阶段也会通过 esbuild 这个工具对第三方依赖包进行打包以及缓存

    webpack

    - 全量打包，耗时

2. vite 真的快吗？
   
   大型项目

   page a -》b
   
   也会有loading的等待， 且等待时间较长 反而全量打包的webpack更快

   init 页面也会有较长时间的等待

   小型项目：

   vite的提升非常明显