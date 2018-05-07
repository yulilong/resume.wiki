[TOC]



## 1. webpack介绍

本质上，*webpack* 是一个现代 JavaScript 应用程序的*静态模块打包器(module bundler)*。当 webpack 处理应用程序时，它会递归地构建一个*依赖关系图(dependency graph)*，其中包含应用程序需要的每个模块，然后将所有这些模块打包成一个或多个 *bundle*。

从webpack V4.0.0开始，可以不用引入一个配置文件，而webpack还是高度可配置的。

webpack的四个核心概念：

| 概念          | 作用                                                         |
| ------------- | ------------------------------------------------------------ |
| 入口(entry)   | 指示 webpack 应该使用哪个模块，来作为构建其内部*依赖图*的开始 |
| 输出(output)  | 告诉 webpack 在哪里输出它所创建的 *bundles*，以及如何命名这些文件 |
| loader        | 让 webpack 能够去处理那些非 JavaScript 文件（webpack 自身只理解 JavaScript） |
| 插件(plugins) | 执行范围更广的任务。插件的范围包括，从打包优化和压缩，一直到重新定义环境中的变量 |

一个简单的示例： 把编写的的代码转化为浏览器可以理解JS代码

```javascript
// src/index.js
import bar from './bar';
bar();

// src/bar.js
export default function bar() {
  //
}

// webpack.config.js 通过这个配置文件，执行后，可以生成浏览器理解的JS代码
const path = require('path');
module.exports = {
  entry: './src/index.js',
  output: {
      path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js'
  }
};
// page.html
<body>
    <script src="dist/bundle.js"></script>
</body>
```


## 2. entry(入口)、output(出口)

### 2.1 单个入口、出口写法

- 单个入口写法

  用法：`entry: string|Array<string>`

- 单个出口写法

  配置 `output` 属性的最低要求是，将它的值设置为一个对象，包括以下两点：

  1. `filename`: 用于输出的文件名
  2. `path`: 目标输出路径，绝对路径，也可以使用`path`模块来生成绝对路径

```javascript
const path = require('path');
const config = {
    // 入口
    entry: './path/to/my/entry/file.js',
    // 出口
    output: { filename: 'bundle.js',
       // path: '/home/proj/public/assets'
       path.join(__dirname,'../dist/')
    }
};
module.exports = config;
```



### 2.1 多个入口、出口写法

- 多个入口写法

  多个入口使用对象语法，用法：`entry: {[entryChunkName: string]: string|Array<string>}`

- 多个出口写法

  如果配置了多个入口，则应该使用[占位符(substitutions)](https://doc.webpack-china.org/configuration/output#output-filename)来确保每个文件具有唯一的名称。

```javascript
{
  entry: {
    app: './src/app.js',
    search: './src/search.js',
    pageOne: './src/pageOne/index.js',
    pageTwo: './src/pageTwo/index.js',
  },
  output: {
    filename: '[name].js',
    path: __dirname + '/dist' // __dirname 获取当前路径的绝对路径
  }
}
```





该写loader了： https://doc.webpack-china.org/concepts/loaders/

## webpack 中引入jQuery插件

1. 在项目中添加jQuery依赖：`npm install jquery --save-dev`

2. 在webpack配置文件的插件中添加如下代码：

   ```
   plugins: [
           new webpack.ProvidePlugin({ 
               $:"jquery", 
               jQuery:"jquery", 
               "window.jQuery":"jquery" 
           })
       ]
   ```

3. 直接在JS代码中使用：`var $ct = $(".img-ct");`

参考链接： https://yq.aliyun.com/ziliao/138017





## 参考资料

[webpack官网](https://webpack.js.org/)

[webpack中文官网](https://doc.webpack-china.org/)

[webpack概念](https://doc.webpack-china.org/concepts/)