[TOC]

## 1. 什么是this

使用this会返回一个对象。也就是说：this就是属性或方法当前所在的对象。

由于对象的属性可以赋值(复制一份)给另一个对象,所以属性所在的当前对象是可变，即this的指向是可变的：

```javascript
var A = {
  name: 'jack',
  say: function() {console.log('hello ' + this.name)}
};
var B = {name: 'aimi'}
B.t = A.say;
B.t()	// "hello aimi"
```

A.say属性赋值给B.t,所以this.name就指向B.name,类似于下面：

```javascript
var f = function() {console.log('hello ' + this.name)}
var B = {name: 'aimi'}
B.t = f;
B.t()
```

只要函数被赋给另一个变量，`this`的指向就会变:

```javascript
var A = {
  name: 'jack',
  say: function() {console.log('hello ' + this.name)}
};
var name = 'huawei'
var tmp = A.say;
tmp()
```

在JavaScript语言中，一切皆对象，运行环境也是对象，所以函数都是在某个对象之中运行，this就是函数运行时所在的对象(环境)。

## 2. 不同环境下this的指向

### 2.1 全局环境：this指向顶层对象window

### 2.2 构造函数：this指向实例对象

### 2.3 对象的方法中(a.b.c()):this指向a.b

如果对象的方法里面包含this，那么this指向的就是方法运行时所在的对象。该方法赋值(复制)给另一个对象，就会改变this的指向。

```javascript
var obj ={
  foo: function () { console.log(this); }
};
// obj.foo方法执行时，它内部的this指向obj。
obj.foo() // obj
```

但，下面这几种用法都会改变this的指向：

```javascript
// 情况一
(obj.foo = obj.foo)() // window
// 情况二
(false || obj.foo)() // window
// 情况三
(1, obj.foo)() // window
```

`obj.foo`就是一个值，这个值真正调用的时候，运行环境已经不是`obj`了，而是全局环境，所以this不在指向`obj`。

可以这样理解，`obj`和`obj.foo`储存在两个内存地址，称为地址一和地址二。`obj.foo()`这样调用时，是从地址一调用地址二，因此地址二的运行环境是地址一，`this`指向`obj`。但是，上面三种情况，都是直接取出地址二进行调用，这样的话，运行环境就是全局环境，因此`this`指向全局环境。上面三种情况等同于下面的代码。

```javascript
// 情况一
(obj.foo = function () {
  console.log(this);
})()
// 等同于
(function () {
  console.log(this);
})()

// 情况二
(false || function () {
  console.log(this);
})()

// 情况三
(1, function () {
  console.log(this);
})()
```



## 3. 使用this注意点

### 3.1 避免多层this

由于`this`的指向是不确定的，所以切勿在函数中包含多层的`this`。

```javascript
var o = {
  f1: function () {
    console.log(this);
    var f2 = function () { console.log(this); }();
  }
}
o.f1()
// Object
// Window
// 上面代码包含两层this，结果运行后，第一层指向对象o，第二层指向全局对象，因为实际执行的是下面的代码。
var temp = function () {
  console.log(this);
};
var o = {
  f1: function () { console.log(this); var f2 = temp(); }
}

// 解决方法是在第二层改用一个指向外层this的变量。
var o = {
  f1: function() {
    console.log(this); var that = this;
    var f2 = function() { console.log(that); }();
  }
}
```

JavaScript 提供了严格模式，也可以硬性避免这种问题。严格模式下，如果函数内部的`this`指向顶层对象，就会报错。

### 3.2 避免数组处理方法中的this

数组的`map`和`foreach`方法，允许提供一个函数作为参数。这个函数内部不应该使用`this`。

```javascript
var o = {
  v: 'hello', p: [ 'a1', 'a2' ],
  f: function f() {
    this.p.forEach(function (item) { console.log(this.v + ' ' + item); });
  }
}
o.f()
// undefined a1
// undefined a2
```

上面代码中，`foreach`方法的回调函数中的`this`，其实是指向`window`对象，因此取不到`o.v`的值。原因跟上一段的多层`this`是一样的，就是内层的`this`不指向外部，而指向顶层对象。

解决这个问题的一种方法，就是前面提到的，使用中间变量固定`this`。

```javascript
var o = {
  v: 'hello', p: [ 'a1', 'a2' ],
  f: function f() {
    var that = this;
    this.p.forEach(function (item) { console.log(that.v+' '+item); });
  }
}
o.f()
// hello a1
// hello a2

// 另一种方法是将this当作foreach方法的第二个参数，固定它的运行环境。
var o = {
  v: 'hello', p: [ 'a1', 'a2' ],
  f: function f() {
    this.p.forEach(function (item) { console.log(this.v + ' ' + item); }, this);
  }
}
o.f()
// hello a1
// hello a2
```

### 3.3 避免回调函数中的this

回调函数中的`this`往往会改变指向，最好避免使用。

```javascript
var o = new Object();
o.f = function () { console.log(this === o); }
// jQuery 的写法
$('#button').on('click', o.f);
```

上面代码中，点击按钮以后，控制台会显示`false`。原因是此时`this`不再指向`o`对象，而是指向按钮的 DOM 对象，因为`f`方法是在按钮对象的环境中被调用的。这种细微的差别，很容易在编程中忽视，导致难以察觉的错误。

为了解决this不定问题，可以使用一些方法对this进行绑定，也就是固定this指向，减少不确定性。





## 参考资料



[this关键字 阮一峰](http://javascript.ruanyifeng.com/oop/this.html)