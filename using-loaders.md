# 什么是加载器?

Loaders are transformations that are applied on a resource file of your app. They are functions (running in node.js) that take the source of a resource file as the parameter and return the new source.
加载器就是在你的app中应用于资源文件的转换。他们是函数（在Node.js中运行），取一个资源文件作为参数的来源，并返回新的源。

例如，您可以使用加载器来告诉的 WebPack 加载的是 CoffeeScript 还是 JSX。

## 加载器功能

* Loaders can be chained. They are applied in a pipeline to the resource. The final loader is expected to return JavaScript, the other can return arbitrary format (which is passed to the next loader)
加载器可以链接。它们被施加于一个管道到资源。最终的加载应返回的JavaScript，其他可以返回任意的格式（其被传递到下一个装载机）

* 加载器是可以同步和异步的。

* Loaders run in node.js and can do everything that's possible there. //装载机在node.js中运行，并尽一切可能存在。

* 加载器接受查询参数。这可以用于将配置传递给加载程序。

* 加载器能够在配置中绑定 extension / RegExps

* 加载器可以通过 `npm` 发布 / 安装

* Normal modules can export a loader in addition to the normal `main` via `package.json` `loader`.
普通模块除了出口装载机正常主通过的package.json  装载机。

* 加载器可以访问配置。

* 插件可以给加载器更多的功能。

* Loaders can emit additional arbitrary files. // 加载器能够发出更多的任意文件。

* [[更多... | loaders]]


If you are interested in some loader examples head of to the [[list of loaders]].
如果你对加载器的例子比较感兴趣，可以查看[[加载器列表 | list of loaders]]


# 解析加载器

Loaders are [[resolved similar to modules | resolving]]. A loader module is expected to export a function and to be written in node.js compatible JavaScript. In the common case you manage loaders with npm, but you can also have loaders as files in your app.
装载机是解决类似的模块。甲加载组件预计出口的函数和要写入的node.js兼容的JavaScript。在通常情况下，你管理装载机NPM，但你也可以有装载机在你的应用程序文件。

## 应用加载器

按照惯例，虽然不是必需的，装载机通常被命名为`XXX-loader`，其中 `XXX` 为上下文名称。例如，`json-loader`。

你可以参考加载器的完整的(实际)名称(如。`json-loader`), 或其缩写名称(如。`json`)。

加载器命名规则和优先搜索顺序是由 webpack 配置的 API 中 [`resolveLoader.moduleTemplates`](http://webpack.github.io/docs/configuration.html#resolveloader-moduletemplates) 定义的。

Loader name conventions may be useful, especially when referencing them within `require()` statements; see usage below.
引用时，他们中的装载机命名约定可能是有用的，特别是需要（）语句; 请参阅下面的使用。
加载程序名称约定可能有用，尤其是当引用它们内 'require () 语句;请参阅以下用法。

## 安装加载器

如果加载器在npm中可用，你可以通过下面的方式安装加载器：

``` sh
$ npm install xxx-loader --save
```

或者

``` sh
$ npm install xxx-loader --save-dev
```

# 用法

在你的app中有多种使用加载器的方法：

* 直接通过 `require` 声明
* 通过配置文件
* 通过CLI配置

## loaders in `require`

> **注意：** 尽量避免这么使用，如果可能的话，如果你打算你的脚本与环境无关（node.js 和 browser）。使用 *配置文件*来约定所要指定的加载器（见下节）


It's possible to specify the loaders in the `require` statement (or `define`, `require.ensure`, etc.). Just separate loaders from resource with `!`. Each part is resolved relative to the current directory.
用 `require` 语句来指定加载器是很有可能的（或者 `define`, `require.ensure`, 等等）。
通过 `!` 把加载器和资源分开。
每个部件是相对于当前目录的

这是可能的，以指定在所述装载机要求语句（或限定，require.ensure 等）。只是单独的装载机从资源使用！。每个部分被解析相对于当前目录。

``` javascript
require("./loader!./dir/file.txt");
// => uses the file "loader.js" in the current directory to transform
//    "file.txt" in the folder "dir".

require("jade!./template.jade");
// => uses the "jade-loader" (that is installed from npm to "node_modules")
//    to transform the file "template.jade"

require("!style!css!less!bootstrap/less/bootstrap.less");
// => the file "bootstrap.less" in the folder "less" in the "bootstrap"
//    module (that is installed from github to "node_modules") is
//    transformed by the "less-loader". The result is transformed by the
//    "css-loader" and then by the "style-loader".
```


## [[Configuration]] 构造

You can bind loaders to a RegExp via configuration:
您可以绑定装载机通过配置一个正则表达式：

``` javascript
{
	module: {
		loaders: [
			{ test: /\.jade$/, loader: "jade" },
			// => "jade" loader is used for ".jade" files

			{ test: /\.css$/, loader: "style!css" },
			// => "style" and "css" loader is used for ".css" files
			// Alternative syntax:
			{ test: /\.css$/, loaders: ["style", "css"] },
		]
	}
}
```

## [[CLI]] 

You can bind loaders to an extension via CLI:
您可以绑定装载机通过CLI扩展：

``` sh
$ webpack --module-bind jade --module-bind 'css=style!css'
```

This uses the loader "jade" for ".jade" files and the loaders "style" and "css" for ".css" files.
它使用装载机“玉”为“.jade”文件和装载机“风格”和“CSS”为“的.css”的文件。

## Query parameters
查询参数

Loader can be passed query parameters via a query string (just like in the web). The query string is appended to the loader with `?`. i.e. `url-loader?mimetype=image/png`.
Loader可以传递通过查询字符串查询参数（就像在网页）。查询字符串被附加到与加载程序？。即URL装载机？MIMETYPE =图像/ PNG。

Note: The format of the query string is up to the loader. See format in the loader documentation. Most loaders accept parameters in the normal query format (`?key=value&key2=value2`) and as JSON object (`?{"key":"value","key2":"value2"}`).
注意：在查询字符串的格式是高达装载机。见格式加载程序文档。大多数装载机接受正常的查询格式参数（键=值键2 =值？并作为JSON对象）（{“ 关键”：“值”，“KEY2”：“值2”}？）。

### in `require`
在要求

``` javascript
require("url-loader?mimetype=image/png!./file.png");
```

### Configuration
构造

``` javascript
{ test: /\.png$/, loader: "url-loader?mimetype=image/png" }
```

or

``` javascript
{
	test: /\.png$/,
	loader: "url-loader",
	query: { mimetype: "image/png" }
}
```


### CLI

``` sh
webpack --module-bind "png=url-loader?mimetype=image/png"
```