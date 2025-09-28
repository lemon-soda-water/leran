# Node



### 简介

###### 1. 什么是node

  node.js是一个基于`Chrome V8`引擎的JavaScript运行环境。

###### 2. node的优势

* Nodejs语法完全是js语法，只要你懂js基础就可以学会Nodejs后端开发
* 通过非阻塞I/O、事件驱动机制可以实现超强的高并发能力
* 优秀的生态，拥有大量的库

###### 3. node能做什么

* web服务器
* 爬虫
* 前端构建工具
* 命令行工具
* 微服务
* 桌面应用和app

###### 4. 下载和安装

  node.js的中文官网

> https://nodejs.org/zh-cn/

  node.js有两个版本，稳定版和抢先版。

  稳定版是可以在项目中安全使用的版本，对于抢先版更加的稳定。

  抢先版本具有更新的语法和Api，但还都是试验版本，不稳定，不建议在项目中使用。

  点击下载稳定版本，点击安装，一直选择默认选项即可。

###### 5. 配置node环境

记住node的安装位置，如：`D:/node/node.exe`

* windows 下找到系统环境环境变量，然后在 path 中添加 node 的安装位置

###### 6. 使用node

  下载安装完node后，默认会下载`npm`包管理工具，配置完node环境后，使用

> npm -v 

  查看当前`npm`版本。

  使用

> node -v

  查看当前node版本

  编写js文件之后，使用`node`命令运行node文件， 如

> node index.js

  index为文件名



### node入门知识点

##### 1. 如何运行node.js脚本

  如果你的文件是`index.js`，使用下面的命令。

> node index.js

  当然，你也可以在文件前面加上路径

> node ../../user/index.js

##### 2. 如何退出node.js脚本

  默认情况下，执行完一个文件，如果没有后续的操作，那么node会自动停止。

  在命令行中，我们可以使用`ctrl C`停止node.js脚本。

  在node内置的`process`模块中，可以使用`process.exit()`退出node应用，当node.js执行到`process.exit()`时，node进程立即被强制终止。

> process.exit()

  你也可以设置退出码，默认的退出码为 `0`，表示成功。 不同的退出代码有不同的含义，您可能希望在自己的系统中使用它来让程序与其他程序通信。

> process.exit(1)

  我们也可以设置`process.exitCode`属性

> process.exitCode = 1

##### 3. 如何读取环境变量

  Node.js 的 `process` 核心模块提供了 `env` 属性，该属性承载了在启动进程时设置的所有环境变量。

  如何设置环境变量？

* 创建`.env`文件

* 写入内容

  ```js
  POST = http://localhost:8080.com
  ```

  使用 fs 模块读取内容
  
  ```js
  const fs = require('fs/promises')
  
  fs.readFile('./.env').then(res => console.log(res.toString()))
  ```
  
  读取的内容是字符串，如果是 Linux 平台使用 `\n`进行分割，windows使用 `\r\n`进行分割。
  
* 一般项目使用 `dotenv` 这个库

  ```bash
  pnpm add dotenv -s
  ```

  使用

  ```js
  // 引入 dotenv 模块
  require('dotenv').config();
  
  // 现在你可以使用 process.env 访问 .env 文件中定义的变量
  console.log(`数据库连接字符串: ${process.env.DATABASE_URL}`);
  console.log(`API 密钥: ${process.env.API_KEY}`);
  ```

  

##### 4. 如何使用node REPL

  一般来说，使用`node 文件名`会执行该文件程序，但是直接使用`node`命令，则直接运行node的REPL环境。

  REPL运行环境是一个交互式的环境，你可以执行JavaScript代码。在编写代码时，如果按下 `tab` 键，则 REPL 会尝试自动补全所写的内容，以匹配已定义或预定义的变量。

  如：使用`node`命令进入REPL运行环境

> node

  使用`Number`或`global`，按下`Tab`键可以打印`Number`或`global`身上的属性和方法。

  在终端命令行中，在某些代码之后输入 `_`，则会打印最后一次操作的结果。

##### 5. node命令行接收参数

  当使用下面node命令执行文件时可以传递参数（index为文件名）。

> node index.js

  参数可以是独立的，也可以具有键和值。

> node app.js Tom

  具有键和值

> node app.js name=Tom

  在文件中，通过node的`process`属性上的`argv`属性可以获取到，该属性是一个包含所有命令行调用参数的数组。

  这个数组的第一个值是 `node` 命令的完整路径（也就安装node的路径）。

  第二个值是node运行这个文件，这个文件所处的文件路径。

  从第三个开始，才是我们传入的参数。

```javascript
process.argv.forEach((val, index) => {
  console.log(`${index}: ${val}`)
})
```

  上面代码中，`val`的值是一个字符串。所以传递的参数时，带`key`和不带`key`的参数没有数据类型上的区别，都是字符串，只是一个是`name=Tom`，另一个是`Tom`。

当传递`key=value`的参数，等号中间不能有空格，不然node会当做你传递了三个参数，`key`、`=`和`value`。

  当然我们也可以先处理参数数组，将第一个参数和第二个参数先去除。

```javascript
const args = process.argv.slice(2)
```

##### 6. 使用node输出到命令行

  Node.js 提供了 [`console` 模块](http://nodejs.cn/api/console.html)，该模块提供了大量非常有用的与命令行交互的方法。它基本上与浏览器的`console`一致，最基础、最常用的方法是 `console.log()`，该方法会打印传入到控制台的字符串。

  当然还有一些`console.count()`、`console.clear`等一系列方法。

##### 7. 从命令行接收输入

  从node7.0版本开始，node提供[`readline` 模块](http://nodejs.cn/api/readline.html)每次一行地从可读流（例如 `process.stdin` 流，在 Node.js 程序执行期间该流就是终端输入）获取输入。

```javascript
const readline = require('readline').createInterface({
  input: process.stdin,
  output: process.stdout
})

readline.question(`你叫什么名字?`, name => {
  console.log(`你好 ${name}!`)
  readline.close()
})
```

##### 8. 使用 exports 从 Node.js 文件中公开功能

  在node中，一个js文件就是一个模块，每个模块之间互不影响。使用node内置的模块，Node.js 文件可以导入其他 Node.js 文件公开的功能。

  与JavaScript的ES6不同，node的模块导入遵循`commonJS`的规则。导入使用的是`requrie`，导出使用的是`module.exports`。

```javascript
// A.js
const person = {
  name: 'Tom',
  age: 18
}

module.exports = person
```

```javascript
// B.js
const person = require('./A.js');
```

  当然你也可以直接使用`exports`导出。

```javascript
exports.car = {
  brand: 'Ford',
  model: 'Fiesta'
}
```

  `module.exports`与`exports`之间有什么区别？

  前者公开了它指向的对象。 后者公开了它指向的对象的属性。如果`module.exports`与`exports`之间都有导出，那么一切以`module.exports`为准。

```javascript
// A.js
const person = {
  name: 'Tom',
  age: 18
}

exports.person = {
  name: 'Jerry',
  id: 1
}

exports.car = 'car'

module.exports = person
```

```javascript
// B.js
const person = require('./A.js');

console.log(person); 

/*
{
  name: 'Tom',
  age: 18
}
*/
```

  如果想使用ES6的`export`和`import`语法，那么就得使用`package.json`文件中，对`type`进行配置。

##### 9. npm包管理工具

  在下载安装node时，会默认自动安装npm。`npm` 是 Node.js 标准的软件包管理器。它起初是作为下载和管理 Node.js 包依赖的方式，但其现在也已成为前端 JavaScript 中使用的工具。

  你也可以使用`yarn`代替它。

> npm i -g yarn

  **下载依赖**

  如果项目具有 `package.json` 文件，则通过运行：

> npm install

  它会在 `node_modules` 文件夹（如果尚不存在则会创建）中安装项目所需的所有东西。

   如果没有`package.json` 文件又或者是想下载单个包，那么可以运行下面的命令

> npm install <package-name>

  你可以使用`--save`和`--dev-save`后缀安装项目。

* `--save` 安装并添加条目到 `package.json` 文件的 dependencies。
* `--save-dev` 安装并添加条目到 `package.json` 文件的 devDependencies。

  区别主要是，`devDependencies` 通常是开发的工具（例如测试的库），我们通常所说的开发依赖，而 `dependencies` 则是与生产环境中的应用程序相关，生产依赖。

  **更新依赖**

  使用下面命令可以更新`npm`依赖。

> npm update

  `npm` 会检查所有软件包是否有满足版本限制的更新版本。

   你也可以单独指导某个包更新

> npm update <package-name>

  **版本控制**

  `npm`除了能直接下载包之外，还能下载特定版本的包。使用`@`可以控制版本号。

> npm install <package-name>@<version-number>

  **运行任务**

  package.json 文件支持一种用于指定命令行任务（可通过使用以下方式运行）的格式：

> npm run <task-name>

  例如一些前端的框架，自动生成`package.json`文件，在`package.json`文件中，我们可以看到`scripts`对象，在对象中就是`npm`脚本的运行方式。

```json
{
  "scripts": {
    "start-dev": "node lib/server-development",
    "start": "node lib/server-production"
  },
}
```

  使用此特性运行`webpack`很常见。

```json
{
  "scripts": {
    "watch": "webpack --watch --progress --colors --config webpack.conf.js",
    "dev": "webpack --progress --colors --config webpack.conf.js",
    "prod": "NODE_ENV=production webpack -p --config webpack.conf.js",
  },
}
```

##### 10. npm将包装到哪里了

  当使用 `npm` 安装软件包时，可以执行两种安装类型：

- 本地安装
- 全局安装

  默认情况下，当输入 `npm install` 命令时，例如：

> npm install lodash

  上面命令将`lodash`包安装到当前文件树中的 `node_modules` 子文件夹下。在这种情况下，`npm` 还会在当前文件夹中存在的 `package.json` 文件的 `dependencies` 属性中添加 `lodash` 。

  使用 `-g` 标志可以执行全局安装：

> npm install lodash -g

  在这种情况下，`npm` 不会将软件包安装到本地文件夹下，而是使用全局的位置。

  使用下面命令可以查看`npm`全局安装将包安装到那个位置。

> npm root -g

  但是，如果使用 `nvm` 管理 Node.js 版本，则该位置会有所不同。

  例如，使用 `nvm`，则软件包的位置可能与其他人不同。

##### 11. 如何使用或执行 npm 安装的软件包

  当使用 `npm` 将软件包安装到 `node_modules` 文件夹中或全局安装时，如何在 Node.js 代码中使用它？

  我们可以在项目中导入

> npm install lodash

```javascript
const _ = require('lodash')
```

  如果某些包是可以直接运行的包，那么可以使用路径的方式运行。

> npm ./node_modules/.bin/<package-name>

  但是最新版本的 npm（自 5.2 起）中包含的 npx 是更好的选择。 只需运行：

> npx <package-name>

##### 12. package.json指南

  如果你有使用过JavaScript的框架，比如说`Vue`、`React`、`angular`，当你使用这些框架创建项目时，一定会看到`package.json`文件。

  对于应用程序，`package.json` 文件中的内容没有固定的要求。 唯一的要求是必须遵守 JSON 格式，否则，尝试以编程的方式访问其属性的程序则无法读取它。

  `package.json`文件结构大概是下面这种结构。

```json
{
  "name": "test-project",
  "version": "1.0.0",
  "description": "A Vue.js project",
  "main": "src/main.js",
  "private": true,
  "scripts": {
    "dev": "webpack-dev-server --inline --progress --config build/webpack.dev.conf.js",
    "start": "npm run dev",
    "unit": "jest --config test/unit/jest.conf.js --coverage",
    "test": "npm run unit",
    "lint": "eslint --ext .js,.vue src test/unit",
    "build": "node build/build.js"
  },
  "dependencies": {
    "vue": "^2.5.2"
  },
  "devDependencies": {
    "autoprefixer": "^7.1.2",
    "babel-core": "^6.22.1",
    "babel-eslint": "^8.2.1",
    "babel-helper-vue-jsx-merge-props": "^2.0.3",
    "babel-jest": "^21.0.2",
    "babel-loader": "^7.1.1",
    "babel-plugin-dynamic-import-node": "^1.2.0",
    "babel-plugin-syntax-jsx": "^6.18.0",
    "babel-plugin-transform-es2015-modules-commonjs": "^6.26.0",
    "babel-plugin-transform-runtime": "^6.22.0",
    "babel-plugin-transform-vue-jsx": "^3.5.0",
    "babel-preset-env": "^1.3.2",
    "babel-preset-stage-2": "^6.22.0",
    "chalk": "^2.0.1",
    "copy-webpack-plugin": "^4.0.1",
    "css-loader": "^0.28.0",
    "eslint": "^4.15.0",
    "eslint-config-airbnb-base": "^11.3.0",
    "eslint-friendly-formatter": "^3.0.0",
    "eslint-import-resolver-webpack": "^0.8.3",
    "eslint-loader": "^1.7.1",
    "eslint-plugin-import": "^2.7.0",
    "eslint-plugin-vue": "^4.0.0",
    "extract-text-webpack-plugin": "^3.0.0",
    "file-loader": "^1.1.4",
    "friendly-errors-webpack-plugin": "^1.6.1",
    "html-webpack-plugin": "^2.30.1",
    "jest": "^22.0.4",
    "jest-serializer-vue": "^0.3.0",
    "node-notifier": "^5.1.2",
    "optimize-css-assets-webpack-plugin": "^3.2.0",
    "ora": "^1.2.0",
    "portfinder": "^1.0.13",
    "postcss-import": "^11.0.0",
    "postcss-loader": "^2.0.8",
    "postcss-url": "^7.2.1",
    "rimraf": "^2.6.0",
    "semver": "^5.3.0",
    "shelljs": "^0.7.6",
    "uglifyjs-webpack-plugin": "^1.1.1",
    "url-loader": "^0.5.8",
    "vue-jest": "^1.0.2",
    "vue-loader": "^13.3.0",
    "vue-style-loader": "^3.0.1",
    "vue-template-compiler": "^2.5.2",
    "webpack": "^3.6.0",
    "webpack-bundle-analyzer": "^2.9.0",
    "webpack-dev-server": "^2.9.1",
    "webpack-merge": "^4.1.0"
  },
  "engines": {
    "node": ">= 6.0.0",
    "npm": ">= 3.0.0"
  },
  "browserslist": ["> 1%", "last 2 versions", "not ie <= 8"]
}
```

  上面的文件结构的内容如下：

- `version` 表明了当前的版本。
- `name` 设置了应用程序/软件包的名称。
- `description` 是应用程序/软件包的简短描述。
- `main` 设置了应用程序的入口点。
- `private` 如果设置为 `true`，则可以防止应用程序/软件包被意外地发布到 `npm`。
- `scripts` 定义了一组可以运行的 node 脚本。
- `dependencies` 设置了作为开发依赖安装的 `npm` 软件包的列表。
- `devDependencies` 设置了作为开发依赖安装的 `npm` 软件包的列表。
- `engines` 设置了此软件包/应用程序在哪个版本的 Node.js 上运行。
- `browserslist` 用于告知要支持哪些浏览器（及其版本）。

**属性详细介绍**

**name**

  设置包的名称。

```json
"name": "nodejs_cn"
```

  名称必须少于 214 个字符，且不能包含空格，只能包含小写字母、连字符（`-`）或下划线（`_`）。

  这是因为当软件包在 `npm` 上发布时，它会基于此属性获得自己的 URL。



**author**

  列出软件包的作者名称。

```javascript
"author": "NodeJS中文网 <mail@nodejs.cn> (http://nodejs.cn)"
```

  也可以使用以下格式：

```json
"author": {
  "name": "NodeJS中文网",
  "email": "mail@nodejs.cn",
  "url": "http://nodejs.cn"
}
```



**contributors**

  除作者外，该项目可以有一个或多个贡献者。 此属性是列出他们的数组。

```json
"contributors": ["NodeJS中文网 <mail@nodejs.cn> (http://nodejs.cn))"]
```

  你也可以使用以下形式：

```json
"contributors": [
  {
    "name": "NodeJS中文网",
    "email": "mail@nodejs.cn",
    "url": "http://nodejs.cn"
  }
]
```



**bugs**

  包的`bug`收集或反馈的地址链接，最常用的是 GitHub 的 issues 页面。

```json
"bugs": "https://github.com/nodejscn/node-api-cn/issues"
```



**homepage**

  设置包的主页

```json
"homepage": "http://nodejs.cn"
```



**version**

  当前包的版本号

```json
"version": "1.0.0"
```

  此属性遵循版本的语义版本控制记法，这意味着版本始终以 3 个数字表示：`x.x.x`。

  第一个数字是主版本号，第二个数字是次版本号，第三个数字是补丁版本号。

  这些数字中的含义是：仅修复缺陷的版本是补丁版本，引入向后兼容的更改的版本是次版本，具有重大更改的是主版本。



**license**

  包的许可证

```json
"license": "MIT"
```

  常见的开源协议是 MIT 和 BSD。如果我们想了解更多适合我们项目的许可证的信息，那么 http://choosealicense.com 是一个不错的网站。



**keywords**

  此属性包含与软件包功能相关的关键字数组。

```json
"keywords": [
  "email",
  "machine learning",
  "ai"
]
```

  这可以帮助其他人在浏览 <https://www.npmjs.com/> 网站时，可以快速找到你的包。

  比如`vue-lazyload`包，它的`keywords`是

```json
"keywords": [
  "vue-lazyload",
  "vue",
  "lazyload",
  "vue-directive"
]
```



**description**

  此属性包含了对包的简短描述。

```json
"description": "NodeJS中文网入门教程"
```

  如果要将软件包发布到 `npm`，则这个属性特别有用，人们可以知道该软件包是干啥用的。



**repository**

  此属性指定了此包仓库所在的位置。

```json
"repository": "github:nodejscn/node-api-cn",
```

  不同的服务商有不同的前缀

```json
"repository": "gitlab:nodejscn/node-api-cn",
```

```json
"repository": "bitbucket:nodejscn/node-api-cn",
```

  可以显示的设置版本控制系统

```json
"repository": {
  "type": "git",
  "url": "https://github.com/nodejscn/node-api-cn.git"
}
```

  也可以使用其他版本控制系统

```json
"repository": {
  "type": "svn",
  "url": "https://github.com/nodejscn/node-api-cn.git"
}
```



**main**

  设置包的入口文件

  当在项目中导入此软件包时，项目会在该位置搜索模块的导出。

```json
"main": "src/index.js"
```



**private**

  如果设置为 `true`，则可以防止应用程序/软件包被意外发布到 `npm` 上。

```json
"private": true
```



**script**

  可以定义一组可以运行的 node 脚本。

```json
"scripts": {
  "dev": "webpack-dev-server --inline --progress --config build/webpack.dev.conf.js",
  "start": "npm run dev",
  "unit": "jest --config test/unit/jest.conf.js --coverage",
  "test": "npm run unit",
  "lint": "eslint --ext .js,.vue src test/unit",
  "build": "node build/build.js"
}
```

  使用这些脚本命令一般是`npm run tackName`。如：`npm run dev`、`npm run start`。



**dependencies**

  生产依赖所安装的包列表，当使用`npm`下载安装某个生产环境需要的库时，会将这个库放入`dependencies`中

```bash
npm install <package-name>
yarn add <package-name>
```

  如安装下载`Vue`：

```json
"dependencies": {
  "vue": "^2.5.2"
}
```



**devDependencies**

  开发依赖所安装的包列表，当使用`npm`下载安装某个开发环境需要的库时，会将这个库放入`devDependencies`中：

```bash
npm install --save-dev <PACKAGENAME>
yarn add --dev <PACKAGENAME>
```

  当我们下载一些编译插件时

```json
"devDependencies": {
  "autoprefixer": "^7.1.2",
  "babel-core": "^6.22.1"
}
```



**engines**

  设置此软件包/项目要运行的 Node.js 或其他命令的版本。

```json
"engines": {
  "node": ">= 6.0.0",
  "npm": ">= 3.0.0",
  "yarn": "^0.13.0"
}
```



**browserslist**

  告知要支持哪些浏览器（及其版本）。 Babel、Autoprefixer 和其他工具会用到它，以将所需的 polyfill 和 fallback 添加到目标浏览器。

```json
"browserslist": [
  "> 1%",
  "last 2 versions",
  "not ie <= 8"
]
```

  此配置意味着需要支持使用率超过 1％（来自 [CanIUse.com](https://caniuse.com/) 的统计信息）的所有浏览器的最新的 2 个主版本，但不含 IE8 及更低的版本。



**命令特有的属性**

  `package.json` 文件还可以承载命令特有的配置，例如 Babel、ESLint 等。每个都有特有的属性，例如 `eslintConfig`、`babel` 等。 它们是命令特有的，可以在相应的命令/项目文档中找到如何使用它们。



**版本控制**

  使用`package.json`文件可以控制开发依赖和生产依赖所需的库版本。

  鉴于使用了 semver（语义版本控制），所有的版本都有 3 个数字，第一个是主版本，第二个是次版本，第三个是补丁版本，详见[规则](http://nodejs.cn/learn/semantic-versioning-using-npm/)。

  还可以在范围内组合以上大部分内容，例如：`1.0.0 || >=1.1.0 <1.2.0`，即使用 1.0.0 或从 1.1.0 开始但低于 1.2.0 的版本。

##### 13. package-lock.json

  在版本5中，npm引入`package-lock.json` 文件。

  `package-lock.json` 文件主要是为了解决`package.json`出现的问题，还有就是踪被安装的每个软件包的确切版本，以便产品可以以相同的方式被 100％ 复制（即使软件包的维护者更新了软件包）。

  在 package.json 中，可以使用 semver 表示法设置要升级到的版本（补丁版本或次版本），例如：

- 如果写入的是 `〜0.13.0`，则只更新补丁版本：即 `0.13.1` 可以，但 `0.14.0` 不可以。
- 如果写入的是 `^0.13.0`，则要更新补丁版本和次版本：即 `0.13.1`、`0.14.0`、依此类推。
- 如果写入的是 `0.13.0`，则始终使用确切的版本。

  无需将 node_modules 文件夹（该文件夹通常很大）提交到 Git，当尝试使用 `npm install` 命令在另一台机器上复制项目时，如果指定了 `〜` 语法并且软件包发布了补丁版本，则该软件包会被安装。 `^` 和次版本也一样。

  `package-lock.json` 会固定当前安装的每个软件包的版本，当运行 `npm install`时，`npm` 会使用这些确切的版本。

  当运行 `npm update` 时，`package-lock.json` 文件中的依赖的版本会被更新。

##### 14. 查看npm安装包的版本

  若要查看所有已安装的 npm 软件包（包括它们的依赖包）的最新版本，则：

```bash
npm list
```

  该命令会找到你项目中所安装的依赖包和其依赖。不会找到全局安装的地方。

  使用下面命令可以找到全局安装的包列表

```bash
npm list -g
```

  若要仅获取顶层的软件包（基本上就是告诉 npm 要安装并在 `package.json` 中列出的软件包，也就是`dependencies`和`devDependencies`）。

```bash
npm list --depth=0
```

  也可以通过指定名称来获取特定软件包的版本

```bash
npm list typescript
```

  也可以查看包所需要的依赖的版本号

```bash
npm list <dependencies-name>
```

  如果要查看软件包在 npm 仓库上最新的可用版本，则运行 `npm view [package_name] version`，如查看`Vue`或`React`最新版本。

```bash
npm view vue version
npm view react version
```

##### 15. 安装旧版本的包

  可以使用 `@` 语法来安装 npm 软件包的旧版本：、

```bash
npm install <package>@<version>
```

  如果没有指定版本号，那么会安装最新版本的包，如

```bash
npm install react
```

  会在本地项目中安装`18.2.0`版本的`react`。

  但是我们可以使用`@`指定版本号

```bash
npm install react@17.0.0
```

  使用全局安装也可以这么做

```bash
npm install -g <package>@<version>
```

  如果想查看某个包所有的版本号，那么可以使用 `npm view <package> versions`：

```bash
npm view vue-lazyload versions
```

```bash
// vue-lazyload 所有的版本号
[
  '0.1.0',      '0.1.1',     '0.1.2',      '0.1.3',      '0.1.5',
  '0.1.6',      '0.1.7',     '0.1.8',      '0.1.9',      '0.2.9',
  '0.3.0',      '0.3.9',     '0.4.0',      '0.4.1',      '0.4.2',
  '0.4.3',      '0.4.5',     '0.4.6',      '0.4.7',      '0.5.0',
  '0.6.0',      '0.6.1',     '0.7.0',      '0.7.1',      '0.7.2',
  '0.7.3',      '0.7.4',     '0.7.5',      '0.8.0',      '0.8.1',
  '0.8.2',      '0.8.3',     '0.9.0',      '0.9.1',      '0.9.2',
  '0.9.3',      '0.9.4',     '0.9.5',      '1.0.0-rc1',  '1.0.0-rc10',
  '1.0.0-rc12', '1.0.0-rc2', '1.0.0-rc3',  '1.0.0-rc4',  '1.0.0-rc5',
  '1.0.0-rc6',  '1.0.0-rc7', '1.0.0-rc9',  '1.0.0',      '1.0.1',
  '1.0.2',      '1.0.3',     '1.0.4',      '1.0.5',      '1.0.6',
  '1.1.0',      '1.1.1',     '1.1.2',      '1.1.3',      '1.1.4',
  '1.2.0',      '1.2.1',     '1.2.2',      '1.2.3',      '1.2.4',
  '1.2.5',      '1.2.6',     '1.3.0',      '1.3.1',      '1.3.2',
  '1.3.3',      '1.3.4',     '3.0.0-rc.1', '3.0.0-rc.2'
]
```

##### 16. 将所有依赖包更新到最新版本

  当使用 `npm install <packagename>` 安装软件包时，该软件包最新的可用版本会被下载并放入 `node_modules` 文件夹中，并且还会将相应的条目添加到当前文件夹中存在的 `package.json` 和 `package-lock.json` 文件中。

  如果有新的次版本或补丁版本，并且输入了 `npm update`，则已安装的版本会被更新，并且 `package-lock.json` 文件会被新版本填充。

`package.json` 则保持不变。

  若要将所有软件包更新到新的主版本，则全局地安装 `npm-check-updates` 软件包：

```bash
npm install -g npm-check-updates
```

  然后运行：

```bash
ncu -u
```

  现在可以运行更新了：

```bash
npm update
```

  如果只是想下载项目还没安装的包，那么运行：

```bash
npm install
```

##### 17. npm语义版本控制

  语义版本控制的概念很简单：所有的版本都有 3 个数字：`x.y.z`。

- 第一个数字是主版本。
- 第二个数字是次版本。
- 第三个数字是补丁版本。

  当发布新的版本时，不仅仅是随心所欲地增加数字，还要遵循以下规则：

- 当进行不兼容的 API 更改时，则升级主版本。
- 当以向后兼容的方式添加功能时，则升级次版本。
- 当进行向后兼容的缺陷修复时，则升级补丁版本。

  该约定在所有编程语言中均被采用，每个 `npm` 软件包都必须遵守该约定，这一点非常重要，因为整个系统都依赖于此。

  规则使用了一些符号：

- `^`: 只会执行不更改最左边非零数字的更新。 如果写入的是 `^0.13.0`，则当运行 `npm update` 时，可以更新到 `0.13.1`、`0.13.2` 等，但不能更新到 `0.14.0` 或更高版本。 如果写入的是 `^1.13.0`，则当运行 `npm update` 时，可以更新到 `1.13.1`、`1.14.0` 等，但不能更新到 `2.0.0` 或更高版本。
- `~`: 如果写入的是 `〜0.13.0`，则当运行 `npm update` 时，会更新到补丁版本：即 `0.13.1` 可以，但 `0.14.0` 不可以。
- `>`: 接受高于指定版本的任何版本。
- `>=`: 接受等于或高于指定版本的任何版本。
- `<=`: 接受等于或低于指定版本的任何版本。
- `<`: 接受低于指定版本的任何版本。
- `=`: 接受确切的版本。
- `-`: 接受一定范围的版本。例如：`2.1.0 - 2.6.2`。
- `||`: 组合集合。例如 `< 2.1 || > 2.6`。

  可以合并其中的一些符号，例如 `1.0.0 || >=1.1.0 <1.2.0`，即使用 1.0.0 或从 1.1.0 开始但低于 1.2.0 的版本。

还有其他的规则：

- 无符号: 仅接受指定的特定版本（例如 `1.2.1`）。
- `latest`: 使用可用的最新版本。

##### 18. 卸载npm包

  若要卸载之前在本地安装（在 `node_modules` 文件夹使用 `npm install <package-name>`）的软件包，则从项目的根文件夹（包含 `node_modules` 文件夹的文件夹）中运行：

```bash
npm uninstall <package-name>
```

  如果使用 `-S` 或 `--save` 标志，则此操作还会移除 `package.json` 文件中`dependencies`的引用。

```bash
npm uninstall -S <package-name>
```

  如果程序包是开发依赖项（列出在 `package.json` 文件的 `devDependencies` 中），则必须使用 `-D` 或 `--save-dev` 标志从文件中移除：

```bash
npm uninstall -D <package-name>
```

  如果该软件包是全局安装的，则需要添加 `-g` 或 `--global` 标志：

```bash
npm uninstall -g <package-name>
```

##### 19. npm开发依赖和生产依赖

  当使用 `npm install <package-name>` 安装 npm 软件包时，是将其安装为生产依赖项。

  该软件包会被自动地列出在 package.json 文件中的 `dependencies` 列表下（在 npm 5 之前：必须手动指定 `--save`）。

  当添加了 `-D` 或 `--save-dev` 标志时，则会将其安装为开发依赖项（会被添加到 `devDependencies` 列表）。

  开发依赖是仅用于开发的程序包，在生产环境中并不需要。 例如测试的软件包、webpack 或 Babel。

  当投入生产环境时，如果输入 `npm install` 且该文件夹包含 `package.json` 文件时，则会安装它们，因为 npm 会假定这是开发部署。

  需要设置 `--production` 标志（`npm install --production`），以避免安装这些开发依赖项。

##### 20. npx运行器

  `npx` 是一个非常强大的命令，从 **npm** 的 5.2 版本（发布于 2017 年 7 月）开始可用。

  不用全局安装，直接在命令行执行一次性命令

  有很多命令，我们只需要执行一次的，但是却要全局安装。使用`npx`，可以在不全局安装依赖包的情况下，运行命令，而且运行后不会污染全局环境。

```
npx create-react-app my-react-app

```

  `npx`将`create-react-app`下载到一个临时目录，使用以后再删除。每次运行这个命令，都会重新下载依赖包，运行后删除。

  如果频繁使用`create-react-app`这个命令的话，其实全局安装更好，因为每次安装都会耗时间。

  就是在命令行执行本地已安装的依赖包命令。

  比如我们在一个目录下安装了`mocha`

```
npm install -D mocha

```

  可以这样使用它：

```
npx mocha --version

```

  也可以写到`package.json`的`scripts`中，缺点是很麻烦。

```
//package.json
"scripts": {
  "findmocha": "mocha --version",
}
```

  `npx`的原理，就是在运行它时，执行下列流程：

- 去`node_modules/.bin`路径检查`npx`后的命令是否存在，找到之后执行；
- 找不到，就去环境变量`$PATH`里面，检查`npx`后的命令是否存在，找到之后执行;
- 还是找不到，自动下载一个临时的依赖包最新版本在一个临时目录，然后再运行命令，运行完之后删除，不污染全局环境。



  使用 `@` 指定版本，并将其与 [`node` npm 软件包](https://www.npmjs.com/package/node) 结合使用：

```bash
npx node@10 -v #v10.18.1
npx node@12 -v #v12.14.1
```

  这有助于避免使用 `nvm` 之类的工具或其他 Node.js 版本管理工具。

  `npx` 并不限制使用 npm 仓库上发布的软件包。

  可以运行位于 GitHub gist 中的代码，例如：

```bash
npx https://gist.github.com/zkat/4bc19503fe9e9309e2bfaa2c58074d32
```

  当然，当运行不受控制的代码时，需要格外小心，因为强大的功能带来了巨大的责任。



### node模块化

#### 简介

  在JavaScript的ES6之前，JavaScript是没有模块化的概念的，但是在JavaScript的社区有`AMD`、`CMD`和`CommonJS`等一些模块化规范。

  nodeJS使用的是`CommonJS`规范。

#### 无模块化

##### 如何使用

  在JavaScript模块化之前，每个js文件之间会互相污染各自的变量。

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script src="./index.js"></script>
  <script src="./a.js"></script>
</body>
</html>
```

  在HTML文件中加载`index.js`和`a.js`。

```javascript
// index.js
const uname = 'Tom';

const printName = (name) => {
  console.log('hello ' + name);
}
```

```javascript
// a.js
console.log(uname);

printName(uname);
```

  由于先加载`index.js`文件，再加载`a.js`文件，所以在`a.js`文件中，可以获取到`index.js`声明的变量，以及函数。

  `a.js`打印的结果是

```javascript
'Tom'
'hello Tom'
```

##### 出现的问题

  不同的js文件会互相影响，变量名难以维护，会造成全局变量污染。

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script src="./index.js"></script>
  <script src="./a.js"></script>
  <script src="./index2.js"></script>
</body>
</html>
```

  在HTML中加载`index.js`、`a.js`和`index2.js`文件。

  由于`index.js`文件和`index2.js`文件都是你写的，你希望`index.js`文件中的变量或者函数可以在`index2.js`中使用。

```javascript
// index.js
var uname = 'Tom';
```

```javascript
// index2.js
console.log(uname);
```

  但是由于团队项目不是一个人开发，可以别人在其他js文件定义变量或函数刚好和你重名，并且别人的js文件比你先加载，那么会导致一些难以估计的错误。

```javascript
// a.js
var uname = 'Jerry';
```

  如上面的`index.js`和`a.js`文件中，都相同使用相同的变量`uname`，并且`a.js`比`index2.js`优先加载，这结果会导致`index2.js`获取的`uname`变量会是`a.js`中的`uname`变量。

  `index2.js`打印的结果是`Jerry`。

##### 一些解决办法

  由于JavaScript的无模块化，会导致一些变量全局污染的问题，那么我们可以使用什么方法解决呢？

  在ES6之前只有函数作用域和全局作用域，函数作用域中的变量不会影响全局作用域的变量，那么我们可以通过使用函数作用域来实现一个类模块化。

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script src="./index.js"></script>
  <script src="./a.js"></script>
  <script src="./index2.js"></script>
</body>
</html>
```

  在HTML中加载`index.js`、`a.js`和`index2.js`文件。

```javascript
// index.js
const indexModule = (function() {
  const name = 'Tom';
  
  const sayHello = (name) => {
    console.log('hello ' + name);
  }
  
  return {
    name,
    sayHello
  }
})()
```

```javascript
// a.js
const aModule = (function () {
  const name = 'Jerry';
  const age = 18;
  
  return {
    name,
    age
  }
})()
```

```javascript
// index2.js
indexModule.sayHello(indexModule.name); // => 'hello Tom'
```

  虽然可以根据自执行函数实现模块化，但是每个模块之间不能使用相同的全局变量名（如：`indexMoudle`、`aMoudle`)，因为还是存在变量全局污染，而函数作用域只是减少了全局作用域的污染。

##### 无模块化的加载时机

  无模块化的js文件加载是异步加载。

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <script src="./index.js"></script>
  <script src="./a.js"></script>
  <script src="./index2.js"></script>
</body>
</html>
```

  在HTML中加载`index.js`、`a.js`和`index2.js`文件。

```javascript
// index.js
setTimeout(() => {
  console.log('index.js被加载');
}, 1000 * 10)
```

```javascript
// a.js
setTimeout(() => {
  console.log('a.js被加载');
}, 500 * 10)
```

```javascript
// index2.js
console.log('index2.js被加载')
```

  输出的结果为

```javascript
'b.js被加载'
'a.js被加载'
'index.js被加载'
```

  虽然我们加载js文件的顺序是`index.js`、`a.js`、`index2.js`，但无模块化的加载却是异步的，他并不会去等待`index.js`文件加载解析并执行完才去加载其他文件。

#### CommonJS

##### 简介

  虽然某些浏览器会支持`CommonJS`，但是绝大部分浏览器不支持`CommmonJS`。

  在node中是支持`CommonJS`的。在node中，一个js文件就是一个模块，如果变量不进行导出是不可以获取其模块中的变量的。在`CommonJS`中最重要的三个对象`exports`、`module.exports`和`require`。

  在node中，模块默认导出一个空对象。

##### exports

  在node中，导出一个函数或者导出一个变量，可以使用`export`进行导出。

```javascript
// index.js
const foo = require('./foo.js');

console.log(foo.name); // 'Tom'
```

```javascript
// foo.js
const name = 'Tom';

exports.name = name;
```

  你可以使用`exports`导出一个对象，但不能将`exports`指向更改。

```javascript
// foo.js
exports = {
  name: 'Tom',
  age: 18
}
```

```javascript
// index.js
const foo = require('./foo.js');

console.log(foo) // {}
```

##### module.exports

  在node中除了`exports`能导出变量，`module.exports`也能导出变量。

```javascript
// index.js
const foo = require('./foo.js');

console.log(foo.name); // 'Tom'
```

```javascript
// foo.js
const name = 'Tom';

module.exports.name = name;
```

  与`exports`不同，`module.exports`可以直接赋值。

```javascript
// index.js
const foo = require('./foo.js');

console.log(foo); // {name: 'Tom', age: 18}
```

```javascript
// foo.js
module.export = {
  name: 'Tom',
  age: 18
}
```

  在node中真正导出变量的是`module.exports`，而`exports`只不过是·`module.exports`的一个引用。

##### require

  在node中，可以使用`require`导入node内置模块、第三方模块和模块变量。

```javascript
// index.js
// 导入内置模块
const fs = require('fs');

// 导入第三方模块
const express = require('express');

// 导入变量
const foo = require('./foo.js');
```

  `require`在node中就是一个函数。

  会根据不同的参数去查找相应的模块。


##### 三者之间的关系

  `exports`、`module.exports`都可以用来导出变量，而`require`是用来导入的变量。如果`exports`不修改指向，那么三者其实是指向同一对象。

```mermaid
graph LR;
exports --> 空对象
module.exports --> 空对象
required --> 空对象
```

  当我们修改`exports`的指向时，如

```javascript
exports = { name: 'Tom' };
```

  此时，在内存中，三者的指向分别是

```mermaid
graph LR;
exports --> name:'Tom'
module.exports --> 空对象
required --> 空对象
```

  由于在node中，主要导出是通过`module.exports`，而`exports`不过是一个`module.exports`的引用。所以导出的结果是一个空对象。

  如果三者的指向都没被修改，那么不管修改三者哪一个身上的属性，另外两者都会身上的属性都会被修改，因为三者指向同一对象。

```javascript
// index.js
const foo = require('./foo.js');

setTimeout(() => {
  console.log(foo.name);
}, 2000)
```

```javascript
// foo.js
exports.name = 'Tom'

setTimeout(() => {
  exports.name = 'Jerry';
}, 1000)
```

  运行`node index.js`打印出`Jerry`。

```javascript
// index.js
const foo = require('./foo.js');

setTimeout(() => {
  foo.name = 'Tom'
}, 1000)
```

```javascript
// foo.js
exports.name = 'Jerry'

setTimeout(() => {
  console.log(module.exports.name);
}, 2000)
```

  运行`node index.js`打印出`Tom`。

##### CommonJS加载时机

  在node中，模块被加载时，会被执行一次。

```javascript
// index.js
const foo = require('./foo.js');
```

```javascript
// foo.js
console.log('foo');
```

  运行`node index.js`打印出`foo`。

  多次加载一个模块，模块只会被运行一次。

```javascript
// index.js
const foo1 = require('./foo.js');
const foo2 = require('./foo.js');
const foo3 = require('./foo.js');
```

```javascript
// foo.js
console.log('foo');
```

  只会打印一次`foo`。

  因为node对每个模块进行了缓存，首先每个模块模块对象`module`身上都有一个`loaded`属性，该属性有两个值`true`和`false`。

  `true`表示该模块已经被加载过了，`fasle`表示该模块还没被加载。

  在`module`对象身上还有`children`属性，表示该模块加载了哪些模块。

```javascript
// index.js
const foo1 = require('./foo.js');
const foo2 = require('./foo.js');
const foo3 = require('./foo.js');

console.log(module);
```

```javascript
// foo.js
console.log('foo');
```

  运行`node index.js`可以打印出`module`对象的值。我们可以看到`module`对象身上的`children`属性中有一个`foo.js`的`module`对象，其身上的`loaded`属性`true`。

  你可能会看到`index.js`的`moudle`对象身上的`loaded`为`false`，这是因为`index.js`运行完成后，才会将`index.js`的`module`身上的`loaded`修改为`true`，而`console.log(module)`的时候，`index.js`文件还没加载完全，所以`loaded`才会是`false`。

  在node中，对于循环引用加载模块时，采用的是深度优先算法。

```mermaid
graph TB;
main --加载--> a.js
main --加载--> b.js
a.js --加载--> c.js
c.js --加载--> d.js
d.js --加载--> e.js
b.js --加载--> c.js
b.js --加载--> e.js
```

  首先`main.js`文件中先加载`a.js`和`b.js`，`a.js`加载`c.js`，`c.js`加载`d.js`，`d.js`加载`e.js`，`b.js`加载`c.js`，`b.js`加载`e.js`。那么node会怎么去加载这些模块，加载这些模块的顺序是什么？

```javascript
// main.js
const a = require('./a.js');
const b = require('./b.js');
```

```javascript
// a.js
console.log('aaa');
const c = require('./c.js')
```

```javascript
// b.js
console.log('bbb');
const c = require('./c.js')
const e = require('./e.js')
```

```javascript
// c.js
console.log('ccc');
const d = require('./d.js')
```

```javascript
// d.js
console.log('ddd');
const e = require('./e.js')
```

```javascript
// e.js
console.log('eee');
```

  运行`node main.js`，最终打印出`aaa -> ccc -> ddd -> eee -> bbb`。

  首先node先去加载`a.js`，因为`main.js`第一个加载的是`a.js`；发现`a.js`加载又加载`c.js`，此时node会去加载`c.js`；又因为`c.js`加载`d.js`，此时node会去加载`d.js`；又因为`d.js`加载`e.js`，此时node会去加载`e.js`；`e.js`没有可以加载的模块，那么node又会回头去看`main.js`，发现`mian.js`有加载`b.js`那么node会去加载`b.js`，由于`c.js`和`e.js`在node中已经加载过一次，加载过的模块在node中有缓存，所以加载完`b.js`，就不会去加载`c.js`和`e.js`。

  这就是node模块的加载方式之一，是深度优先加载。

  `CommonJs`有很好的导出和导入语法，那么为什么大多浏览器却是不支持`CommonJS`？

  这是因为`CommonJS`是同步加载的，而浏览器需要异步加载。同步加载需要等待模块加载完才能执行代码或加载下一个模块，会大大浪费时间。

  在服务端中，node的模块化文件都是本地文件，所以加载很快。但是在浏览器中，js文件需要通过网络下载，网络的延迟等一些原因，如果使用同步加载模块，那么会出现长时间的首页空白。

```javascript
// index.js
const foo = require('./foo');

console.log('index');
```

```javascript
// foo.js
console.log('foo')
```

  先打印`foo`，再打印`index`。

##### require查找机制

  `require`是一个函数，可以帮助我们查找我们想要的对象，根据不同的参数，所查找的内容不一样。

  下面是node的`require`函数的查找机制文档

> https://nodejs.org/dist/latest-v16.x/docs/api/modules.html#modules_all_together

* 情况一，`X`没有路径

  当使用`require`函数时，如果传入的是`X`，并且没有路径，那么node会优先查找内部的核心模块。如`fs`、`path`、`http`。

  ```javascript
  const fs = require('fs');
  const http = require('http');
  ```

  如果不是核心模块，也没有从`node_modules`找到该模块，那么将会报错。

* 情况二，`X`以`./`、`../`或`/`开头

  * `./`开头，会从当前文件下查找该模块。

    ```javascript
    const foo = require('./foo.js');
    ```

  * `../`开头，会从上一级目录查找

    ```javascript
    const foo = require('../foo.js');
    ```

  * `/`开头，会从根目录（电脑根目录）开始查找。

    ```javascript
    const foo = require('/foo.js');
    ```

* 情况三，`X`不带后缀名

  当`X`不带后缀名时，根据路径，首先会去查找`X`同名文件。

  `X`文件没有找到，就会查找`X.js`文件。

  `x.js`文件没找到，会去查找`x.json`文件，找到`json`文件时，会将`json`文件的全部对象当做普通对象导入。

  `X.json`文件没有找到，会去查找`X.node`文件，`X.node`文件一般是编写nodeJS插件时，会自动生成的文件。

  当这些文件都没有被找到时，那么会将`X`当做文件夹的名字去查找。

  如果当前的文件夹下有`package.json`文件，那么nodeJS会根据`package.json`文件中的`main`字段去查找文件，如果没有`main`字段或者是`package,json`文件，那么会根据下面方式查找。

  首先，查找`X`文件夹下的`index.js`文件。

  其次，查找`X`文件夹下的`index.json`文件。

  最后，查找`X`文件夹下的`index.node`文件。

  以上的文件或者文件夹都没有找到模块，那么node将会报错。


* 情况四，`X`既没有路径，也不是核心模块

  这种情况下，nodeJS会去查文件夹找当前路径下的`node_modules`文件夹下的`X`文件夹下的`package.json`文件中的`main`字段，如果`package.json`文件或`main`字段不存在，那么会去`X`文件夹下查找`index.js`文件，其次是`index.json`文件，最后是`index.node`文件。

  当前的路径（目录）没有查找到当前模块，那么nodeJS将会去上一级目录下的`node_modules`文件夹下的下的`package.json`文件中的`main`字段查找，如果`package.json`文件或`main`字段不存在，那么会去`X`文件夹下查找`index.js`文件，其次是`index.json`文件，最后是`index.node`文件。

  #### 最后会一直查找到根目录下（电脑的根目录）的`node_modules`文件夹

  可以通过当前模块的`module`对象的`paths`属性查看。

  ```javascript
  'C:\\Users\\34243\\Desktop\\node\\node_modules',
  'C:\\Users\\34243\\Desktop\\node_modules',
  'C:\\Users\\34243\\node_modules',
  'C:\\Users\\node_modules',
  'C:\\node_modules'
  ```

#### AMD



#### CMD





#### ES6  module

##### 简介

  在JavaScript ES6版本中提出了模块化的概念，使用`import`和`export`关键字进行模块的导入和导出。

  ES6 模块不是对象，而是通过`export`命令显式指定输出的代码，再通过`import`命令输入。

  ES6的`module`这种加载称为`“编译时加载”`或者`静态加载`，即 ES6 可以在编译时就完成模块加载，效率要比 CommonJS 模块的加载方式高。当然，这也导致了没法引用 ES6 模块本身，因为它不是对象。

  使用ES6 module时，如果是在浏览器直接打开文件，那么会报错

  因为同源政策的问题，ES6 module模块只能使用`http, data, chrome, chrome-extension, chrome-untrusted, https`这些协议开头。

```bash
Access to script at 'file:///C:/Users/uuer/Desktop/node/async.js' from origin 'null' has been blocked by CORS policy: Cross origin requests are only supported for protocol schemes: http, data, chrome, chrome-extension, chrome-untrusted, https.
```

  如果你使用vscode软件，那么可以安装`LiveServer`插件，使用该插件打开，那么就不会报错

##### 严格模式

  ES6 的模块自动采用严格模式，不管你有没有在模块头部加上`"use strict";`。

  严格模式主要有以下限制。

- 变量必须声明后再使用
- 函数的参数不能有同名属性，否则报错
- 不能使用`with`语句
- 不能对只读属性赋值，否则报错
- 不能使用前缀 0 表示八进制数，否则报错
- 不能删除不可删除的属性，否则报错
- 不能删除变量`delete prop`，会报错，只能删除属性`delete global[prop]`
- `eval`不会在它的外层作用域引入变量
- `eval`和`arguments`不能被重新赋值
- `arguments`不会自动反映函数参数的变化
- 不能使用`arguments.callee`
- 不能使用`arguments.caller`
- 禁止`this`指向全局对象
- 不能使用`fn.caller`和`fn.arguments`获取函数调用的堆栈
- 增加了保留字（比如`protected`、`static`和`interface`）

##### export

  ES6中，一个模块就是一个文件，使用`export`导出变量。

```javascript
const person = {
  name: 'Tom',
  age: 18
}

export { person }
```

  当然也可以使用`export default`默认导出变量。

```javascript
const person = {
  name: 'Tom',
  age: 18
}

export default person
```

  可以使用`export`导出多个变量

```javascript
const name = 'Tom';
const age = 18;
export {name, age}
```

  `export`关键字可以使用多次

```javascript
const name = 'Tom';
const age = 18;
export {name}
export {age}
```

  对于变量只能使用`export`导出一次，多次导出将会报错。

  `export default`只能使用一次，但是可以和`export`导出相同的变量

```javascript
const name = 'Tom';
const age = 18;
export {name, age}
export default name
```

##### import

  在ES6中，可以使用`import`导入变量

```javascript
import {name, age} from './foo.js'
```

  导入默认变量

```javascript
import name from './foo.js'
```

  ES6导入的模块都是只读的变量，但如果导入的变量是一个对象，那么可以修改对象里的属性和值，并且这个变量是一个引用值，在导入该变量的地方修改该变量的属性或属性值，那么相应导出的地方也会被修改。

```javascript
import {person} from './person.js'
import {name} from './foo.js'

person.name = 'Jerry';
person.job = '前端'

// 报错
name = 'Jerry'
```

  `import`后面的`from`指定模块文件的位置，可以是相对路径，也可以是绝对路径。如果不带有路径，只是一个模块名，那么必须有配置文件，告诉 JavaScript 引擎该模块的位置。

  注意，`import`命令具有提升效果，会提升到整个模块的头部，首先执行。

```javascript
person.age = 18
console.log(name, age);

import person, {name, age} from './foo.mjs'
```

  但有些情况会报错

```javascript
// 报错
import { 'f' + 'oo' } from 'my_module';

// 报错
let module = 'my_module';
import { foo } from module;

// 报错
if (x === 1) {
  import { foo } from 'module1';
} else {
  import { foo } from 'module2';
}
```

  上面三种写法都会报错，因为它们用到了表达式、变量和`if`结构。在静态分析阶段，这些语法都是没法得到值的。

  如果多次重复执行同一句`import`语句，那么只会执行一次，而不会执行多次。

 ```javascript
import 'lodash';
import 'lodash';
 ```

  上面代码仅仅执行`lodash`模块，但是不输入任何值。

```javascript
import { foo } from 'my_module';
import { bar } from 'my_module';

// 等同于
import { foo, bar } from 'my_module';
```

  上面代码中，虽然`foo`和`bar`在两个语句中加载，但是它们对应的是同一个`my_module`模块。也就是说，`import`语句是 Singleton 模式。

   目前阶段，通过 Babel 转码，CommonJS 模块的`require`命令和 ES6 模块的`import`命令，可以写在同一个模块里面，但是最好不要这样做。因为`import`在静态解析阶段执行，所以它是一个模块之中最早执行的。代码可能不会得到预期结果。

##### * 和 as

  `*`关键字可以将所有的导出赋值在一个变量上，`as`可以改变导入或导出变量的名字。

```javascript
// foo.js
const name = 'Tom'
export {name as uname}
```

  在`foo.js`中使用`as`关键字将导出的变量名更改，那么导入改变量时，得使用更改过后的变量名。

```javascript
import {uname} from './foo.js'
```

  当然，在导入时也可以使用`as`关键字

```javascript
import {age as fooAge} from './foo.js'
console.log(fooAge)
```

  `*`关键字需要和`as`关键字一起使用。

```javascript
// foo.js
const name = 'Tom';
const age = 18;
const hobbies = ['吃饭', '睡觉'];

export {name as uname, age}
export default hobbies
```

```javascript
import * as foo from './foo.js'

console.log(foo)
/*
 foo: {
  age: 18,
  default: [ '吃饭', '睡觉' ],
  uname: 'Tom'
 }
*/
```

  `*`关键字会将所有的默认导出拿到，使用`as`关键字可以重新修改变量名。

##### export和import一起使用

  如果在一个模块之中，先输入后输出同一个模块，`import`语句可以与`export`语句写在一起。

```javascript
export { foo, bar } from 'my_module';

// 可以简单理解为
import { foo, bar } from 'my_module';
export { foo, bar };
```

  当前的写法只是将变量暴露出去，内部并不能使用这些变量

  还有一些其他的写法

```javascript
export * from 'my_module';
export { default } from 'foo';
export { es6 as default } from './someModule';
export * as ns from "mod";
```

##### import()

  在ES6`module`中，`import`关键字不能出现在if判断语句中，否则会报错。

  在ES2020中，引入了`import()`函数，支持动态加载JS模块。

  `import`函数的参数`specifier`，指定所要加载的模块的位置。`import`命令能够接受什么参数，`import()`函数就能接受什么参数，两者区别主要是后者为动态加载。

`import()`返回一个 Promise 对象。下面是一个例子。

```javascript
const main = document.querySelector('main');

import(`./section-modules/${someVariable}.js`)
  .then(module => {
    module.loadPageInto(main);
  })
  .catch(err => {
    main.textContent = err.message;
  });
```

  `import()`函数可以用在任何地方，不仅仅是模块，非模块的脚本也可以使用。它是运行时执行，也就是说，什么时候运行到这一句，就会加载指定的模块。另外，`import()`函数与所加载的模块没有静态连接关系，这点也是与`import`语句不相同。`import()`类似于 Node.js 的`require()`方法，区别主要是`import()`是异步加载，`require()`是同步加载。

  由于`import()`返回 Promise 对象，所以需要使用`then()`方法指定处理函数。考虑到代码的清晰，更推荐使用`await`命令。

```javascript
async function renderWidget() {
  const container = document.getElementById('widget');
  if (container !== null) {
    // 等同于
    // import("./widget").then(widget => {
    //   widget.render(container);
    // });
    const widget = await import('./widget.js');
    widget.render(container);
  }
}

renderWidget();
```

  **import()适用的地方**

(1)按需加载

  `import()`可以在需要的时候，再加载某个模块。

```javascript
button.addEventListener('click', event => {
  import('./dialogBox.js')
  .then(dialogBox => {
    dialogBox.open();
  })
  .catch(error => {
    /* Error handling */
  })
});
```

(2)条件加载

  `import()`可以放在`if`代码块，根据不同的情况，加载不同的模块。

```javascript
if (condition) {
  import('moduleA').then(...);
} else {
  import('moduleB').then(...);
}
```

(3)动态的模块路径

  `import()`允许模块路径动态生成。

```javascript
import(f())
.then(...);
```

**注意点**

  `import()`加载模块成功以后，这个模块会作为一个对象，当作`then`方法的参数。因此，可以使用对象解构赋值的语法，获取输出接口。

````javascript
import('./myModule.js')
.then(({export1, export2}) => {
  // ...·
});
````

  如果模块有`default`输出接口，可以用参数直接获得。

```javascript
import('./myModule.js')
.then(myModule => {
  console.log(myModule.default);
});
```

  上面也可以使用解构赋值并命名的方式

```javascript
import('./myModule.js')
.then(({default: theDefault}) => {
  console.log(theDefault);
});
```

  如果想同时加载多个模块，可以采用下面的写法。

```javascript
Promise.all([
  import('./module1.js'),
  import('./module2.js'),
  import('./module3.js'),
])
.then(([module1, module2, module3]) => {
   ···
});
```

  `import()`也可以用在 async 函数之中。

```javascript
async function main() {
  const myModule = await import('./myModule.js');
  const {export1, export2} = await import('./myModule.js');
  const [module1, module2, module3] =
    await Promise.all([
      import('./module1.js'),
      import('./module2.js'),
      import('./module3.js'),
    ]);
}
main();
```

##### 在浏览器中使用

  默认情况下，浏览器是同步加载 JavaScript 脚本，即渲染引擎遇到`<script>`标签就会停下来，等到执行完脚本，再继续向下渲染。如果是外部脚本，还必须加入脚本下载的时间。

  如果脚本体积很大，下载和执行的时间就会很长，因此造成浏览器堵塞，用户会感觉到浏览器“卡死”了，没有任何响应。这显然是很不好的体验，所以浏览器允许脚本异步加载，下面就是两种异步加载的语法。

```javascript
<script src="path/to/myModule.js" defer></script>
<script src="path/to/myModule.js" async></script>
```

  上面代码中，`<script>`标签打开`defer`或`async`属性，脚本就会异步加载。渲染引擎遇到这一行命令，就会开始下载外部脚本，但不会等它下载和执行，而是直接执行后面的命令。

  `defer`与`async`的区别是：`defer`要等到整个页面在内存中正常渲染结束（DOM 结构完全生成，以及其他脚本执行完成），才会执行；`async`一旦下载完，渲染引擎就会中断渲染，执行这个脚本以后，再继续渲染。一句话，`defer`是“渲染完再执行”，`async`是“下载完就执行”。另外，如果有多个`defer`脚本，会按照它们在页面出现的顺序加载，而多个`async`脚本是不能保证加载顺序的。

  浏览器加载 ES6 模块，也使用`<script>`标签，但是要加入`type="module"`属性。

```javascript
<script type="module" src="./foo.js"></script>
```

  上面代码在网页中插入一个模块`foo.js`，由于`type`属性设为`module`，所以浏览器知道这是一个 ES6 模块。

  浏览器对于带有`type="module"`的`<script>`，都是异步加载，不会造成堵塞浏览器，即等到整个页面渲染完，再执行模块脚本，等同于打开了`<script>`标签的`defer`属性。

  如果网页有多个`<script type="module">`，它们会按照在页面出现的顺序依次执行。

  `<script>`标签的`async`属性也可以打开，这时只要加载完成，渲染引擎就会中断渲染立即执行。执行完成后，再恢复渲染。

```javascript
<script type="module" src="./foo.js" async></script>
```

  一旦使用了`async`属性，`<script type="module">`就不会按照在页面出现的顺序执行，而是只要该模块加载完成，就执行该模块。

  ES6 模块也允许内嵌在网页中，语法行为与加载外部脚本完全一致

```javascript
<script type="module">
  import utils from "./utils.js";

  // other code
</script>
```

##### 在node中使用

  CommonJS 模块是 Node.js 专用的，与 ES6 模块不兼容。语法上面，两者最明显的差异是，CommonJS 模块使用`require()`和`module.exports`，ES6 模块使用`import`和`export`。

  在nodeJS中，js文件默认是使用`require()`和`module.exports`对模块进行导入导出，如果想使用`export`和`import`，那么将`.js`后缀改为`.mjs`或者可以在项目的`package.json`文件中，指定`type`字段为`module`。

```json
// package.json
{
  "type": "module"
}
```

  如果这时还要使用 CommonJS 模块，那么需要将 CommonJS 脚本的后缀名都改成`.cjs`。如果没有`type`字段，或者`type`字段为`commonjs`，则`.js`脚本会被解释成 CommonJS 模块。

##### package.json 的 exports 字段 

  在`package.json`中，`main`字段可以设置包的主入口，`require()`和`import`加载该包时都会去查找`main`字段的路径。

  但是，如果当前的`package.json`文件中`type`字段是`module`，那么就不能使用`require()`导入，因为 CommonJS 模块不能处理`export`命令。

  `package.json`文件的`exports`字段的优先级高于`main`字段。它有多种用法。

(1) 子目录别名

  `package.json`文件的`exports`字段可以指定脚本或子目录的别名。

```javascript
// ./node_modules/es-module-package/package.json
{
  "exports": {
    "./submodule": "./src/submodule.js"
  }
}
```

  上面的代码指定`src/submodule.js`别名为`submodule`，然后就可以从别名加载这个文件。

```javascript
// ./node_modules/es-module-package/package.json
{
  "exports": {
    "./features/": "./src/features/"
  }
}

import feature from 'es-module-package/features/x.js';
// 加载 ./node_modules/es-module-package/src/features/x.js
```

  如果没有指定别名，就不能用“模块+脚本名”这种形式加载脚本。

(2) main 的别名

`exports`字段的别名如果是`.`，就代表模块的主入口，优先级高于`main`字段，并且可以直接简写成`exports`字段的值。

```json
{
  "exports": {
    ".": "./main.js"
  }
}

// 等同于
{
  "exports": "./main.js"
}
```

  由于`exports`字段只有支持 ES6 的 Node.js 才认识，所以可以用来兼容旧版本的 Node.js。

```json
{
  "main": "./main-legacy.cjs",
  "exports": {
    ".": "./main-modern.cjs"
  }
}
```

  上面代码中，老版本的 Node.js （不支持 ES6 模块）的入口文件是`main-legacy.cjs`，新版本的 Node.js 的入口文件是`main-modern.cjs`。

(3) 条件加载

  利用`.`这个别名，可以为 ES6 模块和 CommonJS 指定不同的入口。目前，这个功能需要在 Node.js 运行的时候，打开`--experimental-conditional-exports`标志。

```json
{
  "type": "module",
  "exports": {
    ".": {
      "require": "./main.cjs",
      "default": "./main.js"
    }
  }
}
```

  上面代码中，别名`.`的`require`条件指定`require()`命令的入口文件（即 CommonJS 的入口），`default`条件指定其他情况的入口（即 ES6 的入口）。

  上面的写法可以简写如下。

```json
{
  "exports": {
    "require": "./main.cjs",
    "default": "./main.js"
  }
}
```

  注意，如果同时还有其他别名，就不能采用简写，否则会报错。

```json
{
  // 报错
  "exports": {
    "./feature": "./lib/feature.js",
    "require": "./main.cjs",
    "default": "./main.js"
  }
}
```

##### ES6 module加载方式

  ES6 module加载是异步加载

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <script src="./module.js" type="module"></script>
  <script src="./index.js"></script>
</head>
<body>
</body>
</html>
```

```javascript
// index.js
console.log('index')
```

```javascript
// module.js
console.log('module')
```

  先打印`index`，再打印`module`

#### ES6 module 和 Commonjs

- CommonJS 模块输出的是一个值的拷贝，ES6 模块输出的是值的引用。
- CommonJS 模块是运行时加载，ES6 模块是编译时输出接口。
- CommonJS 模块的`require()`是同步加载模块，ES6 模块的`import`命令是异步加载，有一个独立的模块依赖的解析阶段。

**(1) 第一点不同**

  CommonJS导出的是一个对象，输出的是值的拷贝，也就是说，一旦输出一个值，模块内部的变化就影响不到这个值

```javascript
// foo.js
var counter = 3;
function incCounter() {
  counter++;
}
module.exports = {
  counter: counter,
  incCounter: incCounter,
};
```

```javascript
// index.js
var mod = require('./foo.js');

console.log(mod.counter);  // 3
mod.incCounter();
console.log(mod.counter); // 3
```

  上面代码说明，`foo.js`模块加载以后，它的内部变化就影响不到输出的`mod.counter`了。这是因为`mod.counter`是一个原始类型的值，会被缓存。除非写成一个函数，才能得到内部变动后的值。

  ES6 模块的运行机制与 CommonJS 不一样。JS 引擎对脚本静态分析的时候，遇到模块加载命令`import`，就会生成一个只读引用。等到脚本真正执行时，再根据这个只读引用，到被加载的那个模块里面去取值。换句话说，ES6 的`import`有点像 Unix 系统的“符号连接”，原始值变了，`import`加载的值也会跟着变。因此，ES6 模块是动态引用，并且不会缓存值，模块里面的变量绑定其所在的模块。

```javascript
// foo.mjs
export let counter = 3;
export function incCounter() {
  counter++;
}
```

```javascript
// index.mjs
import { counter, incCounter } from './foo.mjs';
console.log(counter); // 3
incCounter();
console.log(counter); // 4
```

  `export`通过接口，输出的是同一个值。不同的脚本加载这个接口，得到的都是同样的实例。

##### CommonJS加载ES6 module

  CommonJS 的`require()`命令不能加载 ES6 模块，会报错，只能使用`import()`这个方法加载。

```javascript
// index.cjs
(async () => {
  await import('./my-app.mjs');
})();
```

  上面代码可以在 CommonJS 模块中运行。

`  require()`不支持 ES6 模块的一个原因是，它是同步加载，而 ES6 模块内部可以使用顶层`await`命令，导致无法被同步加载。

##### ES6 module加载CommonJS

  ES6 模块的`import`命令可以加载 CommonJS 模块，但是只能整体加载，不能只加载单一的输出项。

```javascript
// 正确
import packageMain from 'commonjs-package';

// 报错
import { method } from 'commonjs-package';
```

  加载单一的输出项，可以写成下面这样

```javascript
import packageMain from 'commonjs-package';
const { method } = packageMain;
```

  还有一种变通的加载方法，就是使用 Node.js 内置的`module.createRequire()`方法。

```javascript
// cjs.cjs
module.exports = 'cjs';

// esm.mjs
import { createRequire } from 'module';

const require = createRequire(import.meta.url);

const cjs = require('./cjs.cjs');
cjs === 'cjs'; // true
```

##### CommonJS循环加载

  CommonJS 模块的重要特性是加载时执行，即脚本代码在`require`的时候，就会全部执行。一旦出现某个模块被"循环加载"，就只输出已经执行的部分，还未执行的部分不会输出

```javascript
// a.js
exports.done = false;
var b = require('./b.js');
console.log(`在 a.js 之中，b.done = ${b.done}`);
exports.done = true;
console.log('a.js 执行完毕');
```

```javascript
// b.js
exports.done = false;
var a = require('./a.js');
console.log(`在 b.js 之中，a.done = ${a.done}`);
exports.done = true;
console.log('b.js 执行完毕');
```

  上面代码中，`a.js`先输出一个`done`变量，然后加载另一个脚本文件`b.js`。注意，此时`a.js`代码就停在这里，等待`b.js`执行完毕，再往下执行。











### 内置模块

#### assert

#### buffer

##### 简介

`Buffer` 对象用于表示固定长度的字节序列。许多 Node.js API 都支持 `Buffer`。

`Buffer` 类是 JavaScript [`Uint8Array`](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) 类的子类，并使用涵盖额外用例的方法对其进行扩展。Node.js API 在支持 `Buffer` 的地方也接受纯 [`Uint8Array`](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array)。

虽然 `Buffer` 类在全局作用域内可用，但仍然建议通过 import 或 require 语句显式地引用它（对于`.mjs`文件需要显示引入）。

```js
import { Buffer } from 'node:buffer';

// 创建 0填充的 buffer 缓冲区
const buf1 = Buffer.alloc(10);

// 创建一个长度为 10 的 buffer
// 填充每个值为 1.
const buf2 = Buffer.alloc(10, 1);

// 创建一个长度为 10 的未初始化缓冲区。 
// 这比调用 Buffer.alloc() 更快，但返回的 
// Buffer 实例可能包含旧数据，需要使用 fill()、write() 
// 或其他填充 Buffer 内容的函数来覆盖。
const buf3 = Buffer.allocUnsafe(10);

//  创建一个包含字节 [1, 2, 3] 的缓冲区。
const buf4 = Buffer.from([1, 2, 3]);

// 创建一个包含字节 [1, 1, 1, 1] 的缓冲区 - 条目 
// 都使用 `(value & 255)` 截断，以符合 0-255 的范围。
// <Buffer 04 01 01 01 03 ff>
const buf5 = Buffer.from([260, 257.5, -255, '1', '3', 255]);

// 创建一个缓冲区，其中包含字符串 "tést "的 UTF-8 编码字节： 
// [0x74, 0xc3, 0xa9, 0x73, 0x74] （十六进制表示法） 
// [116, 195, 169, 115, 116] （十进制表示法
const buf6 = Buffer.from('tést');

//  创建一个包含 Latin-1 字节 [0x74, 0xe9, 0x73, 0x74] 的缓冲区。指定特定编码
const buf7 = Buffer.from('tést', 'latin1');
```

##### buffer和string转换

在 `Buffer` 和字符串之间转换时，可以指定字符编码。如果未指定字符编码，则默认使用 UTF-8。

```js
import { Buffer } from 'node:buffer';

const buf = Buffer.from('hello world', 'utf8');

console.log(buf.toString('hex'));
// Prints: 68656c6c6f20776f726c64
console.log(buf.toString('base64'));
// Prints: aGVsbG8gd29ybGQ=

console.log(Buffer.from('fhqwhgads', 'utf8'));
// Prints: <Buffer 66 68 71 77 68 67 61 64 73>
console.log(Buffer.from('fhqwhgads', 'utf16le'));
// Prints: <Buffer 66 00 68 00 71 00 77 00 68 00 67 00 61 00 64 00 73 00>
```

Node.js 缓冲区接受它们接收到的编码字符串的所有大小写变体。例如，UTF-8 可以指定为 `'utf8'`、`'UTF8'` 或 `'uTf8'`。

Node.js 目前支持的字符编码如下：

- `'utf8'`（别名：`'utf-8'`）：多字节编码的 Unicode 字符。许多网页和其他文档格式都使用 [UTF-8](https://en.wikipedia.org/wiki/UTF-8)。这是默认的字符编码。将 `Buffer` 解码为不专门包含有效 UTF-8 数据的字符串时，Unicode 替换字符 `U+FFFD` � 将用于表示这些错误。
- `'utf16le'`（别名：`'utf-16le'`）：多字节编码的 Unicode 字符。与 `'utf8'` 不同，字符串中的每个字符都将使用 2 或 4 个字节进行编码。Node.js 仅支持 [UTF-16](https://en.wikipedia.org/wiki/UTF-16) 的 [little-endian](https://en.wikipedia.org/wiki/Endianness) 变体。
- `'latin1'`：Latin-1 代表 [ISO-8859-1](https://en.wikipedia.org/wiki/ISO-8859-1)。此字符编码仅支持 `U+0000` 至 `U+00FF` 的 Unicode 字符。每个字符都使用单个字节进行编码。不符合该范围的字符将被截断并映射到该范围内的字符。

使用以上编码之一将 `Buffer` 转换为字符串称为解码，将字符串转换为 `Buffer` 称为编码。

Node.js 还支持以下二进制转文本的编码。对于二进制到文本的编码，命名约定是相反的：将 `Buffer` 转换为字符串通常称为编码，将字符串转换为 `Buffer` 称为解码。

- `'base64'`：[Base64](https://en.wikipedia.org/wiki/Base64) 编码。从字符串创建 `Buffer` 时，此编码也将正确接受 [RFC 4648，第 5 节](https://tools.ietf.org/html/rfc4648#section-5) 中指定的 "URL 和文件名安全字母表"。base64 编码的字符串中包含的空白字符（例如空格、制表符和换行符）会被忽略。
- `'base64url'`：[RFC 4648，第 5 节](https://tools.ietf.org/html/rfc4648#section-5) 中指定的 [base64url](https://tools.ietf.org/html/rfc4648#section-5) 编码。当从字符串创建 `Buffer` 时，此编码也将正确接受常规的 base64 编码的字符串。当将 `Buffer` 编码为字符串时，此编码将忽略填充。
- `'hex'`：将每个字节编码为两个十六进制字符。当解码不完全由偶数个十六进制字符组成的字符串时，可能会发生数据截断。请参阅下面的示例。

还支持以下旧版字符编码：

- `'ascii'`：仅适用于 7 位 [ASCII](https://en.wikipedia.org/wiki/ASCII) 数据。当将字符串编码为 `Buffer` 时，这等效于使用 `'latin1'`。当将 `Buffer` 解码为字符串时，使用此编码将在解码为 `'latin1'` 之前额外取消设置每个字节的最高位。通常，没有理由使用此编码，因为在编码或解码纯 ASCII 文本时，`'utf8'`（或者，如果已知数据始终是纯 ASCII，则为 `'latin1'`）将是更好的选择。它仅用于旧版兼容性。
- `'binary'`：`'latin1'` 的别名。此编码的名称很容易让人误解，因为这里列出的所有编码都在字符串和二进制数据之间进行转换。对于字符串和 `Buffer` 之间的转换，通常 `'utf8'` 是正确的选择。
- `'ucs2'`, `'ucs-2'`:`'utf16le'` 的别名。UCS-2 过去指的是 UTF-16 的一种变体，它不支持代码点大于 U+FFFF 的字符。在 Node.js 中，始终支持这些代码点。

```js
import { Buffer } from 'node:buffer';

Buffer.from('1ag123', 'hex');
// Prints <Buffer 1a>, data truncated when first non-hexadecimal value
// ('g') encountered.

Buffer.from('1a7', 'hex');
// Prints <Buffer 1a>, data truncated when data ends in single digit ('7').

Buffer.from('1634', 'hex');
// Prints <Buffer 16 34>, all data represented.拷贝
```

现代 Web 浏览器遵循 [WHATWG 编码标准](https://encoding.spec.whatwg.org/)，它将 `'latin1'` 和 `'ISO-8859-1'` 别名为 `'win-1252'`。这意味着在执行 `http.get()` 之类的操作时，如果返回的字符集是 WHATWG 规范中列出的字符集之一，则服务器实际上可能返回 `'win-1252'` 编码的数据，使用 `'latin1'` 编码可能会错误地解码字符。

#### fs

##### flags

以下标志在 `flag` 选项接受字符串的任何地方可用。

- `'a'`：打开文件进行追加。如果文件不存在，则创建该文件。

- `'ax'`：类似于 `'a'` 但如果路径存在则失败。

- `'a+'`：打开文件进行读取和追加。如果文件不存在，则创建该文件。

- `'ax+'`：类似于 `'a+'` 但如果路径存在则失败。

- `'as'`：以同步模式打开文件进行追加。如果文件不存在，则创建该文件。

- `'as+'`：以同步模式打开文件进行读取和追加。如果文件不存在，则创建该文件。

- `'r'`：打开文件进行读取。如果文件不存在，则会发生异常。

- `'rs'`：打开文件以同步模式读取。如果文件不存在，则会发生异常。

- `'r+'`：打开文件进行读写。如果文件不存在，则会发生异常。

- `'rs+'`：以同步模式打开文件进行读写。指示操作系统绕过本地文件系统缓存。

  这主要用于在 NFS 挂载上打开文件，因为它允许跳过可能过时的本地缓存。它对 I/O 性能有非常实际的影响，因此除非需要，否则不建议使用此标志。

  这不会将 `fs.open()` 或 `fsPromises.open()` 变成同步阻塞调用。如果需要同步操作，应该使用类似 `fs.openSync()` 的东西。

- `'w'`：打开文件进行写入。创建（如果它不存在）或截断（如果它存在）该文件。

- `'wx'`：类似于 `'w'` 但如果路径存在则失败。

- `'w+'`：打开文件进行读写。创建（如果它不存在）或截断（如果它存在）该文件。

- `'wx+'`：类似于 `'w+'` 但如果路径存在则失败。

##### access(path[, mode])

* `path`：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
* `mode`： [integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 
  * 默认值：`fs.constants.F_OK`

检测用户是否有权限访问 path 指定的文件

测试用户对 path 指定的文件或目录的权限。模式参数是一个可选整数，用于指定要执行的可访问性检查。模式应为 fs.constants.F_OK，或由 fs.constants.R_OK、fs.constants.W_OK 和 fs.constants.X_OK 中任意一个的 bitwise OR 组成的掩码（例如 fs.constants.W_OK | fs.constants.R_OK）。

```js
import { access, constants } from 'node:fs/promises';

try {
  await access('/etc/passwd', constants.R_OK | constants.W_OK);
  console.log('can access');
} catch {
  console.error('cannot access');
} 
```

检查文件或者目录是否存在

```js
import { access } from 'node:fs/promises';

try {
  await access('/etc/passwd');
  console.log('文件或者目录存在');
} catch {
  console.error('文件或者目录不存在');
} 
```

##### appendFile(path, data[, mode])

* `path`： [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.org/docs/latest/api/buffer.html#class-buffer) | [url](https://nodejs.org/docs/latest/api/url.html#the-whatwg-url-api) | [fileHandle](https://nodejs.org/docs/latest/api/fs.html#class-filehandle) filename or [FileHandle](https://nodejs.org/docs/latest/api/fs.html#class-filehandle)
* `data`： [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.org/docs/latest/api/buffer.html#class-buffer)
* `options`： [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 
    - 默认值：`'utf8'`
  - `mode` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 
    - 默认值：`0o666`
  - `flag` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 参见 [支持文件系统 `flags`](https://nodejs.cn/api/fs.html#file-system-flags)。
    - 默认值：`'a'`。
  - `flush`：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 如果是 `true`，则在关闭基础文件描述符之前将其刷新。
    - 默认值：`false`。

异步地将数据追加到文件，如果该文件尚不存在，则创建该文件。`data` 可以是字符串或 [buffer](https://nodejs.cn/api/buffer.html#class-buffer)。

如果 `options` 是字符串，则它指定 `encoding`。

`mode` 选项仅影响新创建的文件。有关详细信息，请参阅 [`fs.open()`](https://nodejs.cn/api/fs.html#fsopenpath-flags-mode-callback)。

可以将 `path` 指定为已打开用于追加（使用 `fsPromises.open()`）的 [fileHandle](https://nodejs.cn/api/fs.html#class-filehandle)。

```js
import { appendFile } from 'node:fs/promises';

const path = './example.txt';
const data = "append data in example.txt"

try {
  await appendFile(path, data, 'utf-8')
  // appendFile(path, data, { encoding: 'utf8', flag: 'a' })
} catch (error) {
  console.log(error);
}
```

##### chmod(path, mode)

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，需要更改文件或者目录的路径
- `mode` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type)，新的权限模式，可以是数值或字符串

更改文件或目录的权限，成功将调用 then 方法

```js
import { chmod } from 'node:fs/promises';

const filePath = './example.txt';
const newMode = 0o755; // 设置文件权限为 rwxr-xr-x

try {
  await chmod(filePath, newMode);
  // 使用 字符串
  // chmod(filePath, '0o755')
  console.log(`Permissions changed successfully.`);
} catch (err) {
  console.error(`Error changing permissions: ${err}`);
}
```

确保在调用这些方法时，你有足够的权限去改变文件或目录的权限。如果权限不足，这些方法将会失败并抛出错误。

##### chown(path, uid, gid)

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，文件或目录的路径。
- `uid` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type)， 新的所有者的用户 ID。
- `gid` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type)， 新的所属组的组 ID。

改变文件或目录的所有者和所属组

```js
import { chown } from 'node:fs/promises';

const filePath = './example.txt';
const uid = 1000; // 用户ID
const gid = 1000; // 组ID

try {
  await chown(filePath, uid, gid);
  console.log(`Ownership changed successfully.`);
} catch (err) {
  console.error(`Error changing ownership: ${err}`);
}
```

- `uid` 和 `gid` 必须是有效的用户 ID 和组 ID。通常，这些 ID 可以通过查询系统用户数据库获得。
- 你需要有适当的权限来改变文件或目录的所有者和所属组。如果没有足够的权限，这些方法将失败并抛出错误。
- 在 Windows 系统中，`fs.chown()` 和 `fs.chownSync()` 方法并不适用，因为 Windows 使用不同的所有权和权限模型。

确保在调用这些方法之前，你已经验证了 `uid` 和 `gid` 的有效性，并且你有权限执行此操作。

##### copyFile(src, dest[, mode])

- `src` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api) ，要复制的源文件路径
- `dest` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api) ，复制操作的目标文件路径
- `mode` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) ，指定复制操作行为的可选修饰符（`[0,7]`的取值范围）。可以创建一个由两个或多个值的按位或组成的掩码（例如 `fs.constants.COPYFILE_EXCL | fs.constants.COPYFILE_FICLONE`）**默认值：`0`。**
  - `fs.constants.COPYFILE_EXCL`：如果 `dest` 已经存在，则复制操作将失败。
  - `fs.constants.COPYFILE_FICLONE`：复制操作将尝试创建写时复制引用链接。如果平台不支持写时复制，则使用后备复制机制。
  - `fs.constants.COPYFILE_FICLONE_FORCE`：复制操作将尝试创建写时复制引用链接。如果平台不支持写时复制，则该操作将失败。

异步地将 `src` 复制到 `dest`。默认情况下，如果 `dest` 已经存在，则会被覆盖。

无法保证复制操作的原子性。如果在打开目标文件进行写入后发生错误，则将尝试删除目标文件。

```js
import { copyFile } from 'node:fs/promises';

const src = './example.txt';
const dest = './destination.txt';

try {
  await copyFile(src, dest);
  console.log('File copied and permissions set successfully.');
} catch (err) {
  console.error('Error copying file:', err);
}
```

使用`COPYFILE_EXCL`，当`destination.txt`文件存在时报错

```js
import { copyFile, constants } from 'node:fs/promises';

try {
  await copyFile('./source.txt', './destination.txt', constants.COPYFILE_EXCL);
  console.log('source.txt was copied to destination.txt');
} catch {
  console.error('The file could not be copied');
} 
```

##### cp(src, dest[, options])

- `src` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api) ，要复制的源路径。
- `dest` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api) ，要复制到的目标路径。
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `dereference` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 取消引用符号链接。默认值：`false`。
  - `errorOnExist` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 当 `force` 是 `false` 且目标存在时，抛出错误。默认值：`false`。
  - `filter` ：[function](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) 过滤复制文件/目录的函数。返回 `true` 则复制条目，返回 `false` 则忽略它。忽略目录时，其所有内容也将被跳过。还可以返回解析为 `true` 或 `false` 默认值的 `Promise`：`undefined`。
    - `src`：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 要复制的源路径。
    - `dest` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 要复制到的目标路径。
    - 返回：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) | [promise](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
  - `force` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 覆盖现有文件或目录。如果将此设置为 false 并且目标存在，则复制操作将忽略错误。使用 `errorOnExist` 选项更改此行为。默认值：`true`。
  - `mode`： [integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 复制操作的修饰符。默认值：`0`。参见 [`fsPromises.copyFile()`](https://nodejs.cn/api/fs.html#fspromisescopyfilesrc-dest-mode) 的 `mode` 标志。
  - `preserveTimestamps`： [boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 当为 `true` 时，则 `src` 的时间戳将被保留。默认值：`false`。
  - `recursive` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 递归复制目录默认：`false`
  - `verbatimSymlinks` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 当为 `true` 时，则符号链接的路径解析将被跳过。默认值：`false`

将整个目录结构从 `src` 异步地复制到 `dest`，包括子目录和文件。

当将目录复制到另一个目录时，不支持 globs，并且行为类似于 `cp dir1/ dir2/`。

复制文件

```js
import { cp } from 'node:fs/promises'

const source = './example.txt';
const destination = './example2.txt';

try {
  await cp(source, destination)
  console.log('File copied successfully.');
} catch (error) {
  console.error('Error copying file:', error);
}
```

复制目录

```js
import { cp } from 'node:fs/promises'

const sourceDir = './sourceDir';
const destinationDir = './destinationDir';

try {
  await cp(sourceDir, destinationDir, { recursive: true });
  console.log('Directory copied successfully.');
} catch (error) {
  console.error('Error copying directory:', error);
}
```

- 当复制目录时，必须将 `recursive` 选项设置为 `true`，否则 `fsPromises.cp()` 将只复制顶级目录而不包含其内容。
- 如果目标路径已存在并且 `force` 选项为 `true`，则 `fsPromises.cp()` 将覆盖目标路径上的文件或目录。如果 `force` 为 `false`，并且目标路径已存在，`fsPromises.cp()` 将抛出一个错误。

##### glob(pattern[, options])

- `pattern` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [string\[]](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `cwd` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 当前工作目录。默认值：`process.cwd()`
  - `exclude`： [function](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) 过滤文件/目录的功能。返回 `true` 以排除该项目，返回 `false` 以包含该项目。默认值：`undefined`。
  - `withFileTypes` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 如果 glob 应将路径返回为 Dirents，则为 `true`，否则为 `false`。默认值：`false`。

```js
import { glob } from 'node:fs/promises';

for await (const entry of glob('**/*.js'))
  console.log(entry);
```

##### lchmod(path, mode)

已被弃用

##### lchown(path, uid, gid)

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，要改变拥有者和组的文件或符号链接的路径。
- `uid` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type)， 新的所有者的用户 ID。
- `gid` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type)， 新的所属组的组 ID。

用于异步改变文件的所有者和组，但它不会跟随符号链接，也就是说，它会改变符号链接本身的拥有者和组，而不是它指向的实际文件的拥有者和组。

```js
import { lchown } from 'node:fs/promises'

const path = './example.txt';
const uid = 1000; // 用户 ID
const gid = 1000;

try {
  await lchown(path, uid, gid);
  console.log('Ownership changed successfully.');
} catch (error) {
  console.error('Error changing ownership:', error);
}
```

##### lutimes(path, atime, mtime)

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，要更新时间戳的文件路径。
- `atime` ：[number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) | [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [Date](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)，新的最后访问时间，以秒为单位的 Unix 时间戳。
- `mtime`： [number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) | [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [Date](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)，新的最后修改时间，同样以秒为单位的 Unix 时间戳。

以与 [`fsPromises.utimes()`](https://nodejs.cn/api/fs.html#fspromisesutimespath-atime-mtime) 相同的方式更改文件的访问和修改时间，不同之处在于如果路径引用符号链接，则该链接不会取消引用：相反，符号链接本身的时间戳被改变了。

```js
import { lutimes } from 'node:fs/promises'

const path = './example.txt';
const atime = Math.floor(Date.now() / 1000); // 当前时间，转换为 Unix 时间戳
const mtime = atime;

try {
  await lutimes(path, atime, mtime);
  console.log('Timestamps updated successfully.');
} catch (error) {
  console.error('Error updating timestamps:', error);
}
```

##### link(existingPath, newPath)

- `existingPath` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，源文件的路径，即要为其创建硬链接的文件。
- `newPath`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，新创建的硬链接的路径。

创建从 `existingPath` 到 `newPath` 的新链接。有关更多详细信息，请参阅 POSIX [`link(2)`](http://man7.org/linux/man-pages/man2/link.2.html) 文档。

```js
import { link } from 'node:fs/promises'

const existingPath = './example.txt';
const newPath = './hard-link-to-example.txt';

try {
  await link(existingPath, newPath);
  console.log('Hard link created successfully.');
} catch (error) {
  console.error('Error creating hard link:', error);
}
```

##### lstat(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)， 要查询状态的文件或符号链接的路径
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `bigint` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 返回的 [](https://nodejs.cn/api/fs.html#class-fsstats) 对象中的数值是否应为 `bigint`。默认值：`false`。

除非是软链接，不然硬链接的文件信息还是链接的文件本身信息

```js
import { lstat } from 'node:fs/promises'

const path = './example.txt';

try {
  const stats = await lstat(path);
  console.log('File status:', stats);
  console.log('Is it a symbolic link?', stats.isSymbolicLink());
  console.log('Is it a regular file?', stats.isFile());
} catch (error) {
  console.error('Error getting file status:', error);
}
```

##### mkdir(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)， 要创建的目录的路径
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | [integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type)
  - `recursive`： [boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 默认值：`false`，如果设为 `true`，则会递归创建目录路径中不存在的父目录。`
  - `mode` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) Windows 上不支持。默认值：`0o777`。表示新目录的权限模式，但在大多数系统上会被环境的 umask 值所限制。

异步地创建目录。

可选的 `options` 参数可以是指定 `mode`（权限和粘性位）的整数，也可以是具有 `mode` 属性和 `recursive` 属性（指示是否应创建父目录）的对象。当 `path` 是已存在的目录时，调用 `fsPromises.mkdir()` 仅在 `recursive` 为 false 时才导致拒绝（将会调用 `reject()` 方法）。

```js
import { mkdir } from 'node:fs/promises';

try {
  const projectFolder = new URL('./test/project/', import.meta.url);
  const createDir = await mkdir(projectFolder, { recursive: true });

  console.log(`created ${createDir}`);
} catch (err) {
  console.error(err.message);
}
```

`recursive: true` 表示如果目录路径中包含的父目录不存在，也将创建这些父目录

##### mkdtemp(prefix[, options])

- `prefix` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)， 必需的字符串参数，用于指定新创建的临时目录名的前缀。
- `options`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 默认值：`'utf8'`

这个方法会在指定的前缀后面加上一个随机的六字符十六进制后缀，以确保目录名的唯一性，从而避免与其他进程创建的目录冲突。

创建唯一的临时目录。通过在所提供的 `prefix` 的末尾附加六个随机字符来生成唯一的目录名称。由于平台的不一致，请避免在 `prefix` 中尾随 `X` 字符。某些平台，尤其是 BSD，可能返回六个以上的随机字符，并将 `prefix` 中的尾随 `X` 字符替换为随机字符。

可选的 `options` 参数可以是指定编码的字符串，也可以是具有 `encoding` 属性（指定要使用的字符编码）的对象。

```js
import { mkdtemp } from 'node:fs/promises';
import { join } from 'node:path';
import { tmpdir } from 'node:os';

try {
  await mkdtemp(join(tmpdir(), 'foo-'));
} catch (err) {
  console.error(err);
} 
```

另一个例子：

```js
import { mkdtemp } from 'node:fs/promises'

const prefix = 'temp-dir-';

try {
  const tempDirPath = await mkdtemp(prefix);
  console.log(`Temporary directory created at: ${tempDirPath}`);
} catch (error) {
  console.error('Error creating temporary directory:', error);
}
```

如果多个进程同时调用 `mkdtemp()` 并使用相同的前缀，仍然有可能出现命名冲突，尽管这种可能性很小。

##### open(path, flags[, mode])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，必需的字符串或 Buffer，表示要打开的文件的路径。
- `flags` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 参见 [支持文件系统 `flags`](https://nodejs.cn/api/fs.html#file-system-flags)。默认值：`'r'`。
  - `'r'`：只读方式打开文件。
  - `'w'`：写入方式打开文件，如果文件不存在则创建；如果存在则截断为零长度。
  - `'a'`：追加方式打开文件，如果文件不存在则创建；如果存在则文件指针置于文件末尾。
  - `'r+'`：读写方式打开文件，如果文件不存在则抛出错误。
  - `'w+'`：读写方式打开文件，如果文件不存在则创建；如果存在则截断为零长度。
  - `'a+'`：读写方式打开文件，如果文件不存在则创建；如果存在则文件指针置于文件末尾。
- `mode` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 如果创建文件，则设置文件模式（权限和粘性位）。默认值：`0o666`（可读可写）

用于打开一个文件并返回一个文件描述符，该描述符可以用于后续的文件操作，如读取、写入或关闭文件。`fsPromises.open()` 方法返回一个 Promise，该 Promise 在文件成功打开后解析为一个 `fs.FileHandle` 对象，该对象包含了文件描述符和其他用于文件操作的方法。

打开 [FileHandle](https://nodejs.cn/api/fs.html#class-filehandle)。

有关更多详细信息，请参阅 POSIX [`open(2)`](http://man7.org/linux/man-pages/man2/open.2.html) 文档。

如 [命名文件、路径、以及命名空间](https://docs.microsoft.com/en-us/windows/desktop/FileIO/naming-a-file) 所述，某些字符 (`< > : " / \ | ? *`) 在 Windows 下是保留的。在 NTFS 下，如果文件名包含冒号，Node.js 将打开文件系统流，如 [这个 MSDN 页面](https://docs.microsoft.com/en-us/windows/desktop/FileIO/using-streams) 所述。

```js
import { open } from 'node:fs/promises'

const filePath = './example.txt';

try {
  const fileHandle = await open(filePath, 'w');
  console.log('File opened successfully.');
  // 使用 fileHandle 进行文件操作
  await fileHandle.writeFile('Hello, world!\n');
  await fileHandle.close();
} catch (error) {
  console.error('Error opening file:', error);
}
```

在这个例子中，文件将以写入模式 (`'w'`) 打开，如果文件不存在则会被创建。然后，使用 `fileHandle.writeFile()` 方法向文件写入数据，并在操作完成后使用 `fileHandle.close()` 方法关闭文件。

- 当使用 `'w'` 或 `'w+'` 标志打开文件时，如果文件已存在，其内容将被清空。
- 使用完文件后，务必调用 `fileHandle.close()` 方法来关闭文件，释放系统资源。
- `fsPromises.open()` 方法返回的 `fs.FileHandle` 对象提供了多种方法，如 `read()`, `write()`, `truncate()`, `chmod()`, `stat()`, `close()` 等，用于执行各种文件操作。

##### opendir(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 
    - 默认值：`'utf8'`
  - `bufferSize` ：[number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 当从目录读取时，在内部缓冲的目录条目数。值越大，性能越好，但内存使用率越高。默认值：`32`
  - `recursive` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 已解析的 `Dir` 将是包含所有子文件和目录的 [AsyncIterable](https://tc39.github.io/ecma262/#sec-asynciterable-interface)。
    - 默认值：`false`

异步地打开目录进行迭代扫描。有关更多详细信息，请参阅 POSIX [`opendir(3)`](http://man7.org/linux/man-pages/man3/opendir.3.html) 文档。

创建 [fs.dir](https://nodejs.cn/api/fs.html#class-fsdir)，其中包含用于从目录读取和清理目录的所有进一步的函数。

`encoding` 选项设置在打开目录和随后的读取操作时 `path` 的编码。

使用异步迭代的示例：

```js
import { opendir } from 'node:fs/promises';

try {
    
  const dir = await opendir('./');
  for await (const dirent of dir)
    console.log(dirent.name);
} catch (err) {
  console.error(err);
} 
```

当使用异步迭代器时，[fs.dir](https://nodejs.cn/api/fs.html#class-fsdir) 对象将在迭代器退出后自动关闭。

##### readdir(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 默认值：`'utf8'`
  - `withFileTypes` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 默认值：`false`
  - `recursive` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 如果是 `true`，则递归读取目录的内容。在递归模式下，它将列出所有文件、子文件和目录。默认值：`false`。

用于读取指定目录下的文件和子目录列表。

可选的 `options` 参数可以是指定编码的字符串，也可以是具有 `encoding` 属性（指定用于文件名的字符编码）的对象。如果 `encoding` 设置为 `'buffer'`，则返回的文件名将作为 [buffer](https://nodejs.cn/api/buffer.html#class-buffer) 对象传入。

如果 `options.withFileTypes` 设置为 `true`，则返回的数组将包含 [fs.dirent](https://nodejs.cn/api/fs.html#class-fsdirent) 个对象。

```js
import { readdir } from 'node:fs/promises';

try {
  const files = await readdir(path);
  for (const file of files)
    console.log(file);
} catch (err) {
  console.error(err);
} 
```

我们可以使用递归方法遍历子目录

##### readFile(path[, options])

- `path`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 默认值：`null`
  - `flag` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 参见 [支持文件系统 `flags`](https://nodejs.cn/api/fs.html#file-system-flags)。默认值：`'r'`。
  - `signal`： [abortSignal](https://nodejs.cn/api/globals.html#class-abortsignal) 允许中止正在进行的 readFile

异步地读取文件的全部内容。

如果未指定编码（使用 `options.encoding`），则数据作为 [buffer](https://nodejs.cn/api/buffer.html#class-buffer) 对象返回。否则，数据将为字符串。

如果 `options` 是字符串，则它指定编码。

当 `path` 是目录时，`fsPromises.readFile()` 的行为是特定于平台的。在 macOS、Linux 和 Windows 上，promise 将使用错误拒绝。在 FreeBSD 上，将返回目录内容的表示。

读取位于运行代码同一目录下的 `package.json` 文件的示例：

```js
import { readFile } from 'node:fs/promises';

try {
  const filePath = new URL('./package.json', import.meta.url);
  const contents = await readFile(filePath, { encoding: 'utf8' });
  console.log(contents);
} catch (err) {
  console.error(err.message);
}
```

可以使用 [abortsignal](https://nodejs.cn/api/globals.html#class-abortsignal) 中止正在进行的 `readFile`。如果请求中止，则返回的 promise 将使用 `AbortError` 拒绝：

```js
import { readFile } from 'node:fs/promises';

try {
  const controller = new AbortController();
  const { signal } = controller;
  const promise = readFile(fileName, { signal });

  // Abort the request before the promise settles.
  controller.abort();

  await promise;
} catch (err) {
  // When a request is aborted - err is an AbortError
  console.error(err);
} 
```

中止正在进行的请求不会中止单个操作系统请求，而是中止内部缓冲的 `fs.readFile` 执行。

任何指定的 [FileHandle](https://nodejs.cn/api/fs.html#class-filehandle) 必须支持读取。

##### readlink(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)，如果设置为 `'buffer'`，返回值将是一个 Buffer 对象。
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 默认值：`'utf8'`

读取 `path` 引用的符号链接的内容。有关更多详细信息，请参阅 POSIX [`readlink(2)`](http://man7.org/linux/man-pages/man2/readlink.2.html) 文档。`linkString` 的成功兑现了这一 promise。

可选的 `options` 参数可以是指定编码的字符串，也可以是具有 `encoding` 属性（指定用于返回的链接路径的字符编码）的对象。如果将 `encoding` 设置为 `'buffer'`，则返回的链接路径将作为 [buffer](https://nodejs.cn/api/buffer.html#class-buffer) 对象传入。

```js
import { readlink } from 'node:fs/promises';

const linkPath = 'example-symbol-link.txt'

try {
  const targetPath = await readlink(linkPath);
  console.log(`The symbolic link points to: ${targetPath}`);
} catch (error) {
  console.error('Error reading symbolic link:', error);
}
```

如果软链接存在并且可以被读取，它将打印出链接指向的实际文件路径。

##### realpath(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)，如果设置为 `'buffer'`，返回值将是一个 Buffer 对象。
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 默认值：`'utf8'`

用于异步解析给定路径的绝对路径，同时展开所有符号链接。这个方法特别有用，当你需要确定一个文件或目录的确切位置，而不受任何中间符号链接的影响时。

使用与 `fs.realpath.native()` 函数相同的语义确定 `path` 的实际位置。

仅支持可以转换为 UTF8 字符串的路径。

可选的 `options` 参数可以是指定编码的字符串，也可以是具有 `encoding` 属性（指定用于路径的字符编码）的对象。如果 `encoding` 设置为 `'buffer'`，则返回的路径将作为 [](https://nodejs.cn/api/buffer.html#class-buffer) 对象传入。

在 Linux 上，将 Node.js 与 musl libc 链接时，必须将 procfs 文件系统挂载在 `/proc` 上，此函数才能起作用。Glibc 没有此限制。

```js
import { realpath } from 'node:fs/promises';

const linkPath = 'example-symbol-link.txt'

try {
  const resolvedPath = await realpath(linkPath);
  console.log(`The real path is: ${resolvedPath}`);
} catch (error) {
  console.error('Error resolving real path:', error);
}
```

- 如果提供的 `path` 不存在或不是一个有效的路径，`fsPromises.realpath()` 将会抛出错误。
- `fsPromises.realpath()` 会递归地解析所有符号链接，直到找到一个非链接的文件或目录为止。
- 解析路径的过程可能会比较慢，特别是当路径包含多个嵌套的符号链接时，因此在性能敏感的应用中应谨慎使用。
- 返回的路径总是绝对路径，无论原始路径是相对还是绝对的。
- 当在具有严格权限控制的环境中使用时，如果在解析路径的过程中遇到权限受限的目录，`fsPromises.realpath()` 可能会失败。

##### rename(oldPath, newPath)

- `oldPath`：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `newPath`：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)

将 `oldPath` 重命名为 `newPath`。

```js
import { rename } from 'node:fs/promises';

const oldFilePath = './old-file.txt';
const newFilePath = './new-file.txt';

try {
  await rename(oldFilePath, newFilePath);
  console.log('File renamed successfully.');
} catch (error) {
  console.error('Error renaming file:', error);
}
```

`fsPromises.rename()` 提供了一个异步的方式来重命名或移动文件或目录，这对于需要在异步环境中管理文件系统的应用程序非常有用。在使用时，确保正确处理可能的错误情况，特别是在涉及文件覆盖或跨文件系统移动文件时。

##### rmdir(path[, options])

* `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
* `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `maxRetries` ：[number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 如果遇到 `EBUSY`、`EMFILE`、`ENFILE`、`ENOTEMPTY` 或 `EPERM` 错误，Node.js 将在每次尝试时以 `retryDelay` 毫秒的线性退避等待时间重试该操作。此选项表示重试次数。如果 `recursive` 选项不为 `true`，则忽略此选项。默认值：`0`。
  - `recursive` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 如果为 `true`，则执行递归目录删除。在递归模式下，操作将在失败时重试。默认值：`false`。已弃用（虽然已被弃用，但是还能够使用，node版本为20.12）。
  - `retryDelay` ：[number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 重试之间等待的时间（以毫秒为单位）。如果 `recursive` 选项不为 `true`，则忽略此选项。默认值：`100`。

删除由 `path` 标识的目录，但前提是该目录必须为空。

在文件（而不是目录）上使用 `fsPromises.rmdir()` 会导致 promise 被拒绝，在 Windows 上使用 `ENOENT` 错误，在 POSIX 上使用 `ENOTDIR` 错误。

要获得类似于 `rm -rf` Unix 命令的行为，则使用具有选项 `{ recursive: true, force: true }` 的 [`fsPromises.rm()`](https://nodejs.cn/api/fs.html#fspromisesrmpath-options)。

```js
import { rmdir } from 'node:fs/promises';

const dirPath = './my-directory';

try {
  await rmdir(dirPath, { recursive: true });
  console.log('Directory removed successfully.');
} catch (error) {
  console.error('Error removing directory:', error);
}
```

`fsPromises.rmdir()` 提供了一个异步的方式来删除空目录，而使用 `recursive` 选项（已被弃用）则可以删除非空目录及其所有内容

##### rm(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options`： [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `force` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 当为 `true` 时，则允许删除只读文件或目录，如果 `path` 不存在，则异常将被忽略。默认值：`false`。
  - `maxRetries` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 如果遇到 `EBUSY`、`EMFILE`、`ENFILE`、`ENOTEMPTY` 或 `EPERM` 错误，Node.js 将在每次尝试时以 `retryDelay` 毫秒的线性退避等待时间重试该操作。此选项表示重试次数。如果 `recursive` 选项不为 `true`，则忽略此选项。默认值：`0`。
  - `recursive` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 如果为 `true`，则执行递归目录删除。在递归模式下，操作将在失败时重试。默认值：`false`。
  - `retryDelay` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 重试之间等待的时间（以毫秒为单位）。如果 `recursive` 选项不为 `true`，则忽略此选项。默认值：`100`。

删除文件和目录（在标准 POSIX `rm` 实用工具上建模）。

```js
import { rm } from 'node:fs/promises';

const dirPath = './my-directory';

try {
  await rm(dirPath, { recursive: true, force: true });
  console.log('Directory and its contents removed successfully.');
} catch (error) {
  console.error('Error removing directory and its contents:', error);
}
```

`fsPromises.rm()` 提供了一个更灵活的异步方式来删除文件或目录，支持递归删除和强制删除只读文件或目录。如果 `path` 指向的是一个文件而不是目录，`fsPromises.rm()` 仍然可以删除它，无需设置 `recursive` 选项。

##### stat(path[, options])

- `path`：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `bigint`： [boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 返回的 [](https://nodejs.cn/api/fs.html#class-fsstats) 对象中的数值是否应为 `bigint`。默认值：`false`。

`stat()` 返回一个 Promise，该 Promise 在文件或目录状态信息成功读取后解析为一个 `Stats` 对象。如果操作过程中发生错误，Promise 将被拒绝，并附带一个错误对象。

```js
import { stat } from 'node:fs/promises';

const filePath = './example.txt';

try {
  const stats = await stat(filePath);
  if (stats.isFile()) {
    console.log(`File size: ${stats.size} bytes`);
    console.log(`Last modified: ${stats.mtime}`);
  } else if (stats.isDirectory()) {
    console.log('This is a directory.');
  } else if (stats.isSymbolicLink()) {
    console.log('This is a symbolic link.');
  }
} catch (error) {
  console.error('Error getting file stats:', error);
}
```

`Stats` 对象包含了关于文件或目录的详细信息，包括但不限于：

- `isFile()`：判断是否为普通文件。
- `isDirectory()`：判断是否为目录。
- `isBlockDevice()`：判断是否为块设备。
- `isCharacterDevice()`：判断是否为字符设备。
- `isSymbolicLink()`：判断是否为符号链接。
- `isFIFO()`：判断是否为命名管道（FIFO）。
- `isSocket()`：判断是否为套接字。
- `dev`：设备标识符。
- `ino`：inode 编号。
- `mode`：保护模式。
- `nlink`：硬链接数量。
- `uid`：用户 ID。
- `gid`：组 ID。
- `rdev`：如果是特殊文件，表示设备类型和编号。
- `size`：文件大小，对于目录，这个值没有意义。
- `blksize`：块大小。
- `blocks`：占用的块数量。
- `birthtime`：文件或目录的创建时间。
- `atime` 或 `atimeMs`：最后访问时间。
- `mtime` 或 `mtimeMs`：最后修改时间。
- `ctime` 或 `ctimeMs`：inode 上次更改的时间。

##### statfs(path[, options])

- `path`：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `bigint`： [boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 返回的 [](https://nodejs.cn/api/fs.html#class-fsstats) 对象中的数值是否应为 `bigint`。默认值：`false`。

获取当前工作目录所在文件系统的信息

```js
import { statfs } from 'node:fs/promises';

const path = './cli-test/bin';

try {
  const stats = await statfs(path);
  console.log(`Total blocks: ${stats.blocks}`);
  console.log(`Free blocks: ${stats.bfree}`);
  console.log(`Available blocks for non-superuser: ${stats.bavail}`);
  console.log(`Total inodes: ${stats.files}`);
  console.log(`Free inodes: ${stats.ffree}`);
} catch (error) {
  console.error('Error getting filesystem stats:', error);
}
```

- `bfree`：可用的块数。
- `blocks`：总的块数。
- `bavail`：可用于非超级用户可用的块数。
- `bsize`：文件系统块大小。
- `frsize`：基本或首选的文件系统块大小。
- `files`：总的inode数。
- `ffree`：可用的inode数。
- `favail`：可用于非超级用户的inode数。
- `flags`：文件系统标志。
- `namemax`：最大文件名长度。

##### symlink(target, path[, type])

- `target` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `type` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 默认值：`null`

创建软链接。

`type` 参数仅在 Windows 平台上使用，可以是 `'dir'`、`'file'` 或 `'junction'` 之一。如果 `type` 参数不是字符串，则 Node.js 将自动检测 `target` 类型并使用 `'file'` 或 `'dir'`。如果 `target` 不存在，将使用 `'file'`。Windows 交接点要求目标路径是绝对路径。使用 `'junction'` 时，`target` 参数将自动规范化为绝对路径。NTFS 卷上的连接点只能指向目录。

```js
import { symlink } from 'node:fs/promises';

const source = '/path/to/source';
const link = '/path/to/link';


try {
  await symlink(source, link);
  console.log('Symbolic link created successfully.');
} catch (err) {
  console.error('Error creating symbolic link:', err);
}
```

一般情况下直接运行可以会权限不够，window系统需要使用系统管理员的cmd或powershell运行，linux需要加上 sudo。

##### truncate(path[, len])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `len` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 默认值：`0`

用于异步截断文件的方法。这个方法可以将文件的大小减少到指定的长度，如果未指定长度，则默认将文件大小减少到 0 字节。这在需要清空文件或调整文件大小时非常有用。

```js
import { truncate } from 'node:fs/promises';

const filePath = './example.txt';
const newLength = 3; 

try {
  await truncate(filePath, newLength);
  console.log(`File truncated to ${newLength} bytes.`);
} catch (error) {
  console.error('Error truncating file:', error);
}
```

##### unlink(path)

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)

如果 `path` 指向符号链接，则删除该链接，但不影响链接所指向的文件或目录。如果 `path` 指向的文件路径不是符号链接，则删除文件。有关更多详细信息，请参阅 POSIX [`unlink(2)`](http://man7.org/linux/man-pages/man2/unlink.2.html) 文档。

```js
import { unlink } from 'node:fs/promises';

const filePath = './test/a/b/c/d.txt';

try {
  await unlink(filePath);
  console.log('File deleted successfully.');
} catch (error) {
  console.error('Error deleting file:', error);
}
```

如果指定的是目录也会报错

##### utimes(path, atime, mtime)

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)，要更新时间戳的文件路径。
- `atime` ：[number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) | [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [Date](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)，新的最后访问时间，以秒为单位的 Unix 时间戳。
- `mtime`： [number](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) | [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [Date](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)，新的最后修改时间，同样以秒为单位的 Unix 时间戳。

更新文件的访问时间和修改时间

`atime` 和 `mtime` 参数遵循以下规则：

- 值可以是代表 Unix 纪元时间的数字，`Date`，或像 `'123456789.0'` 这样的数字字符串。
- 如果该值不能转换为数字，或者是 `NaN`、`Infinity` 或 `-Infinity`，则会抛出 `Error`。

```js
import { utimes } from 'node:fs/promises';

const filePath = './example.txt';
const now = new Date();

try {
  await utimes(filePath, now, now);
  console.log('File times updated successfully.');
} catch (error) {
  console.error('Error updating file times:', error);
}
```

##### watch(filename[, options])

- `filename` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `persistent` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 指示只要正在监视文件，进程是否应继续运行。默认值：`true`。
  - `recursive` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 指示是应监视所有子目录，还是仅监视当前目录。这在指定目录时适用，并且仅适用于受支持的平台（参见 [caveats](https://nodejs.cn/api/fs.html#caveats)）。默认值：`false`。
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 指定用于传给监听器的文件名的字符编码。默认值：`'utf8'`。
  - `signal` ：[AbortSignal](https://nodejs.cn/api/globals.html#class-abortsignal) 用于指示监视器何时应停止的 [](https://nodejs.cn/api/globals.html#class-abortsignal)。
- 返回：[AsyncIterator](https://tc39.github.io/ecma262/#sec-asynciterator-interface) 个具有以下属性的对象：
  - `eventType` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 变更类型
  - `filename` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 变更的文件的名称。

返回异步迭代器，其监视 `filename` 上的更改，其中 `filename` 是文件或目录。

```js
const { watch } = require('node:fs/promises');

const ac = new AbortController();
const { signal } = ac;
setTimeout(() => ac.abort(), 10000);

(async () => {
  try {
    const watcher = watch(__filename, { signal });
    for await (const event of watcher)
      console.log(event);
  } catch (err) {
    if (err.name === 'AbortError')
      return;
    throw err;
  }
})(); 
```

在大多数平台上，只要目录中文件名出现或消失，就会触发 `'rename'`。

`fs.watch()` 的所有 [caveats](https://nodejs.cn/api/fs.html#caveats) 也适用于 `fsPromises.watch()`。

##### writeFile(file, data[, options])

- `file` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api) | [FileHandle](https://nodejs.cn/api/fs.html#class-filehandle) 文件名或 `FileHandle`
- `data` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [TypeArray](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray) | [DataView](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView) | [AsyncIterator](https://tc39.github.io/ecma262/#sec-asynciterable-interface) | [Iterator](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol) | [stream](https://nodejs.cn/api/stream.html#stream)
- `options` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
  - `encoding` [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 默认值：`'utf8'`
  - `mode` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 默认值：`0o666`
  - `flag` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 参见 [支持文件系统 `flags`](https://nodejs.cn/api/fs.html#file-system-flags)。默认值：`'w'`。
  - `flush` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 如果所有数据都成功写入文件，并且 `flush` 是 `true`，则使用 `filehandle.sync()` 来刷新数据。默认值：`false`。
  - `signal` ：[AbortSignal](https://nodejs.cn/api/globals.html#class-abortsignal) 允许中止正在进行的 writeFile

异步地将数据写入文件，如果文件已经存在，则替换该文件。`data` 可以是字符串、缓冲区、[asynciterable](https://tc39.github.io/ecma262/#sec-asynciterable-interface)、或 [iterable](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol) 对象。

如果 `data` 是缓冲区，则忽略 `encoding` 选项。

如果 `options` 是字符串，则它指定编码。

`mode` 选项仅影响新创建的文件。有关详细信息，请参阅 [`fs.open()`](https://nodejs.cn/api/fs.html#fsopenpath-flags-mode-callback)。

任何指定的 [FileHandle](https://nodejs.cn/api/fs.html#class-filehandle) 都必须支持写入。

在同一个文件上多次使用 `fsPromises.writeFile()` 而不等待 promise 被解决是不安全的。

与 `fsPromises.readFile` 类似 - `fsPromises.writeFile` 是一种便捷方法，它在内部执行多个 `write` 调用以写入传递给它的缓冲区。对于性能敏感的代码，则考虑使用 [`fs.createWriteStream()`](https://nodejs.cn/api/fs.html#fscreatewritestreampath-options) 或 [`filehandle.createWriteStream()`](https://nodejs.cn/api/fs.html#filehandlecreatewritestreamoptions)。

可以使用 [abortsignal](https://nodejs.cn/api/globals.html#class-abortsignal) 取消 `fsPromises.writeFile()`。取消是 "best effort"，可能仍有一些数据要写入。

```js
import { writeFile } from 'node:fs/promises';
import { Buffer } from 'node:buffer';

try {
  const controller = new AbortController();
  const { signal } = controller;
  const data = new Uint8Array(Buffer.from('Hello Node.js'));
  const promise = writeFile('message.txt', data, { signal });

  // Abort the request before the promise settles.
  controller.abort();

  await promise;
} catch (err) {
  // When a request is aborted - err is an AbortError
  console.error(err);
} 
```

中止正在进行的请求不会中止单个操作系统请求，而是中止内部缓冲的 `fs.writeFile` 执行。

另一个简单的例子

```js
import { writeFile } from 'node:fs/promises';

const filePath = './example.txt';
const data = 'Hello, world!';

try {
  await writeFile(filePath, data);
  console.log('Data written to file successfully.');
} catch (error) {
  console.error('Error writing to file:', error);
}
```

##### fs.close(fd[, callback])

- `fd` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type)
- `callback` ：[function](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)
  - `err` ：[Error](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)

用于关闭一个已打开的文件描述符的方法。在 Node.js 中，文件描述符是在调用 `fs.open()`, `fs.createReadStream()`, `fs.createWriteStream()`, 或者其他一些打开文件的函数时返回的。关闭文件描述符是非常重要的，因为它释放了系统资源，并且防止了文件描述符耗尽的情况。

```js
const fs = require('fs');

const filePath = './example.txt';

fs.open(filePath, 'r', (err, fd) => {
  if (err) {
    console.error('Error opening file:', err);
    return;
  }

  fs.close(fd, (err) => {
    if (err) {
      console.error('Error closing file:', err);
      return;
    }
    console.log('File descriptor closed successfully.');
  });
});
```

##### fs.createReadStream(path[, options])

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [buffer](https://nodejs.cn/api/buffer.html#class-buffer) | [url](https://nodejs.cn/api/url.html#the-whatwg-url-api)
- `options` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) | [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
  - `flags` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 参见 [支持文件系统 `flags`](https://nodejs.cn/api/fs.html#file-system-flags)`。默认为 `'r'`，表示文件打开的模式。
  - `encoding` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 默认值：`null`,如果设置，流将以指定的字符编码读取数据，例如 `'utf8'`。
  - `fd` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) | [FileHandle](https://nodejs.cn/api/fs.html#class-filehandle) 默认值：`null`, 整数，如果提供，流将使用给定的文件描述符进行读取。
  - `mode` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 默认值：`0o666`
  - `autoClose` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 默认值：`true`,布尔值，默认为 `true`，表示是否在流结束时自动关闭文件描述符。
  - `emitClose` ：[boolean](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) 默认值：`true`
  - `start` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type),整数，表示开始读取的字节位置。
  - `end` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 默认值：`Infinity`整数，表示停止读取的字节位置（不包括该位置）
  - `highWaterMark` ：[integer](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Number_type) 默认值：`64 * 1024`, 整数，表示内部缓冲区的大小，这影响了流的性能和内存使用。
  - `fs` ：[object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 默认值：`null`
  - `signal` ：[abortsignal](https://nodejs.cn/api/globals.html#class-abortsignal) | [null](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#Null_type) 默认值：`null`

与 [streamreadable](https://nodejs.cn/api/stream.html#class-streamreadable) 的 16 KiB 默认 `highWaterMark` 不同，此方法返回的流的默认 `highWaterMark` 为 64 KiB。

`fs.createReadStream()` 返回一个 ReadableStream 对象，可以监听各种事件，如 `'data'`, `'end'`, `'error'` 等

`options` 可以包括 `start` 和 `end` 值，以从文件中读取一定范围的字节，而不是整个文件。`start` 和 `end` 均包含在内并从 0 开始计数，允许的值在 [0, [`Number.MAX_SAFE_INTEGER`](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER)] 范围内。如果指定了 `fd` 并且 `start` 被省略或 `undefined`，则 `fs.createReadStream()` 从当前文件位置顺序读取。`encoding` 可以是 [buffer](https://nodejs.cn/api/buffer.html#class-buffer) 接受的任何一种。

如果指定了 `fd`，则 `ReadStream` 将忽略 `path` 参数并使用指定的文件描述符。这意味着不会触发 `'open'` 事件。`fd` 应该是阻塞的；非阻塞 `fd` 应该传递给 [net.socket](https://nodejs.cn/api/net.html#class-netsocket)。

如果 `fd` 指向仅支持阻塞读取的字符设备（例如键盘或声卡），则读取操作不会在数据可用之前完成。这可以防止进程退出和流自然关闭。

默认情况下，流将在销毁后触发 `'close'` 事件。将 `emitClose` 选项设置为 `false` 以更改此行为。

通过提供 `fs` 选项，可以覆盖 `open`、`read` 和 `close` 的相应 `fs` 实现。当提供了 `fs` 选项时，则需要覆盖 `read`。如果未提供 `fd`，则还需要覆盖 `open`。如果 `autoClose` 是 `true`，则还需要覆盖 `close`。

```js
import { createReadStream } from 'node:fs';

// Create a stream from some character device.
const stream = createReadStream('/dev/input/event0');
setTimeout(() => {
  stream.close(); // This may not close the stream.
  // Artificially marking end-of-stream, as if the underlying resource had
  // indicated end-of-file by itself, allows the stream to close.
  // This does not cancel pending read operations, and if there is such an
  // operation, the process may still not be able to exit successfully
  // until it finishes.
  stream.push(null);
  stream.read(0);
}, 100); 拷贝
```

```js
import { createReadStream } from 'node:fs'

const filePath = './exampleabc.txt';

const readStream = createReadStream('./example.txt', { encoding: 'utf8' });

readStream.on('data', (chunk) => {
  console.log(chunk);
});

readStream.on('end', () => {
  console.log('Finished reading file.');
});

readStream.on('error', (err) => {
  console.error('Error reading file:', err);
});
```

如果 `autoClose` 选项被设置为 `true`，文件描述符将被自动关闭。如果需要手动关闭，可以在流结束时调用 `readStream.destroy()`。

如果 `autoClose` 为 false，则即使出现错误，文件描述符也不会关闭。关闭它并确保没有文件描述符泄漏是应用的责任。如果 `autoClose` 设置为 true（默认行为），则在 `'error'` 或 `'end'` 时，文件描述符将自动关闭。

`mode` 设置文件模式（权限和粘滞位），但前提是文件已创建。

读取 100 个字节长的文件的最后 10 个字节的示例：

```js
import { createReadStream } from 'node:fs';

createReadStream('sample.txt', { start: 90, end: 99 }); 
```

如果 `options` 是字符串，则它指定编码。

##### fs.exists(path, callback)

#### constants

| 常量                   | 八进制  | 描述                |
| :--------------------- | :------ | :------------------ |
| `fs.constants.S_IRUSR` | `0o400` | 由所有者可读        |
| `fs.constants.S_IWUSR` | `0o200` | 由所有者可写        |
| `fs.constants.S_IXUSR` | `0o100` | 由所有者可执行/搜索 |
| `fs.constants.S_IRGRP` | `0o40`  | 由群组可读          |
| `fs.constants.S_IWGRP` | `0o20`  | 由群组可写          |
| `fs.constants.S_IXGRP` | `0o10`  | 由群组可执行/搜索   |
| `fs.constants.S_IROTH` | `0o4`   | 由其他人可读        |
| `fs.constants.S_IWOTH` | `0o2`   | 由其他人可写        |
| `fs.constants.S_IXOTH` | `0o1`   | 由其他人可执行/搜索 |

构建 `mode` 的一种更简单的方法是使用三个八进制数字的序列（例如 `765`）。最左边的数字（示例中的 `7`）指定文件所有者的权限。中间的数字（示例中的 `6`）指定群组的权限。最右边的数字（示例中的 `5`）指定其他人的权限。

| 数字 | 描述               |
| :--- | :----------------- |
| `7`  | 可读、可写、可执行 |
| `6`  | 可读可写           |
| `5`  | 可读可执行         |
| `4`  | 只读               |
| `3`  | 可写可执行         |
| `2`  | 只写               |
| `1`  | 只执行             |
| `0`  | 没有权限           |

例如，八进制值 `0o765` 表示：

- 所有者可以读取、写入、以及执行文件。
- 群组可以读取和写入文件。
- 其他人可以读取和执行文件。

在需要文件模式的地方使用原始数字时，任何大于 `0o777` 的值都可能导致特定于平台的行为不支持一致工作。因此，像 `S_ISVTX`、`S_ISGID` 或 `S_ISUID` 这样的常量不会在 `fs.constants` 中暴露。

注意事项：在 Windows 上只能修改写权限，没有实现 group、owner、其他权限的区分。

#### path

##### resolve()

语法：

```js
path.resolve([...paths])
```

* `paths`：string

直接调用默认返回当前文件所运行的路径，与`process.pwd()`相同

当参数 path 是相对路径时，就会将路径进行拼接

```js
// D:/nodejs
path.resolve();
// D:/nodejs/a.js
path.resolve('./a.js');
```

当参数 path 是绝对路径时，就会切换到当前路径

```js
// D:/nodejs
path.resolve();
// D:/a.js
path.resolve('/a.js');
```

当参数出现`../`时，就会根据当前的路径切换到上一层路径

```js
// D:/nodejs
path.resolve();
// D:/
path.resolve('../');
```

可以传入多个参数

```js
// D:/nodejs
path.resolve();
// D:/nodejs/a/b/c.js
path.resolve('a', 'b', './c.js');
```

**示例：**

```js
path.resolve('/foo/bar', './baz');
// Returns: '/foo/bar/baz'

path.resolve('/foo/bar', '/tmp/file/');
// Returns: '/tmp/file'

path.resolve('wwwroot', 'static_files/png/', '../gif/image.gif');
// If the current working directory is /home/myself/node,
// this returns '/home/myself/node/wwwroot/static_files/gif/image.gif' 
```

##### basename()

语法：

```js
path.basename(path[, suffix]);
```

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
- `suffix` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) 要删除的可选后缀

示例：

```js
path.basename('/foo/bar/baz/asdf/quux.html');
// Returns: 'quux.html'

path.basename('/foo/bar/baz/asdf/quux.html', '.html');
// Returns: 'quux'
```

尽管 Windows 通常以不区分大小写的方式处理文件名（包括文件扩展名），但此函数不会。例如，`C:\\foo.html` 和 `C:\\foo.HTML` 指的是同一个文件，但 `basename` 将扩展名视为区分大小写的字符串：

```js
path.win32.basename('C:\\foo.html', '.html');
// Returns: 'foo'

path.win32.basename('C:\\foo.HTML', '.html');
// Returns: 'foo.HTML' 拷贝
```

如果 `path` 不是字符串，或者如果给定 `suffix` 并且不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### delimiter

语法：

```js
path.delimiter
```

获取不同平台的路径定界符

- `;` ：用于 Windows
- `:` ：用于 POSIX

```js
console.log(process.env.PATH);
// Prints: 'C:\Windows\system32;C:\Windows;C:\Program Files\node\'

process.env.PATH.split(path.delimiter);
// Returns ['C:\\Windows\\system32', 'C:\\Windows', 'C:\\Program Files\\node\\']
```

##### dirname()

语法：

```js
path.dirname(path);
```

* `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

`path.dirname()` 方法返回 `path` 的目录名，类似于 Unix `dirname` 命令。尾随的目录分隔符被忽略，见 [`path.sep`](https://nodejs.cn/api/path.html#pathsep)。

```js
path.dirname('/foo/bar/baz/asdf/quux');
// Returns: '/foo/bar/baz/asdf' 
```

如果 `path` 不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### extname()

语法：

```js
path.extname(path);
```

* `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

`path.extname()` 方法返回 `path` 的扩展名，即 `path` 的最后一部分中从最后一次出现的 `.`（句点）字符到字符串的结尾。如果 `path` 的最后一部分中没有 `.`，或者除了 `path` 的基本名称（参见 `path.basename()`）的第一个字符之外没有 `.` 个字符，则返回空字符串。

```js
path.extname('index.html');
// Returns: '.html'

path.extname('index.coffee.md');
// Returns: '.md'

path.extname('index.');
// Returns: '.'

path.extname('index');
// Returns: ''

path.extname('.index');
// Returns: ''

path.extname('.index.md');
// Returns: '.md' 
```

如果 `path` 不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### format()

语法：

```js
path.format(pathObject);
```

- `pathObject`： [object](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) 任何具有以下属性的 JavaScript 对象：
  - `dir` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
  - `root`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
  - `base`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
  - `name`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
  - `ext`： [string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

`path.format()` 方法从对象返回路径字符串。这与 [`path.parse()`](https://nodejs.cn/api/path.html#pathparsepath) 相反。

当向 `pathObject` 提供属性时，存在一个属性优先于另一个属性的组合：

- 如果提供 `pathObject.dir`，则忽略 `pathObject.root`
- 如果 `pathObject.base` 存在，则忽略 `pathObject.ext` 和 `pathObject.name`

在 Windows 上：

```js
path.format({
  dir: 'C:\\path\\dir',
  base: 'file.txt',
});
// Returns: 'C:\\path\\dir\\file.txt' 
```

##### isAbsolute()

语法：

```js
path.isAbsolute(path)
```

- `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

`path.isAbsolute()` 方法确定 `path` 是否为绝对路径。

如果给定的 `path` 是长度为0的字符串，则将返回 `false`。

```js
path.isAbsolute('//server');    // true
path.isAbsolute('\\\\server');  // true
path.isAbsolute('C:/foo/..');   // true
path.isAbsolute('C:\\foo\\..'); // true
path.isAbsolute('bar\\baz');    // false
path.isAbsolute('bar/baz');     // false
path.isAbsolute('.');           // false
```

如果 `path` 不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### join()

语法：

```js
path.join([...paths])
```

- `...paths` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type) ，路径片段的序列

`path.join()` 方法使用特定于平台的分隔符作为定界符将所有给定的 `path` 片段连接在一起，然后规范化生成的路径。

零长度的 `path` 片段被忽略。如果连接的路径字符串是零长度字符串，则将返回 `'.'`，表示当前工作目录。

```js
path.join('/foo', 'bar', 'baz/asdf', 'quux', '..');
// Returns: '/foo/bar/baz/asdf'

path.join('foo', {}, 'bar');
// Throws 'TypeError: Path must be a string. Received {}' 拷贝
```

如果任何路径片段不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### normalize()

语法：

```js
path.normalize(path);
```

* `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

`path.normalize()` 方法规范化给定的 `path`，解析 `'..'` 和 `'.'` 片段。

当找到多个连续的路径片段分隔符（例如 POSIX 上的 `/` 和 Windows 上的 `\` 或 `/`）时，则它们将被平台特定路径片段分隔符（POSIX 上的 `/` 和 Windows 上的 `\`）的单个实例替换。保留尾随的分隔符。

如果 `path` 是零长度字符串，则返回 `'.'`，表示当前工作目录。

在 POSIX 上，此函数应用的规范化类型并不严格遵守 POSIX 规范。例如，此函数将用单个斜杠替换两个前导正斜杠，就好像它是常规绝对路径一样，而一些 POSIX 系统为恰好以两个正斜杠开头的路径分配特殊含义。类似地，此函数执行的其他替换（例如删除 `..` 段）可能会改变底层系统解析路径的方式。

例如，在 POSIX 上：

```js
path.normalize('/foo/bar//baz/asdf/quux/..');
// Returns: '/foo/bar/baz/asdf' 
```

在 Windows 上：

```js
path.normalize('C:\\temp\\\\foo\\bar\\..\\');
// Returns: 'C:\\temp\\foo\\' 
```

由于 Windows 识别多个路径分隔符，两个分隔符都将被 Windows 首选分隔符 (`\`) 的实例替换：

```js
path.win32.normalize('C:////temp\\\\/\\/\\/foo/bar');
// Returns: 'C:\\temp\\foo\\bar' 
```

如果 `path` 不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### parse()

语法：

```js
path.parse(path)
```

* `path` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

`path.parse()` 方法返回一个对象，其属性表示 `path` 的重要元素。尾随的目录分隔符被忽略，见 [`path.sep`](https://nodejs.cn/api/path.html#pathsep)。

返回的对象将具有以下属性：

- `dir` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
- `root` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
- `base` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
- `name` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
- `ext` ：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

例如，在 POSIX 上：

```js
path.parse('/home/user/dir/file.txt');
// Returns:
// { root: '/',
//   dir: '/home/user/dir',
//   base: 'file.txt',
//   ext: '.txt',
//   name: 'file' } 拷贝
┌─────────────────────┬────────────┐
│          dir        │    base    │
├──────┬              ├──────┬─────┤
│ root │              │ name │ ext │
"  /    home/user/dir / file  .txt "
└──────┴──────────────┴──────┴─────┘
(All spaces in the "" line should be ignored. They are purely for formatting.) 拷贝
```

在 Windows 上：

```js
path.parse('C:\\path\\dir\\file.txt');
// Returns:
// { root: 'C:\\',
//   dir: 'C:\\path\\dir',
//   base: 'file.txt',
//   ext: '.txt',
//   name: 'file' } 拷贝
┌─────────────────────┬────────────┐
│          dir        │    base    │
├──────┬              ├──────┬─────┤
│ root │              │ name │ ext │
" C:\      path\dir   \ file  .txt "
└──────┴──────────────┴──────┴─────┘
(All spaces in the "" line should be ignored. They are purely for formatting.) 拷贝
```

如果 `path` 不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### relative()

语法：

```js
path.relative(from, to);
```

* `from`：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)
* `to`：：[string](https://web.nodejs.cn/en-US/docs/Web/JavaScript/Data_structures#String_type)

`path.relative()` 方法根据当前工作目录返回从 `from` 到 `to` 的相对路径。如果 `from` 和 `to` 都解析为相同的路径（在分别调用 `path.resolve()` 之后），则返回零长度字符串。

例如，在 POSIX 上：

```js
path.relative('/data/orandea/test/aaa', '/data/orandea/impl/bbb');
// Returns: '../../impl/bbb' 
```

在 Windows 上：

```js
path.relative('C:\\orandea\\test\\aaa', 'C:\\orandea\\impl\\bbb');
// Returns: '..\\..\\impl\\bbb' 
```

如果 `from` 或 `to` 不是字符串，则抛出 [`TypeError`](https://nodejs.cn/api/errors.html#class-typeerror)。

##### sep

语法：

```js
path.sep
```

返回特定平台的文件分隔符

- Windows 上是 `\`
- POSIX 上是 `/`

例如，在 POSIX 上：

```js
'foo/bar/baz'.split(path.sep);
// Returns: ['foo', 'bar', 'baz'] 拷贝
```

在 Windows 上：

```js
'foo\\bar\\baz'.split(path.sep);
// Returns: ['foo', 'bar', 'baz'] 拷贝
```

在 Windows 上，正斜杠 (`/`) 和反斜杠 (`\`) 都被接受为路径段分隔符；但是，`path` 方法仅添加反斜杠 (`\`)。

##### toNamespacedPath()

语法：

```js
path.toNamespacedPath(path)
```

`path.toNamespacedPath()`方法的作用就是将普通路径转换为这种命名空间路径，从而避免路径长度限制的问题。

在Windows系统中，文件路径的最大长度限制为260个字符（包括`\`和`NUL`终止字符）。当路径超过这个长度时，就可能导致某些操作失败。为了绕过这个限制，Windows引入了命名空间路径的概念，即以`\\?\`或`\\\\?\\`开头的路径。这种路径不受260字符的限制，可以处理更长的路径。

```js
const path = require('path');

let regularPath = 'C:\\Users\\username\\Documents\\VeryLongFolderPath\\evenLongerSubfolder\\file.txt';
let namespacedPath = path.toNamespacedPath(regularPath);

console.log(namespacedPath);
// 输出: \\?\C:\Users\username\Documents\VeryLongFolderPath\evenLongerSubfolder\file.txt
```





















每个都有特有的属性，例如 `eslintConfig`、`babel` 等。 它们是命令特有的，可以在相应的命令/项目文档中找到如何使用它们。