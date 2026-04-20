## vite 相比 webpack 有什么优势

1. 打包优势

    vite

    - vite通过 import 这种模块机制，动态加载需要的 js 或者 css 文件（按需加载）
    - vite 在开发阶段 完全不打包 但会通过 esbuild 这个工具对第三方依赖包进行预构建以及缓存
    - 什么是依赖预构建
    
        1. 把 CommonJS → 浏览器能用的 ESM
        2. 把几千个小模块（lodash-es）合并成少数文件，减少大量 http 请求
        3. 缓存到 .vite/deps，下次启动不用重做
        
     - 生产环境：使用rollup打包（并行处理文件，预缓存能力，打包时间会比webpack略块）

    webpack

    - 全量打包，耗时

   

2. vite 真的快吗？
   
   大型项目

   page a -》b
   
   也会有loading的等待， 且等待时间较长 反而全量打包的webpack更快

   init 页面也会有较长时间的等待

   小型项目：

   vite的提升非常明显