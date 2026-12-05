# 1. 概述

TypeScript 是一种由微软开发的自由和开源的编程语言，它是 JavaScript 的一个超集，扩展了 JavaScript 的语法。

  
TypeScript（简称 TS）支持 ECMAScript（ES6） 标准。增强了静态类型检查、接口编程和面向对象特性。最终会被编译为浏览器可以执行的 JavaScript。TS设计目标是开发大型应用，它可以编译成纯 JavaScript，编译出来的 JavaScript 可以运行在任何浏览器上。

**TypeScript的优势：**

- 提前发现错误：在编译阶段就发现大部分潜在问题。
- 提升开发体验：智能补全、接口提示、跳转定义。
- 更适合大型应用开发：类型约束，代码可维护性提升。
- 兼容现有 JavaScript 项目。

**语法特性：**

- **静态类型检查**：TypeScript 在编译时就会检查代码的类型是否匹配，能够发现很多潜在的错误。即使是简单的错误（例如拼写错误或类型不一致），也可以在编写代码时被捕获到。
- **类型推断**：TypeScript 能够自动推断变量的类型。比如当你声明一个变量并赋值时，TypeScript 会根据赋值来推断这个变量的类型，不需要每次都显式声明类型。
- 枚举；Mixin
- 泛型编程
- 名字空间
- 元组
- Await
- **类 Classes和****模块 Modules支持**：TypeScript 支持面向对象编程中的类（class）概念，增加了构造函数、继承、访问控制修饰符（如 public、private、protected），并且支持 ES 模块化规范。

- **接口 Interfaces 和 类型定义**：TypeScript 提供了 interface 和 type 关键字，允许你定义复杂的数据结构。这对于项目中不同部分的代码协作和数据交互来说非常重要。

- 编译时类型检查 Compile time type checking 
- Arrow 函数 (类似 C# 的 Lambda 表达式)，lambda 函数的箭头语法
- 可选参数以及默认参数

**教程参考：**

[TypeScript: 学习 TypeScript 的起点](https://www.typescriptlang.org/zh/docs/) 

[TypeScript 教程 | 菜鸟教程](https://www.runoob.com/typescript/ts-tutorial.html)  

[TypeScript 入门教程 | 菜鸟教程](https://www.runoob.com/w3cnote/getting-started-with-typescript.html)

**JavaScript 与 TypeScript 的区别：**

TypeScript 是 JavaScript 的超集，扩展了 JavaScript 的语法，因此现有的 JavaScript 代码可与 TypeScript 一起工作无需任何修改，TypeScript 通过类型注解提供编译时的静态类型检查。TypeScript 可处理已有的 JavaScript 代码，并只对其中的 TypeScript 代码进行编译。
![](../assets/TypeScript-20261126-1.png)![](../assets/TypeScript-20261126-2.png)

# 2. TS安装及开发环境

## 2.1 安装及编译过程

1）先安装到Node，NPM。具体可参考《[Ubuntu平台下安装Node相关环境](wiz://open_document?guid=ee178efb-9954-450c-8f2a-483d9052afa7&kbguid=&private_kbguid=db342a46-d090-11e0-85fb-00237def97cc)》。

2）**安装 TypeScript**：

npm install -g typescript

3）安装完成后就可以使用 **TypeScript 编译器**，名称叫 **tsc**，可将编译结果生成 js 文件。通过tsc查看版本：

tsc -v

要编译 TypeScript 文件，可使用如下命令：

tsc filename.ts

一旦编译成功，就会在相同目录下生成一个同名 js 文件，可以通过命令参数来修改默认的输出名称。

使用 .ts 作为 TypeScript 代码文件的扩展名。

**4）helloworld测试**

新建 app.ts 文件：

var message = "Hello World";

console.log(message);

编译为 js，并执行：

# 生成 app.js

tsc app.ts

# 执行

node hello.js

**5）配置 tsconfig.json**  

tsc --init

配置说明：
```BASH
{
  "target": "es6",          // 编译成的 JavaScript 版本，es5，es6，es2016，es2017 等
  "module": "commonjs",     // 使用的模块系统
  "strict": true,           // 开启所有严格模式
  "outDir": "./dist",       // 输出目录
  "rootDir": "./src",       // 源码目录
  "esModuleInterop": true,  // 兼容 CommonJS 和 ES Module
  "skipLibCheck": true,     // Skip type checking all .d.ts files.      
  "forceConsistentCasingInFileNames": true    // Ensure that casing is correct in imports.
}
```

![](../assets/TypeScript-20261126-3.png)


TypeScript 转换为 JavaScript 过程如下图：
![](../assets/TypeScript-20261126-4.png)


**6）安装 ts-node**

默认需要先编译为js，然后运行，可以使用 **ts-node** 直接运行：

# 安装

npm install -g ts-node

# 检查版本

ts-node -v

# 运行

ts-node app.ts

# 如果是本地安装，请使用 npx ts-node app.ts 运行

**7）某个项目中安装**
前面介绍都是 -g 安装，如果要在 某个项目中使用 TypeScript（本地安装），请在项目文件夹运行：
```BASH
npm init -y
npm install --save-dev typescript
```
然后，创建 tsconfig.json：
```BASH
npx tsc --init
# Created a new tsconfig.json with:
# TS 
#   target: es2016
#   module: commonjs
#   strict: true
#   esModuleInterop: true
#   skipLibCheck: true
#   forceConsistentCasingInFileNames: true
# You can learn more at https://aka.ms/tsconfig
```
  

## 2.2 在VSCode中配置开发环境

使用 VSCode可以很方便的进行编辑和编译 ts，主要在终端中运行。

![](../assets/TypeScript-20261126-5.png)

检查 tsconfig.json 文件是否有效：

# 在终端中运行

tsc --showConfig

如果 tsc --showConfig 没有输出，说明 tsconfig.json 可能不存在或格式错误，需要在 VS Code 终端运行：

npx tsc --init

**让 VSCode自动识别 TS**

1）打开 VS Code 设置（Ctrl / Cmd + Shift + P），输入：
```BASH
TypeScript: Select TypeScript Version
# 可以看到输出为当前VSCode使用的安装 tsc 的版本
```
2）如果 VS Code 无法识别 .ts 语法 或 报错：
选择 "Use workspace version"，让 VS Code 使用安装的 TypeScript 版本。

# 3. 语法

## 3.1 基础语法

TS程序由以下几个部分组成：

- 模块
- 函数
- 变量
- 语句和表达式
- 注释

可以同时编译多个 ts 文件：

tsc file1.ts file2.ts file3.ts

tsc 常用编译参数如下：

|序号|编译参数说明|
|---|---|
|1.|**--help**<br><br>显示帮助信息|
|2.|**--module**<br><br>载入扩展模块|
|3.|**--target**<br><br>设置 ECMA 版本|
|4.|**--declaration**<br><br>**额外生成一个 .d.ts 扩展名的文件**。<br><br>tsc ts-hw.ts --declaration<br><br>以上命令会生成 ts-hw.d.ts、ts-hw.js 两个文件。|
|5.|**--removeComments**<br><br>删除文件的注释|
|6.|**--out**<br><br>编译多个文件并合并到一个输出的文件|
|7.|**--sourcemap**<br><br>生成一个 sourcemap (.map) 文件。<br><br>sourcemap 是一个存储源代码与编译代码对应位置映射的信息文件。|
|8.|**--module noImplicitAny**<br><br>在表达式和声明上有隐含的 any 类型时报错|
|9.|**--watch**<br><br>在监视模式下运行编译器。会监视输出文件，在它们改变时重新编译。|

**TS保留的关键字**：

|关键字|说明|
|---|---|
|`abstract`|用于定义抽象类或抽象方法。|
|`any`|表示任意类型，禁用类型检查。|
|`as`|类型断言，用于将某种类型转换为另一种类型。|
|`await`|用于异步函数中，暂停代码执行直到 Promise 解决。|
|`boolean`|表示布尔类型。|
|`break`|退出循环或 switch 语句。|
|`case`|用于 switch 语句中的分支。|
|`catch`|用于捕获异常。|
|`class`|用于定义类。|
|`const`|定义常量变量。|
|`continue`|跳过当前循环，继续下一次循环。|
|`debugger`|启动调试器，暂停代码执行。|
|`declare`|声明一个变量或模块，通常用于类型声明文件。|
|`default`|定义 switch 语句的默认分支。|
|`delete`|删除对象的属性或数组的元素。|
|`do`|用于 `do...while` 循环。|
|`else`|定义条件语句中的 else 部分。|
|`enum`|定义枚举类型。|
|`export`|用于从模块中导出变量、函数或类。|
|`extends`|用于类的继承，表示类继承其他类。|
|`false`|布尔值 `false`。|
|`finally`|定义 `try...catch` 语句中的最终执行代码块。|
|`for`|用于 `for` 循环。|
|`from`|用于模块导入语句，指定模块的来源。|
|`function`|定义函数。|
|`get`|用于对象的 getter 方法。|
|`if`|用于条件判断。|
|`implements`|用于类实现接口。|
|`import`|用于从模块中导入内容。|
|`in`|用于检查对象中是否包含指定的属性，或用于 `for...in` 循环。|
|`infer`|用于条件类型中推断类型。|
|`instanceof`|检查对象是否是指定类的实例。|
|`interface`|用于定义接口。|
|`let`|定义块级作用域的变量。|
|`module`|定义模块（在较早的 TypeScript 版本中使用）。|
|`namespace`|定义命名空间（在较早的 TypeScript 版本中使用）。|
|`new`|创建类的实例。|
|`null`|表示空值。|
|`number`|表示数字类型。|
|`object`|表示非原始类型。|
|`of`|用于 `for...of` 循环。|
|`package`|用于模块系统，标识包。|
|`private`|用于类成员的访问修饰符，表示私有。|
|`protected`|用于类成员的访问修饰符，表示受保护的。|
|`public`|用于类成员的访问修饰符，表示公共的。|
|`readonly`|表示只读属性。|
|`require`|用于导入 CommonJS 模块。|
|`return`|退出函数并可返回值。|
|`set`|用于对象的 setter 方法。|
|`string`|表示字符串类型。|
|`super`|用于调用父类的方法或构造函数。|
|`switch`|用于 switch 语句。|
|`symbol`|表示符号类型。|
|`this`|引用当前类或对象的实例。|
|`throw`|抛出异常。|
|`try`|用于异常处理语句 `try...catch`。|
|`true`|布尔值 `true`。|
|`type`|用于定义类型别名。|
|`typeof`|获取变量或表达式的类型。|
|`undefined`|表示未定义的值。|
|`unique`|用于 `symbol` 类型的唯一标识符。|
|`var`|用于声明变量（已不推荐使用）。|
|`void`|表示没有返回值的类型。|
|`while`|用于 `while` 循环。|
|`with`|用于创建一个作用域，在该作用域内可以省略对象的引用（不推荐使用）。|
|`yield`|用于生成器函数中，暂停和恢复生成器的执行。|

**空白和换行**

TypeScript 会忽略程序中出现的空格、制表符和换行符。空格、制表符通常用来缩进代码，使代码易于阅读和理解。

**TypeScript 区分大小写**  

TypeScript 区分大写和小写字符。

**分号是可选的**  

每行指令都是一段语句，你可以使用分号或不使用， 分号在 TypeScript 中是可选的，建议使用。
```BASH
# 以下代码都是合法的：
console.log("Runoob")
console.log("Google");

# 如果语句写在同一行则一定需要使用分号来分隔，否则会报错，如：
console.log("Runoob");console.log("Google");
```


**TypeScript 注释**
编译器会忽略注释。TypeScript 支持两种类型的注释：

- 单行注释 ( // ) − 在 // 后面的文字都是注释内容。
- 多行注释 (/* \*/) − 这种注释可以跨越多行。

**TypeScript 与面向对象**

面向对象是一种对现实世界理解和抽象的方法。TypeScript 是一种面向对象的编程语言。
```BASH
class Person {
    name: string;
    age: number;

    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }

    greet(): void {
        console.log(`Hello, my name is ${this.name} and I am ${this.age} years old.`);
    }
}

const alice = new Person('Alice', 30);
alice.greet();
```

编译后生成的 JavaScript 代码如下：
```BASH
var Person = /** @class */ (function () {
    function Person(name, age) {
        this.name = name;
        this.age = age;
    }
    Person.prototype.greet = function () {
        console.log("Hello, my name is ".concat(this.name, " and I am ").concat(this.age, " years old."));
    };
    return Person;
}());
var alice = new Person('Alice', 30);
alice.greet();
```



## 3.2 特性

  

  

  

  

  

## 3.3 基本结构

  

  

  

  

  

  

# 4. 高级特性

  

  

  

  

  

  

# 5. 工程应用

  

  

  

  

  

# 6. 常见错误

  

  

  

# 9. 参考

  

  

[TypeScript 入门到进阶全讲解（超全版）_typescript教程-CSDN博客](https://blog.csdn.net/idree/article/details/147563077) 

  

[关于es5，es6，es2016，es2017的常用方法_es6 es2016-CSDN博客](https://blog.csdn.net/m0_59962790/article/details/130450566)

  

  

[https://www.typescriptlang.org/zh/](https://www.typescriptlang.org/zh/)

  

[https://www.typescriptlang.org/zh/docs/handbook/typescript-in-5-minutes.html](https://www.typescriptlang.org/zh/docs/handbook/typescript-in-5-minutes.html)

  

[https://www.runoob.com/typescript/ts-tutorial.html](https://www.runoob.com/typescript/ts-tutorial.html)

  

  

在TSX文件中，HTML代码块的注释问题：

在jsx或者tsx文件中，注释html部分代码，使用jsx注释语法，而不是js注释语法：{/*   */}

  

  

js、jsx、tsx：

[https://blog.csdn.net/qq_34645412/article/details/144580786](https://blog.csdn.net/qq_34645412/article/details/144580786)


---
