Actions 是用于更新 `module state` 的地方, 可以是普通函数, 也可以是异步函数:

```js
const moduleA = {
    namespace: 'modulea',
    state: {
        title: 'the title of moduleA',
        desc: 'some description for moduleA'
    },
    actions: {
        changeTitle(state, payload){
            // print old title
            console.log(state.title);
            const {title} = payload;
            return Object.assign({}, state, {
                 title
            });
        },
        async changeDesc(state, payload){
            const desc = await Promise.resolve('new description for moduleA');
            return {
               desc
            }
        }
    }
}
```
Action 函数接受一个 `state` 参数和 `payload` 参数, `state` 是 `module` 当前的状态, `payload` 是调用者传递给 Action 函数的参数对象.