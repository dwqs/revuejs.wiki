[Revuejs](https://github.com/dwqs/revuejs) is a light-weight and handy state management for [Vuejs 2](https://github.com/vuejs/vue). Revuejs would be designed to simplify vuex's processes, not to replace vuex.  Vuex in the design concept is recommended to use the "one-way data flow" to manage the application of the idea, on its back, there is a set of normative models to constrain the application state changes:

[Revuejs](https://github.com/dwqs/revuejs) 是一个轻巧的、便利的且针对 [Vuejs 2](https://github.com/vuejs/vue) 的状态管理工具. Revusjs 的目的并不在于取代 [vuex](https://github.com/vuejs/vuex), 只是尝试去简化 vuex 的一些规范流程. vuex 在设计理念上是推荐使用"单向数据流"的思想来管理应用状态, 在其背后, 有一套规范模式来约束应用状态的改变: 

![vuex](https://vuex.vuejs.org/zh-cn/images/vuex.png) 

Developed in vuex normative mode, we will write a lot of template code. For completing an action, may switch back and forth between multiple files. As applications become more complex and need to manage more and more `module state`, writing template code and files often switch is "useless", and it will affect the development efficiency, But Revuejs hope to reduce the writing of the template code and the switch back and forth of the file, simplify vuex some normative processes to improve development efficiency. Of course, if you like the development paradigm of [mobx](https://github.com/mobxjs/mobx), just try to use [vue-mobx](https://github.com/dwqs/vue-mobx).	

在 vuex 的规范模式下开发, 我们会写很多模板类的代码. 为了完成一个 `action` 操作, 可能会在多个文件之间来回切换. 随着应用越来越复杂, 需要管理的 `module state` 越来越多时, 这种书写模板类代码和文件频繁切换的 '无用功', 多少会影响开发效率; 而 Revuejs 希望能减少模板类代码的书写和文件的来回切换, 简化 vuex 的一些规范流程, 以提高开发效率. 当然, 如果您喜欢 [mobx](https://github.com/mobxjs/mobx) 的开发方式, 也可以尝试使用 [vue-mobx](https://github.com/dwqs/vue-mobx).

Revuejs doesn't provide any new concepts, if you need to more complex state control and management, it is recommended to use` vuex`.

Revuejs 没有提供任何新的概念, 如果您需要更复杂的 `state` 控制和管理, 推荐使用 `vuex`.