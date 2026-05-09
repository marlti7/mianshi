## 如何自主设计一个vue路由系统

1. 监听 url 变化

    hash、history  监听浏览器地址栏变化

    hash hashchange

    history popState pushState replaceState 修改 url

2. 路由表 和 路由匹配

    配置表 路由对象 path component

3. 响应式路由状态

    currentRoute 状态 url 变化 驱动试图更新

4. 视图渲染

    route-view

5. 导航方法

    push

    replace 支持编程式导航