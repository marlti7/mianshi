## this指向问题

下面的例子不涉及 apply 或者 call

1. 普通函数

  ```js
  function a() {
    //这里的this 指 window
    console.log(this.name)
  }

  a() //undefined
  ```

2. 对象函数的调用

    ```js
    const a = {
        name: 's',
        getName() {
            console.log(this.name)
        }
    }
    //谁调用就指向谁
    a.getName() //s
    
    const b = a.getName
    b() //undefined
    ```

3. 箭头函数

- this 继承外层作用域，在定义的时候就确定了，不会有任何变化

    ```js
    const a  = {
        name: 's',
        getName: () => {
            console.log(this.name)
        }
    }
    a.getName() //undefined


    class A {
        name= 's';
        getName = () => {
            console.log(this.name)
        }
    }
    const a = new A()
    a.getName() //s
    ```
