## 使用webpack的目的



1. 把编写的的代码转化为浏览器可以理解JS代码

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