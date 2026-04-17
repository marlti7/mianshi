## React 如何避免不必要的渲染
1. React.memo

```js
const UserCard = ({name} => {
    return <div>{{name}}</div>
})

export default React.memo(UserCard)
```


2. useMemo
```js
const Parent = () => {
    const [count, setCount] = useState(0)
    const user = useMemo(() => {name: '122'}, [])
    return (
        <div>
            <button onClick={() => {setCount(count+ 1)}}>count: {count}</button>
            <UserCard {...user} />
        </div>
    )
}

```

3. useCallback
```js
const Parent = () => {
    const [count, setCount] = useState(0)
    const handleClick = useCallback(() => {console.log('click')}, [])
    return (
        <div>
            <button onClick={() => {setCount(count+ 1)}}>count: {count}</button>
           <div onClick={handleClick}></div>
        </div>
    )
}

```
