## react 与 不可变数据
- Immer
  ```js
    import produce from 'immer';
    const [user, setUser] = useState()
    setUser(produce(user, draft) => {
        draft.name = '123'
    })


  ```