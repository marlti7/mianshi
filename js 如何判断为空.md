## js 如何判断为空 空包含数组，对象，字符串，0，undefined,null,空map，空set

```js
function isEmpty(val) {
    if(val === undefined || val === null) {
        return true
    }
    if(typeof val === 'number' && val === 0) {
        return true
    }
    if(typeof val === 'string' && val === "") {
        return true
    }
    if(Array.isArray(val) && val.length === 0) {
        return true
    }
    if(typeof val === 'object' && !Array.isArray(val)) {
        if(Object.propertype.toString.call(val) === [object Object]) {
            if(Object.keys(val).length === 0) {
                return true
            }
        }
        if(Object.propertype.toString.call(val) === [object Map]) {
            if(val.size === 0) {
                return true
            }
        }
        if(Object.propertype.toString.call(val) === [object Set]) {
            if(val.size === 0) {
                return true
            }
        }
    }
    return false
}
```