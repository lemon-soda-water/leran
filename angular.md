# angular

### 简介

  Angular 是一个基于 [TypeScript](https://www.typescriptlang.org/) 构建的开发平台。它包括：

- 一个基于组件的框架，用于构建可伸缩的 Web 应用
- 一组完美集成的库，涵盖各种功能，包括路由、表单管理、客户端-服务器通信等
- 一套开发工具，可帮助你开发、构建、测试和更新代码

  借助 Angular，无论单人项目还是企业级应用，你都能获得平台带来的优势。Angular 的设计目标之一就是让更新更容易，因此你可以用最小的成本升级到最新的 Angular 版本。

### 安装angular CLI

  你可以使用 Angular CLI 来创建项目，生成应用和库代码，以及执行各种持续开发任务，比如测试、打包和部署。

  要安装 Angular CLI，请打开终端/控制台窗口，并运行如下命令：

```bash
npm install -g @angular/cli
```

> > 在 Windows 客户端计算机上，默认禁用 PowerShell 脚本的执行。要允许执行 npm 全局二进制文件所需的 PowerShell 脚本，你必须设置以下内容[执行策略](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)
> >
> > > Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

   使用`ng version`或`ng v`

```bash
ng version

ng v
```

  出现了如下数据则表示安装成功。

```
Angular CLI: 14.2.5
Node: 16.13.0
Package Manager: npm 8.19.2
OS: win32 x64
```

#### 创建一个新的angular应用

  运行 CLI 命令`ng new`并提供名称项目名称，如`my-app`，如下所示：

```shell
ng new my-app
```

  `ng new` 命令会提示你提供要把哪些特性包含在初始应用中。按 Enter 或 Return 键可以接受默认值。

  如果使用`ng new` 命令报错，那么可能是本地没有安装TS，需要手动安装TS。

```shell
 npm install -g typescript typings
```

  Angular CLI 中包含一个服务器，方便你在本地构建和提供应用。

  先进入工作空间（也就是项目主文件夹，比如my-app）

```shell
cd my-app
```

  启动本地服务器：`--open`（或者只用 `-o` 缩写）选项会自动打开你的浏览器，并访问 `http://localhost:4200/`。

```shell
ng serve --open
```

### angular概述

  angular包含4个最基础的内容，组件、模板、指令、依赖注入。

#### 组件

  组件是 Angular 应用的主要构造块。每个组件包括如下部分：

- 一个 HTML 模板，用于声明页面要渲染的内容
- 一个用于定义行为的 TypeScript 类
- 一个 CSS 选择器，用于定义组件在模板中的使用方式
- （可选）要应用在模板上的 CSS 样式

  当创建一个组件时，你可以自动创建一个组件，也可以手动创建一个组件。

##### 自动创建（CLI 创建）

  首先得在工作目录中，比如在my-app文件夹下，如果不在，则需要使用下面命令切换目录

```shell
cd my-app;
```

  在工作目录后，使用`ng  generate component <component-name>` 命令来自动创建组件，其中 `<component-name>` 是新组件的名字。

```shell
ng generate component title;
```

  默认情况下，该命令会创建以下内容：

- 一个以该组件命名的文件夹
- 一个组件文件 `<component-name>.component.ts`
- 一个模板文件 `<component-name>.component.html`
- 一个 CSS 文件，`<component-name>.component.css`
- 测试文件 `<component-name>.component.spec.ts`

  其中 `<component-name>` 是组件的名称。

##### 手动创建

  首先进入angular目录

  创建一个新文件 `<component-name>.component.ts`，如`title.component.ts`。

  在文件的顶部，添加下面的 import 语句。

```typescript
import { Component } from '@angular/core';
```

  在 `import` 语句之后，添加一个 `@Component` 装饰器。

```typescript
@Component({
})
```

  为组件选择一个 CSS 选择器。

```typescript
@Component({
  selector: 'app-title',
})
```

  定义组件用以显示信息的 HTML 模板。在大多数情况下，这个模板是一个单独的 HTML 文件。

```typescript
@Component({
  selector: 'app-title',
  templateUrl: './title.component.html',
})
```

  为组件的模板选择样式。在大多数情况下，你可以在单独的文件中定义组件模板的样式。

```typescript
@Component({
  selector: 'app-title',
  templateUrl: './title.component.html',
  styleUrls: ['./title.component.css']
})
```

  添加一个包含该组件代码 `class` 语句。

```typescript
export class TitleComponent implements OnInit {

  constructor() { }

  ngOnInit(): void {
  }

}
```

##### 指定组件css选择器

  每个组件都需要一个 CSS *选择器*。选择器会告诉 Angular：当在模板 HTML 中找到相应的标签时，就把该组件实例化在那里。比如，考虑一个组件 `hello-world.component.ts`，它的选择器定义为 `app-hello-world`。当 `<app-hello-world>` 出现在模板中时，这个选择器就会让 Angular 实例化该组件。

  在 `@Component` 装饰器中添加一个 `selector` 语句来指定组件的选择器。

```typescript
@Component({
  selector: 'app-component-overview',
})
```

##### 定义组件模板

  模板是一段 HTML，它告诉 Angular 如何在应用中渲染组件。可以通过以下两种方式之一为组件定义模板：引用外部文件，或直接写在组件内部。

  要把模板定义为外部文件，就要把 `templateUrl` 添加到 `@Component` 装饰器中。

```typescript
@Component({
  selector: 'app-component-overview',
  templateUrl: './component-overview.component.html',
})
```

  要在组件中定义模板，就要把一个 `template` 属性添加到 `@Component` 中，该属性的内容是要使用的 HTML。

```typescript
content_copy@Component({
  selector: 'app-component-overview',
  template: '<h1>Hello World!</h1>',
})
```

  如果你想让模板跨越多行，可以使用反引号（==`==）（ES6 模板字符串）。比如：

```typescript
content_copy@Component({
  selector: 'app-component-overview',
  template: `
    <h1>Hello World!</h1>
    <p>This template definition spans multiple lines.</p>
  `
})
```

##### 声明组件样式

  有两种方式可以为组件的模板声明样式：引用一个外部文件，或直接写在组件内部。

  要在单独的文件中声明组件的样式，就要把 `styleUrls` 属性添加到 `@Component` 装饰器中。

```typescript
content_copy@Component({
  selector: 'app-component-overview',
  templateUrl: './component-overview.component.html',
  styleUrls: ['./component-overview.component.css']
})
```

  要想在组件内部声明样式，就要把 `styles` 属性添加到 `@Component`，该属性的内容是你要用的样式。

```typescript
content_copy@Component({
  selector: 'app-component-overview',
  template: '<h1>Hello World!</h1>',
  styles: ['h1 { font-weight: normal; }']
})
```

  `styles` 属性接受一个包含 CSS 规则的字符串数组。

##### 组件生命周期

  当 Angular 实例化组件类并渲染组件视图及其子视图时，组件实例的生命周期就开始了。生命周期一直伴随着变更检测，Angular 会检查数据绑定属性何时发生变化，并按需更新视图和组件实例。当 Angular 销毁组件实例并从 DOM 中移除它渲染的模板时，生命周期就结束了。当 Angular 在执行过程中创建、更新和销毁实例时，指令就有了类似的生命周期。

  可以通过实现一个或多个 Angular `core` 库中定义的*生命周期钩子*接口来响应组件或指令生命周期中的事件。这些钩子让你有机会在适当的时候对组件或指令实例进行操作，比如 Angular 创建、更新或销毁这个实例时。

每个接口都有唯一的一个钩子方法，它们的名字是由接口名再加上 `ng` 前缀构成的。比如，`OnInit` 接口的钩子方法叫做 `ngOnInit()`。如果你在组件或指令类中实现了这个方法，Angular 就会在首次检查完组件或指令的输入属性后，紧接着调用它。

```typescript
@Directive({selector: '[appPeekABoo]'})
export class PeekABooDirective implements OnInit {
  constructor(private logger: LoggerService) { }

  // implement OnInit's `ngOnInit` method
  ngOnInit() {
    this.logIt('OnInit');
  }

  logIt(msg: string) {
    this.logger.log(`#${nextId++} ${msg}`);
  }
}
```

##### 组件生命周期顺序

  当你的应用通过调用构造函数来实例化一个组件或指令时，Angular 就会调用那个在该实例生命周期的适当位置实现了的那些钩子方法。

* `ngOnChanges()`

  * 作用：当 Angular 设置或重新设置数据绑定的输入属性时响应。该方法接受当前和上一属性值的 `SimpleChanges` 对象（当父组件给子组件传值时会触发一次，并且传入子组件的值改变时会再次触发）。**注意**：
    这发生的非常频繁，所以你在这里执行的任何操作都会显著影响性能。

  * 触发时机：如果组件绑定过输入属性，那么在 `ngOnInit()` 之前以及所绑定的一个或多个输入属性的值发生变化时都会调用。**注意**：
    如果你的组件没有输入属性，或者你使用它时没有提供任何输入属性，那么框架就不会调用 `ngOnChanges()`。
* `ngOnInit()`

  * 作用：在 Angular 第一次显示数据绑定和设置指令/组件的输入属性之后，初始化指令/组件，一般用于请求数据，不能去操作DOM。
  * 触发时机：在第一轮 `ngOnChanges()` 完成之后调用，只调用**一次**。而且即使没有调用过 `ngOnChanges()`，也仍然会调用 `ngOnInit()`（比如当模板中没有绑定任何输入属性时）。
* `ngDoCheck()`

  * 作用：检测，并在发生 Angular 无法或不愿意自己检测的变化时作出反应（可以做一些我们自定义的一些操作）。
  * 触发时机：紧跟在每次执行变更检测时的 `ngOnChanges()` 和 首次执行变更检测时的 `ngOnInit()` 后调用。
* `ngAfterContentInit()`
  * 作用：当 Angular 把外部内容投影进组件视图或指令所在的视图之后调用（组件渲染完成触发的生命周期函数）。
  * 触发时机：第一次 `ngDoCheck()` 之后调用，只调用一次。
* `ngAfterContentChecked()`

  * 作用：每当 Angular 检查完被投影到组件或指令中的内容之后调用（可以做一些自己的操作）。
  * 触发时机：`ngAfterContentInit()` 和每次 `ngDoCheck()` 之后调用。
* `ngAfterViewInit()`
  * 作用： 当 Angular 初始化完组件视图及其子视图或包含该指令的视图之后调用（视图加载完成，一般可以做DOM操作）。
  * 触发时机：第一次 `ngAfterContentChecked()` 之后调用，只调用一次。
* `ngAfterViewChecked()`
  * 作用： 每当 Angular 做完组件视图和子视图或包含该指令的视图的变更检测之后调用。
  * 触发时机：`ngAfterViewInit()` 和每次 `ngAfterContentChecked()` 之后调用。
* `ngOnDestroy()`
  *  作用：每当 Angular 每次销毁指令/组件之前调用并清扫。在这儿反订阅可观察对象和分离事件处理器，以防内存泄漏。
  * 触发时机：在 Angular 销毁指令或组件之前立即调用。

  当数据改变时，会触发3个check方法。





