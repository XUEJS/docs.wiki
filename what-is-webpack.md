**webpack** 是一个 **模块打包** 工具。

WebPack 获取模块的依赖关系，并产生表示这些模块的静态资产

![modules with dependencies ---webpack---> static assets](http://webpack.github.io/assets/what-is-webpack.png)

## 为什么要开发另外的模块打包工具?

现有的模块打包工具不适合用于大型项目（大的单页应用程序）。最紧迫的原因是开发其他的模块打包工具，可以通过模块化把[代码分割](Code Splitting)和静态资产完美地结合在一起。

我试图扩大现有的模块打包工具，但它不可能实现所有目标。

## 目标

* 把依赖关系树拆分成块，按需加载
* 保持较低的初始加载时间
* 每个静态资产应该对应一个模块
* 可以将第三方库作为模块集成
* 可以自定义每一个模块捆绑部件
* 适用于大项目

## How is webpack different? //怎么样的WebPack有什么不同？

#### [[Code Splitting]]

webpack has two types of dependencies in its dependency tree: sync and async. Async dependencies act as split points and form a new chunk. After the chunk tree is optimized, a file is emitted for each chunk.
WebPack有两种类型的依赖关系树的依赖关系：同步和异步。异步依赖作为分割点，形成一个新的块。后的组块树进行了优化，一个文件被发射的每个组块。

Read more about [[Code Splitting]].
了解更多关于[代码分裂](Code Splitting)。

#### [[Loaders]] //装载机

webpack can only process JavaScript natively, but loaders are used to transform other resources into JavaScript. By doing so, every resource forms a module.
WebPack只能处理JavaScript的本身，但加载器用于将其他资源成JavaScript。通过这样做，每一个资源构成的模块。

Read more about [[Using loaders]] and [[Loaders]].
了解更多关于[使用装载机](Using loaders)和[装载机](Loaders)。

#### Clever parsing //聪明的解析

webpack has a clever parser that can process nearly every 3rd party library. It even allows expressions in dependencies like so `require("./templates/" + name + ".jade")`. It handles the most common module styles: [[CommonJs]] and [[AMD]].
WebPack有一个聪明的分析器，可以处理几乎所有的第三方库。它甚至允许依赖关系表达式像这样`require（"./templates/" + name + ".jade"）。它可以处理最常见的模块风格：[[CommonJS]] 的[[AMD]]。

Read more about [[expressions in dependencies | Context]], [[CommonJs]] and [[AMD]].
了解更多关于[依赖关系的表达](expressions in dependencies | Context)，[[CommonJS]] 的 [[AMD]]。

#### [[Plugin system | plugins]] //插件系统

webpack features a rich plugin system. Most internal features are based on this plugin system. This allows you to customize webpack for your needs and distribute common plugins as open source.
的WebPack拥有丰富的插件系统。大多数的内部功能都基于这个插件系统。这使您可以根据需要自定义的WebPack和分发常见的插件，开源。

Read more about [[Plugins]].
了解更多关于[插件](Plugins)。