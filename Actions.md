Actions 是用于更新 `module state` 的地方, 可以是普通函数, 也可以是异步函数:

```js
const moduleB = {
    namespace: 'moduleb',
    state: {
        title: 'the title of moduleB',
        desc: 'some description for moduleB'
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
            const desc = await Promise.resolve('new description for moduleB');
            return {
               desc
            }
        }
    }
}
```
Action 函数接受一个 `state` 参数和 `payload` 参数, `state` 是 `module` 当前的状态, `payload` 是调用者传递给 Action 函数的参数. Action 的返回值是一个对象, 这个对象可以是一个新的 `state` 对象或者需要被更新的 `state` 对象的一部分.

### 在组件中分发 Action
在 Vue 组件中, 需要使用 `mergeActions` 辅助函数将组件的 `methods` 映射为 `module.actions[action]` 调用（需要先在 Vue 实例中注入 `modules`）：
```js
import { mergeActions } from 'revuejs';

export default {
  // ...
  methods: {
    ...mergeActions([
      'moduleb.changeTitle'      // 映射 this.changeTitle() 为 modulea.actions['changeTitle']()
    ]),
    ...mergeActions({
      updateTitle: 'moduleb.changeTitle' // 映射 this.updateTitle() 为 modulea.actions['changeTitle']()
    })
  }
}
```
### 组合 Actions
当某个 Action 依赖于另一个 Action 的返回数据时, 利用 [async/await](https://tc39.github.io/ecmascript-asyncawait/) 可以按照下面的方式来组合使用 Actions:

```js
// ...

actions: {
        async changeTitle(state, payload){
            const {title} = payload;
            const {desc} = await this.actions.changeDesc(state, payload);
            return Object.assign({}, state, {
                 title,
                 desc
            });
        },
        async changeDesc(state, payload){
            const desc = await Promise.resolve('new description for moduleA');
            return {
               desc
            }
        }
}

// ...
```