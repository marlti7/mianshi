## 用 generator 模拟 async-await

### aysnc/await本质上 Generator + 自动执行器

执行器做三件事：
1. 递归调用 .next() 自动执行
2. 用 Promise.resolve() 包装 yield 的值
3. 用 .thorw() 传递错误