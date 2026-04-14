## webpack 如何设置 loader，他们的顺序是怎样的

1. loader 的作用？
  
   主要是将非 js 等文件转换为 webpack 可以处理的模块，这些模块只要包括：css，image, file。将这些文件处理成 js 格式进行处理。

   总结：loader 是转换器，将不同的文件转化成可以让 webpack 处理的功能模块。

2. webpack loader 和插件（plugins）的区别？

    - 作用的对象
        
        loader: 主要文件转换，也就是编译阶段
        
        插件：作用于打包的每一个环节，比如打包前，编译前，编译后等钩子节点。

    - 作用

        loader:  文件转换

        插件： 扩展，主要是在各个生命周期扩展没一个生命周期的功能（如：环境变量注入， 代码压缩等）

    - 本质

        loader: 转换器

        插件： 扩展器

    
3. 如何配置 loader？

    less 文件编译距离：
    
    顺序从后往前
    ```js
    ['style-loader', 'css-loader', 'less-loader']
    ```

