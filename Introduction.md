[Revuejs](https://github.com/dwqs/revuejs) 是一个轻巧的、便利的且针对 [Vuejs 2](https://github.com/vuejs/vue) 的状态管理工具. Revusjs 的目的并不在于取代 [vuex](https://github.com/vuejs/vuex), 只是尝试去简化 vuex 的一些规范流程. vuex 在设计理念上是推荐使用"单向数据流"的思想来管理应用状态, 在其背后, 有一套规范模式来约束应用状态的改变: 

![vuex](https://vuex.vuejs.org/zh-cn/images/vuex.png) 

在 vuex 的规范模式下开发, 我们会写很多模板类的代码, 为了完成一个 `action` 操作, 可能会在多个文件之间来回切换. 随着应用越来越复杂, 需要管理的 `module state` 越来越多时, 这种书写模板类代码和文件频繁切换的 '无用功', 多少会影响开发效率; 而 Revuejs 希望能减少模板类代码的书写和文件的来回切换, 简化 vuex 的一些规范流程, 以提高开发效率. 当然, 如果您喜欢 [mobx](https://github.com/mobxjs/mobx) 的开发方式, 也可以尝试使用 [vue-mobx](https://github.com/dwqs/vue-mobx).

Revuejs 没有提供任何新的概念, 如果您需要更复杂的 `state` 控制和管理, 推荐使用 `vuex`.