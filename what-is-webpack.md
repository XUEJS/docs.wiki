**webpack** 是一个 **模块 打包**.

webpack takes modules with dependencies and generates static assets representing those modules.

WebPack需要具有依赖性的模块，并产生表示这些模块的静态资产

![modules with dependencies ---webpack---> static assets](http://webpack.github.io/assets/what-is-webpack.png)

## Why another module bundler?
为什么另一个模块打捆


Existing module bundlers are not well suited for big projects (big single page applications). The most pressing reason for developing another module bundler was [[Code Splitting]] and that static assets should fit seamlessly together through modularization.
现有的模块捆扎机不适合很好的大项目（大单页的应用程序）。最紧迫的原因，开发其它模块打捆是[代码分割](Code Splitting)和静态资产应该符合完美地结合在一起，通过模块化

I tried to extend existing module bundlers, but it wasn't possible to achieve all goals.
我试图延长现有的模块捆扎机，但它不可能实现所有目标。

## Goals

* Split the dependency tree into chunks loaded on demand //拆分依赖关系树成块按需加载
* Keep initial loading time low //保持初始加载时间低
* Every static asset should be able to be a module //每静态的资产应该能是一个模块
* Ability to integrate 3rd-party libraries as modules //能够整合第三方库，模块
* Ability to customize nearly every part of the module bundler //能够接近自定义模块打捆的每一个部分
* Suited for big projects //适用于大项目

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

Read more about [[Plugins]].