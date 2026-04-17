## react native 底层架构演变

1. 旧架构（<0.68）
    
 - 通信方式： js bridge, 异步 + JSON 序列化
- 模块加载： 所有的 Native modules（相机，蓝牙，文件系统等）在APP启动时全部初始化，不管你用不用

- 引擎： JSCore(JavascriptCore)
- 渲染引擎： Shadow 线程（计算布局） + UI 主线程（原生组件渲染）

2. 新架构（>=0.68）

- 通信方式： JSI(js interface), 直接c++引用，可同步调用
- 模块加载： 按需懒加载，只有第一次调用某个模块时，它才被初始化。大幅减少 APP 启动时间

- 引擎： Hermes

- 渲染引擎： 渲染结构同步执行。旧架构里布局计算和渲染需要等待Bridge传递，现在Fabric可以让两个步骤同一帧内完成