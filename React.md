# React

### React

##### 		1. React三大属性

###### 				1. state(状态)

​	在实例中创建state。

```react
import React, { Component } from 'react'

export default class Pather extends Component {
  constructor() {
    this.state = {count: 0}
  }
  render() {
    return (
      <div>
        {/* 通过this.state访问组件的状态 */}
        {this.state.count}
      </div>
    )
  }
}
```

​	简写方式。

```react
import React, { Component } from 'react'

export default class Pather extends Component {
	{/* 简写 */}
	state = {count: 0}

  render() {
    return (
      <div>
        {/* 通过this.state访问组件的状态 */}
        {this.state.count}
      </div>
    )
  }
}
```



###### 		this.setState()

​	通过this.setState()方法改变状态，并更新界面。this.setState()传入需要更新的状态。



###### 		2. props

​	父子组件之间通信使用props通信。

```react
export default class Pather extends Component {
  state = {count: 0}

  render() {
    return (
      <div>
        <A count={count} />
      </div>
    )
  }
}

// A组件
class A extends Component {
  render() {
    return (
      <div>
        我是A组件
        <span>
          {this.props.count}
        </span>
      </div>
    )
  }
}
```

​	父组件向\<A>组件传递count属性，\<A>组件通过this.props接收。如果父组件传递的是a={count}，在\<A>组件中则通过this.props.a接收。

​	对于父组件有多个props需要传递，则可以使用简写方式。

```react
export default class Pather extends Component {
  state = {
    count: 0,
    name: 'tom',
    age: 18,
    a: 123
  }

  render() {
    return (
      <div>
        {/* 简写形式 */}
        <A {...this.state} />
      </div>
    )
  }
}

// A组件
class A extends Component {
  render() {
    {/* 解构赋值 */}
    const {count, name, age, a} = this.props
    
    return (
      <div>
        我是A组件
        <span>
          {count}
          {name}
          {age}
          {a}
        </span>
      </div>
    )
  }
}
```

​	props可以传递任何符合js的数据，如String，Number，Boolean，Array，Object，Function。



###### 		对porps验证

​	需要下载prop-types库。(npm i prop-types 或 yarn add prop-types)

​	通过组件名.propTypes = { 接收的props: PropTypes.规则 }来给props检验。

```react
import React, { Component } from 'react'

export default class A extends Component {
  render() {
    return (
      <div>
        {this.props.count}
      </div>
    )
  }
}

A.propTypes = {
  // count是number类型，且必填
  count: PropTypes.number.isRequired
}
```

​	还可以在组件中使用static。

```react
import React, { Component } from 'react'

export default class A extends Component {
  
  static propTypes = {
    // count是number类型，且必填
    count: PropTypes.number.isRequired
  }
  
  render() {
    return (
      <div>
        {this.props.count}
      </div>
    )
  }
}
```

###### 		约束规则

**1. 类型约束**

  1.   指定类型可以是string、number、bool、array、object、func、symbol

  2.   指定类型还可以是React元素，element

  3.   必填，isRequired。(写在指定类型的后面)，如：count; PropTypes.number.isRequired

  4.   指定特定类型的对象。使用shape()

       Child.propTypes = {

       ​	person: PropTypes.shape({

       ​		name: PropTypes.string.isRequired,

       ​		age: PropTypes.number

       ​	})

       }

       当传递的prop不是{name: xxx, age: xxx}结构，将会报错。

       **2 .默认值**

       通过组件名.defaultProps = { 接收的props: value }设置默认值

```react
A.defaultProps = {
  // count的默认值是10
  count: 10
}

// 也可以使用static
static defaultProps = {
	count: 10
}
```





###### 子组件向父组件通信

​		父组件可以通过props向子组件进行通信，子组件也可以通过props进行通信，当父组件传递的props时Function时，子组件就可以向父组件通信。

```react
import React, { Component } from 'react'

export default class Pather extends Component {

  state = {count: 0}

  changeHandle = () => {
    const {count} = this.state
    this.setState({count:count+1})
  }

  render() {
    const {count} = this.state
    return (
      <div>
        <div>{count}</div>
        <A changeHandle={this.changeHandle} />
      </div>
    )
  }
}

class A extends Component {
  render() {
    return (
      <div>
        <button onClick={this.props.changeHandle}>点击+1</button>
      </div>
    )
  }
}

```

​	点击\<A>组件的按钮，父组件的state改变。



###### 		3. Ref

​	通过Ref可以获得Ref绑定的DOM节点。

###### 		字符串获取

```react
import React, { Component } from 'react'

export default class Pather extends Component {
  changeHandle = () => {
    console.log(this.refs.myRef)
  }

  render() {
    return (
      <div>
        <input ref={this.myRef} onChange={this.changeHandle} />
      </div>
    )
  }
}
```

​	不推荐使用字符串获取，以后的版本会移除。

###### 		回调函数获取

```react
import React, { Component } from 'react'

export default class Pather extends Component {
  changeHandle = () => {
    console.log(this.input)
  }

  render() {
    return (
      <div>
        <input ref={(c) => this.input = c} onChange={this.changeHandle} />
      </div>
    )
  }
}
```

​	通过回调函数的形式获取，组件渲染，函数就被调用，此时函数接收一个参数，该参数就是ref绑定的DOM节点。

​	如果回调函数写在ref上，该回调函数会被调用两次，但这是一个无关紧要的事。

###### 		createRef()

```react
import React, { Component } from 'react'

export default class Pather extends Component {
  
  myRef = createRef()
  
  changeHandle = () => {
    console.log(this.myRef.current)
  }

  render() {
    return (
      <div>
        <input ref={this.myRef} onChange={this.changeHandle} />
      </div>
    )
  }
}
```



##### 	2. 事件绑定

###### 		1. 通过bind()方法改变this指向。

```react
import React, { Component } from 'react'

export default class Pather extends Component {
  
  state = {count: 0}
  
  constructor() {
    this.changeCount = this.changeCount.bind(this)
  }

	changeCount() {
    this.setState({count: this.state.count+1})
  }

  render() {
    return (
      <div>
        <div>{this.state.count}</div>
        <button onClick={this.changeCount}>+1</button>
      </div>
    )
  }
}
```

###### 		2. 箭头函数

```react
import React, { Component } from 'react'

export default class Pather extends Component {
  
  state = {count: 0}
  
	changeCount = () => {
    this.setState({count: this.state.count+1})
  }

  render() {
    return (
      <div>
        <div>{this.state.count}</div>
        <button onClick={this.changeCount}>+1</button>
      </div>
    )
  }
}
```



### React 生命周期







### 	 react-router-dom

​	react-router是React官方出的前端路由插件，对于web应用需要下载react-router-dom插件

> npm i react-router-dom 或 yarn add react-router-dom



#### 	1. react-router-dom内置组件

##### 		1. \<Link>

​	用于跳转路由，react-router-dom会将其渲染为\<a>标签

​	<Link>组件需要包裹在\<BrowerRouter>或\<HashRouter>组件中，且只能包裹在同一个\<BrowerRouter>或\<HashRouter>组件中，如果在\<App>组件外已经包裹，可以忽略。

###### 		1.1 属性

​	1. to (string)

​	接收一个字符串作为跳转路径的参数，点击\<Link>跳转到对应路径

```react
// 引入Link组件
import { Link } from 'react-router-dom'

<Link to="/index">index</Link>
<Link to="/about">about</Link>
```

​	2. to (object)

​	接收一个对象作为跳转路径的参数

##### 		2. \<NavLink>

  可以使用activeClassName改变高亮的类名，原来默认是active。

```react
<NavLink to="/about" className="list" activeClassName="abc" />
```

##### 		3. \<BrowerRouter>

​	将路由模式改为history模式

```react
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import { BrowerRouter } from 'react-router-dom';

ReactDOM.render(
  <BrowerRouter>
    <App />
  </BrowerRouter>,
  document.getElementById('root')
);
```

​	需要在\<App>组件外包裹\<BrowerRouter>组件

##### 		4. \<HashRouter>

​	将路由模式改为hash模式

```react
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import { HashRouter } from 'react-router-dom';

ReactDOM.render(
  <HashRouter>
    <App />
  </HashRouter>,
  document.getElementById('root')
);
```

​	需要在\<App>组件外包裹\<HashRouter>组件

##### 		5. \<Route>

​	用于展示路由匹配对应的组件

```react
import { Route } from 'react-router-dom';
import Index from './pages/Index'

<Link to="/index">index</Link>
<Route path="/index" component={Index} />
```

​	\<Route>和\<Link>组件需要包裹在\<BrowerRouter>或\<HashRouter>组件中，且只能包裹在同一个\<BrowerRouter>或\<HashRouter>组件中，如果在\<App>组件外已经包裹，可以忽略。

##### 		6. \<Switch>

​	将所有的\<route>组件包裹，使\<route>匹配到的对应路径的组件时不再继续向下匹配。

```react
// 没有包裹<Switch>的<Route>组件
import { Route } from 'react-router-dom';
import Index from './pages/Index'
import About from './pages/About'

<Link to="/index">index</Link>
<Route path="/index" component={Index} />
<Route path="/index" component={About} />
```

​	当route匹配到第一个路径为index时，渲染Index组件，并继续向下匹配。遇到第二个路径为index时，渲染About组件，页面会将两个组件同时渲染到‘/index’的页面。这样的写法可以渲染但不规范，不是一个正常的代码。

```react
// 包裹<Switch>的<Route>组件
import { Route, Switch } from 'react-router-dom';
import Index from './pages/Index'
import About from './pages/About'

<Link to="/index">index</Link>
<Switch>
  <Route path="/index" component={Index} />
	<Route path="/index" component={About} />
</Switch>
```

​	当route组件包裹Switch组件时，匹配到第一个路径为index时，渲染对应组件，并结束不向下继续匹配。此时‘/index’页面只有Index组件，没有About组件



##### 	7. \<Redirect>

​	当\<route>组件没有匹配到对应路径时，\<redirect>会将页面重定向到所指定的页面。

​	<redirect>组件写在所有\<route>组件的下方

```react
import { Route, Link, Switch, Redirect } from 'react-router-dom';
import Index from './pages/Index'

<Link to="/index">index</Link>
<Switch>
  <Route path="/index" component={Index} />
	<Redirect to="/about" />
</Switch>
```

​	上面代码表示，route组件没有匹配到对应路径时，重定向到‘/about’页面



##### 	8. widthRouter方法

​	可以让一般组件的props含有history属性和方法

```react
import React, {Component} from 'react'
import { widthRouter } from 'react-router-dom';

class Header extends Component {
  render(){
    return xxxx
  }
}

export default widthRouter(Header)
```

​	上面的代码是加工Header组件，使其props带有history属性和方法



#### 		2. router传参

##### 			1. params 参数

```react
import { Route, Link } from 'react-router-dom';
import Index from './pages/Index'

<Link to="/index/tom/18">index</Link>
<Route path="/index/:name/:id" component={Index} />
  
// 在index组件中通过this.props.match.params获取
// 获取的是一个对象，为{name: 'tom', id: 18}
```

​	想要通过params传参，需要在\<Link>的to属性中传递，‘/index/tom/18’路径中，‘/index’为传递参数路径，tom、18为参数。

​	通过\<Router>中path属性所匹配接收，‘/index/:name/:id’所匹配的路径中，‘/index’为所匹配页面，name和id为所要接收参数



##### 			2. search 参数

```react
import { Route, Link } from 'react-router-dom';
import Index from './pages/Index'

const obj = {
  id: '01',
  title: '消息1'
}

// 加上export default是为了不让下面代码报红
export default 
<Link to={`/index/?id=${obj.id}&title=${obj.title}`}>index</Link>
<Route path="/index" component={Index} />

// 在index组件中通过this.props.location.search获取
// 获取的是一个字符串，为'?id=01&title=消息1'
```

​	通过search传参，\<Link>组件的to属性需要通过‘key=value&key2=value2’形式传参，由于jsx语法中需要js的模板字符串语法，需要给to添加{}，最后上面\<Link>生成<Link to=‘/index/?id=01&title=消息1’>index\</Link>

​	接收参数，不需要通过\<Route>的path属性匹配接收，在\<Route>组件所匹配的index组件中通过this.props.location.search接收，但接收值为字符串。

​	可以使用react脚手架内置一个库，将search参数转换为对象。（querystring）

```react
import qs from 'querystring'

// 在接收search的index组件中
const {search} = this.props.location
const {id, title} = qs.parse(search.slice(1))
// 此时id为'01', title为'消息1'
```

​	qs有两个内置方法，qs.parse()和qs.stringify()。

​	stringify()将一个{key: value, key2: value2}对象转换成‘key=value&key2=value2’的字符串

​	parse()将一个‘key=value&key2=value2’字符串转换成{key: value, key2: value2}对象

​	‘key=value&key2=value2’字符串被称为urlencoded编码字符串



##### 			3. state参数

```react
import { Route, Link } from 'react-router-dom';
import Index from './pages/Index'

<Link to={{pathname:'/index', state: {id: '01', title: '消息1'}}}>index</Link>
<Route path="/index" component={Index} />
// 在index组件中通过this.props.location.state接收
```

​	使用state传递参数，\<Link>的to属性是一个对象，该对象包含state属性，state值为对象。\<Route>组件不需要接收，通过匹配的index组件接收。



#### 		3. 声明式路由跳转模式

​	默认开启push模式（压栈），在\<Link>中使用replace属性开启replace模式

```react
<Link replace={true}></Link>
// 简写形式
<Link replace ></Link>
```

​		

#### 		4. 编程式跳转

​	通过调用historyApi实现跳转，编程式导航只有在路由组件中才会有history属性和方法

##### 						1. push模式跳转

###### 							1. params 参数

```react
this.props.history.push(`/index/${id}/${title}`)
```

###### 							2. search 参数

```react
this.props.history.push(`/index/?id=${id}&title=${title}`)
```

###### 							3. state 参数

```react
this.props.history.push(`/index`, {id,title})
```

##### 						2. replace模式跳转

###### 							1. params 参数

```react
this.props.history.replace(`/index/${id}/${title}`)
```

###### 							2. search 参数

```react
this.props.history.replace(`/index/?id=${id}&title=${title}`)
```

###### 							3. state 参数

```react
this.props.history.replace(`/index`, {id,title})
```



### 	redux

​	用于集中式状态管理

##### 		1. 使用

​	下载redux插件(yarn add redux 或 npm i redux)在src目录下新建redux文件夹，该文件夹下在新建4个js文件

###### 			1.1 constant.js文件

​	用于生成常量，防止书写字符串错误。

```react
export const INCREMENT = 'increment'
export const DECREMENT = 'decrement'
```



###### 			1.2 action.js文件

​	action.js文件用于产生action对象，生成的action对象，包含type和data属性。对于异步的action返回的是一个函数。

```react
import {INCREMENT, DECREMENT} from './constant'

export const add = data => ({type: INCREMENT, data})
export const sub = data => ({type: DECREMENT, data})
export const async = (data, time) => {
  return (dispatch) => {
    setTimeout(() => {
      dispatch(add(data))
    }, time)
  }
}
```

​	对于异步任务，需要下载另一个插件，‘redux-thunk’。对于返回的函数redux在调用时会传入一个dispatch方法。异步任务也不是必须的，可以在自己的组件里定义，在触发add()方法实现更新



###### 			1.3 store.js 文件

​	该文件用于将action对象给对应的reducer进行处理

```react
import {createStore, applyMiddleware} from 'redux'
import xxxReducer from './xxx_Reducer'
import thunk from 'redux-thunk'

export default createStore(xxxReducer, applyMiddleware(thunk))
```

​	createStore()方法用于创建store对象，thunk用于帮助store处理异步任务，异步任务还需要applyMiddleware()方法传入thunk。

​	

###### 			1.4 xxx_reducer.js文件

​	用于加工处理action对象或初始化状态。

​	redux的reducer函数必须是个纯函数

```react
const initState = xxxx;

export default function (preState=initState, action) {
  const {type, data} = action
  switch (type) {
    case 'increment':
    return  preState + data
    case 'decrement':
    return  preState - data
    default:
    return preState
  }
}
```

​	初始化状态时，默认preState为undefined，上面代码采用es6解构赋值和参数默认值，当初始化状态时，会将参数默认值initState返回。如果不是初始化状态，preState会接收之前reducer保存的状态，执行对应代码并返回处理之后的状态。

###### 组件中使用

​	在某个组件中，如何获取状态？

​	通过引入store.js文件下的store对象，通过store下的getState()获取

```react
import store from './store.js'

store.getState()
// 刚开始为初始化状态，返回的是initState
```

​	组件中如何通知reducer更新状态?

​	通过store对象下的dispatch()方法通知reducer更新状态，更新状态需要传入action对象，这里由于简写，没有引入action.js文件下的方法创建action对象。

```react
import store from './store.js'
import {add, sub} from './actions.js'

// 第一种
store.dispatch({type, data})

// 第二种
store.dispatch(add(1))
```

​	reducer状态更新了，页面没有更新，如何更新页面

​	第一种方法

​	通过store对象下的subscribe()方法，监听reducer状态改变，触发this.setState()方法，触发组件render()方法。

```react
store.subscribe(() => {
  this.setState({})
})
```

​	第二种方法

```react
store.subscribe(() => {
  ReactDOM.render(<App/>, document.querySelector('#root'))
})
```

​	在src文件夹下的index.js文件中引入store对象，当reducer状态发生改变时，重新调用ReactDOM.render()方法，渲染整个App组件，由于有diff算法，不至于重新渲染整个App组件。

### redux API

#### createStore()

  创建一个包含程序完整 state 树的 Redux [store](https://cn.redux.js.org/api/store) 。 应用中应有且仅有一个 store。

**参数：**

* `reducer` *(Function)*: 接收两个参数，分别是当前的 state 树和要处理的 [action](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#action)，返回新的 [state 树](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#state)。
* [`preloadedState`] *(any)*: 初始时的 state。你可以决定是否把服务端传来的 state 水合（hydrate）后传给它，或者从之前保存的用户会话中恢复一个传给它。如果你使用 [`combineReducers`](https://cn.redux.js.org/api/combinereducers) 创建 `reducer`，它必须是一个普通对象，与传入的 keys 保持同样的结构。否则，你可以自由传入任何 `reducer` 可理解的内容。
* `enhancer` *(Function)*: Store enhancer。你可以选择指定它以使用第三方功能，如middleware、时间旅行、持久化来增强 store。Redux 中唯一内置的 store enhander 是 [`applyMiddleware()`](https://cn.redux.js.org/api/applymiddleware)。

**返回值：**

* ([*`Store`*](https://cn.redux.js.org/api/store)): 保存了应用程序所有 state 的对象。改变 state 的惟一方法是 [dispatch action](https://cn.redux.js.org/api/store#dispatchaction)。你也可以 [subscribe](https://cn.redux.js.org/api/store#subscribelistener) state 的变化，然后更新 UI。

**注意：**

- 应用中不要创建多个 store！相反，使用 [`combineReducers`](https://cn.redux.js.org/api/combinereducers) 来把多个 reducer 创建成一个根 reducer。
- Redux state 通常是普通 JS 对象或者数组。
- 如果 state 是普通对象，永远不要修改它！不可变更新需要复制每个级别的数据，通常使用对象扩展运算符（`return { ...state, ...newData }`）。

#### store

  Store 就是用来维持应用所有的 [state 树](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#state) 的一个对象。 改变 store 内 state 的惟一途径是对它 dispatch 一个 [action](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#action)。

  Store 不是类。它只是有几个方法的对象。 要创建它，只需要把根部的 [reducing 函数](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#reducer) 传递给 [`createStore`](https://cn.redux.js.org/api/createstore)。

##### getState()

  返回应用当前的 state 树。 它与 store 的最后一个 reducer 返回值相同。

##### dispatch(action)

  dispatch 一个 action 对象。这是触发 state 变化的惟一途径。

  将使用当前 [`getState()`](https://cn.redux.js.org/api/store#getstate) 的结果和传入的 `action` 以同步方式的调用 store 的 reducer 函数。它的返回值会被作为下一个 state。从现在开始，这就成为了 [`getState()`](https://cn.redux.js.org/api/store#getstate) 的返回值，同时变化监听器(change listener)会被触发。

#### subscribe(listener)

  添加一个变化监听器。每当 dispatch action 的时候就会执行，state 树中的一部分可能已经变化。你可以在回调函数里调用 [`getState()`](https://cn.redux.js.org/api/store#getstate) 来拿到当前 state。

#### combineReducers(reducers)

  随着应用变得越来越复杂，可以考虑将 [reducer 函数](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#reducer) 拆分成多个单独的函数，拆分后的每个函数负责独立管理 [state](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#state) 的一部分。

  `combineReducers` 辅助函数的作用是，把一个由多个不同 reducer 函数作为 value 的 object，合并成一个最终的 reducer 函数，然后就可以对这个 reducer 调用 [`createStore`](https://cn.redux.js.org/api/createstore) 方法。

  合并后的 reducer 可以调用各个子 reducer，并把它们返回的结果合并成一个 state 对象。 **由 `combineReducers()` 返回的 state 对象，会将传入的每个 reducer 返回的 state 按其传递给 `combineReducers()` 时对应的 key 进行命名**。

```js
import {createStore, applyMiddleware, combineReducers} from 'redux'

import conutReducer from './reducers/count'
import personReducer from './reducers/person'
import thunk from 'redux-thunk'

// 合并reducer，此时redux的整个状态是一个对象
const allReducer = combineReducers({
  count: conutReducer,
  person: personReducer
})

export default createStore(allReducer, applyMiddleware(thunk))
```

  经过`combineReducers()`合成的`reducer`，传入createStore()作为参数，返回的state树是一个对象，如上面的state树（通过`store.getState()`方法）

```javascript
// store.getState()
{
  count: 0,
  person: {name: 'tom', age: 18}
}
```



### 	react-redux

​	redux插件是第三方用于集中式状态管理插件，react-redux是react官方的集中式状态管理插件与redux一起使用。

##### 		1. 使用

​	下载react-redux插件。创建容器组件，包裹UI组件。

​	创建containers文件夹，管理容器组件。

​	在containers文件下的，新建一个需要状态管理的UI组件的容器组件，如需要状态管理的是Count组件，则在containers文件下，创建同名的Count容器组件

```react
// 在Count容器组件文件夹，引入Count组件
import CountUI from '../../components/Count'
//在Count容器组件文件夹下，引入react-redux插件，创建Count容器组件
import {connect} from 'react-redux'

// 与CountUI组件建立关系，并暴露Count容器组件
export default connect()(CountUI)
```

​	在需要CountUI组件的地方，将CountUI组件替换为Count容器组件。并传递store对象

```react
import Count from './containers/Count'
import store from './redux/store'

<Count store={store} />
```

##### 		2. 向UI组件传递状态和方法

​	在containers文件下的，connect()方法接收两个参数都为函数，参数一函数return值将作为状态传递给UI组件，参数二函数的返回值作为操作状态的方法传递给UI组件。

```react
// 在Count容器组件文件夹，引入Count组件
import CountUI from '../../components/Count'
//在Count容器组件文件夹下，引入react-redux插件，创建Count容器组件
import {connect} from 'react-redux'

// 函数返回的对象key作为传递给UI组件的props中的key，value作为props的value
// 函数调用时接收到store.getState()方法返回的state状态
const mapStateToProps = (state) => ({count: state})

// 函数返回的对象key作为传递给UI组件的props中的key，value作为props的value
// 函数调用时接收到store.dispatch()方法
const mapDispatchToProps = dispatch => (
  {
    //这里应该引入action.js文件下的方法，生成action对象（{type: 'increment', data: num}）
    add:num => dispatch({type: 'increment', data: num})
  }
)

// 与CountUI组件建立关系，并暴露Count容器组件
export default connect(mapStateToProps, mapDispatchToProps)(CountUI)

// 优化简写
export default connect(
  (state) => ({count: state}),
  dispatch => ({
    //这里应该引入action.js文件下的方法，生成action对象（{type: 'increment', data: num}）
    add:num => dispatch({type: 'increment', data: num})
  })
)(CountUI)
//api优化
export default connect(
  state => {count: state},
  // 返回的不是function， 而是对象。
  {
    //add是一个方法,将action.js文件夹下的add方法导入，返回一个action对象，如果返回值为action对象，
    //react-redux会自动分发action对象(也就是自动调用dispatch(add))
    add
  }
)(CountUI)

```

​	在Count组件中，通过this.props获取。

```react
// 在Count组件中
// 获取状态
this.props.count

// 获取修改状态方法
this.props.add(value)
```

​		

##### 		3. 优化

​	1. api优化

```react
//api优化
export default connect(
  state => {count: state},
  // 返回的不是function， 而是对象。
  {
    //add是一个方法,将action.js文件夹下的add方法导入，返回一个action对象，如果返回值为action对象，
    //react-redux会自动分发action对象(也就是自动调用dispatch(add))
    add
  }
)(CountUI)
```

​	2. 不需要store.subscribe()方法监听，react-redux自动监听

​	3. 整体将store对象传给所有的容器组件

```react
// 在index.js文件下
import {Provider} from 'react-redux'
import store from './redux/store'

ReactDOM.render(
	<Provider store={store}>
  	<App />
  </Provider>
)
// 不用再给容器组件一个个传递store对象
```

		4. 将CountUI组件定义在containers中的Count容器组件，在export default Count容器组件



### 	多个组件共享redux

      		1. 为每个共享redux的组件创建action.js文件和reducer.js文件，配置常量。(将所有的action.js和reducers.js放入一个文件夹下)
        2. 在store.js文件中引入combineReducers()方法
           3. 将所有的reducers.js文件通过combineReducers()合并，并保存到store中。

```react
import {createStore, applyMiddleware, combineReducers} from 'redux'

import conutReducer from './reducers/count'
import personReducer from './reducers/person'
import thunk from 'redux-thunk'

// 合并reducer，此时redux的整个状态是一个对象
const allReducer = combineReducers({
  count: conutReducer,
  person: personReducer
})

export default createStore(allReducer, applyMiddleware(thunk))
```

### 多个reducer和react-redux

  假设有两个reducer。

* `todoReducer`

```js
export default function todoReducer(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([action.text])
    default:
      return state
  }
}
```

* `countReducer`

```js
export default function countReducer(state = 0, action) {
  switch (action.type) {
    case 'INCREMENT':
      return state + 1
    case 'DECREMENT':
      return state - 1
    default:
      return state
  }
}
```

  使用`combineReducers`合并两个reducer

```js
import { createStore } from 'redux'
import { combineReducers } from 'redux'
import todosReducer from './todos'
import countReducer from './counter'

const allReducer = combineReducers({
  todos: todosReducer,
  count: countReducer
})

const store = createStore(allReducer)

export default store
```

  在`Count`组件使用

```jsx
import {store} from './store.ts'
import {add, sub} from './actions'
import {connect} from 'react-redux'

function CountUI(props: any) {
  console.log(props);
  /**
   *  props的内容为： 
   * {
   *  state: {
   *    count: 0,
   *    todo: []
   *  },
   *  add: fn(),
   *  sub: fn()
   * }
   * 
   */
  
  const AddHandle = () => {
    props.add(1)
  }
  const SubHandle = () => {
    props.sub(1)
  }

  const clickHandle = () => {
    console.log(store.getState());
  }

  return <>
    <div>{ props.state.count }</div>
  
    <button onClick={AddHandle}>+</button>
    <button onClick={SubHandle}>-</button>

    <button onClick={clickHandle}>点击</button>
  </>
}

export default connect(
  (state) => ({state: state}),
  {
    add,
    sub
  }
  )(CountUI)
```

  这里的`props`中属性是`connect()`中返回的对象，一个是`state`，一个是`dispatch`。

  state包括了整个state树的状态，不仅仅是count，还有todos。那么如何通过`state`访问count或者todos？通过：

```js
const allReducer = combineReducers({
  todos: todosReducer,
  count: countReducer
})
```

  如上面的`countReducer`对应的key是`count`，那么访问`countReducer`的初始值就得使用`state.count`。

### 	使用redux-devtools

​	redux-devtools是浏览器扩展插件，当项目使用redux插件时，需要额外下载redux-devtools-extension，这样浏览器插件redux-devtools才能使用。

​	通过yarn add redux-devtools-extension安装。

​	在store.js文件中引入redux-devtools-extension。

```react
import {composeWithDevTools} from 'redux-devtools-extension'

export default createStore(allReducer, composeWithDevTools(applyMiddleware(thunk)))
// 如果没有用到异步任务
export default createStore(allReducer, composeWithDevTools())
```



### 	Hooks

##### 		1. state hook

​	使用React.useState()方法创建state，useState()接收一个初始化状态作为参数，并返回一个数组，数组第一个为你所传递的参数的状态，第二个为操作状态的方法

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
	const [count, setCount] = React.useState(0)
  
  function add () {
    setCount(count+1)
  }
  
  return (
  	<div>
      <h2>当前求和为{count}</h2>
      <button onClick={add}>+1</button>
    </div>
  )
}
```

​	点击按钮时，通过setCount()更新状态

​	setCount()方法可以传入一个函数。

```react
setCount(count => count + 1)
```

​	当setCount()接收一个函数时，会接收一个参数，该参数为状态改变之前的值。



##### 	2. effect hook

​	函数组件一般没有生命周期钩子，通过React.useEffect()方法实现生命周期钩子。该方法接收2个参数。

​	参数1为函数，在特定时期调用。

​	当参数2不传时，所有的状态发生改变时，都会触发参数1函数，当参数2为[]时，只有初始化状态时才会调用。当参数2是一个带内容的[]时，数组里面的状态发生改变和初始化状态时，参数一会被调用。

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
  const [count, setCount] = React.useState(0)
  
  function add () {
    setCount(count+1)
  }
  
  React.useEffect(() => {
    console.log('被调用')
  }, [count])
  
  return (
  	<div>
      <h2>当前求和为{count}</h2>
      <button onCLick={add}>+1</button>
    </div>
  )
}
```

​	参数一函数调用时返回一个函数，返回的函数将作为componentWillUnmount()钩子使用，可在该生命周期钩子清除定时器。



##### 	3. ref hook

​	使用React.useRef()获取节点。

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
  const [value, setValue] = React.useState('')
  const myRef = React.useRef()
  function changeHandle () {
    setValue(value = myRef.value)
  }
  
  return (
  	<div>
      <input ref={myRef} onChange={changeHandle}/>
      <span>{value}</span>
    </div>
  )
}
```



##### 	4. context hook

​	使用useContext()方法。

```react

```





### 	Fragment标签

​	根标签不在需要\<div>作为根标签，嵌套多级。当然空标签也可以



### 	Context

​	用于父组件与后代组件通信。

##### 		1. 创建context

```react
const myContext = React.createContext()

// 在父组件中使用<MyContext.Provider></MyContent.Provider>包裹子组件
<MyContext.Provider value={xxx}>
  <child></child>
</MyContext.Provider>
```

​	在父组件中使用<MyContext.Provider></MyContent.Provider>包裹子组件，子组件以及子组件中的子组件都可以接收到父组件传递的value。value属性是不能更改的。

##### 		2. 接收value

​	在子组件及其后代组件如果需要使用父组件传递的value，需要在组件中定义static contextType属性。

```react
// Child组件

class Child extends React.Component {
  static contextType = myContext

	render() {
    (
    	<div>
      	{this.context}
      </div>
    )
  }
}
```

​	使用value，需要this.context。

##### 		3. 子组件是函数组件

​	当子组件是函数组件时，没有static属性，则需要使用<MyContext.Consumer></MyContext.Consumer>接收。

​	<MyContext.Consumer></MyContext.Consumer>里面是一个函数，函数回收到一个value参数，也就是祖组件通过<MyContext.Provider value={xxx}>传递的xxx。

```react
function Child () {
  return (
  	<div>
    	<MyContext.Consumer>
      	{
          value => {
            return value
          }
        }
      </MyContext.Consumer>
    </div>
  )
}
```



### 	pureComponent

​	当组件中状态发生改变时，调用setState()更新界面，组件的render()方法会被调用，其子组件的render()也会被调用。当setState()传递一个空对象时（setState({})），即使状态没有改变，render()也会被调用，子组件的render()也会被调用。通过shouldComponentUpdate()生命周期钩子函数控制render()是否调用。

​	使用PureComponent类可以自动判断。

```react
// 使用PureComponent
export default class Parent extends PureComponent {
  render(xxx)
}
// 原先写法
export default class Parent extends Component {
  render(xxx)
}
```

​	使用PureComponent类继承时，调用组件的setState()方法，传递的对象(状态)与之前的对象(状态)引用的是同一个地址，PureComponent会认为没有改变状态。

```react
export default class Parent extends PureComponent {
  
  state = {carName: '奥迪'}

	changeName = () => {
    const obj = this.state
    obj.carName = '宝马'
    this.setState(obj)
  }
  
  render() {
  	return (
    	<div>
  			<h2>车的名字：{this.state.carName}</h2>
        <button onClick={changeName}>改变车的名字</button>
  		</div>
    )
  }
}
```

​	由于obj与this.state引用的是同一个对象，所以PureComponent认为没有改变状态。



### 	children prop和render prop

​	当嵌套组件使用标签嵌套时，被嵌套的组件或标签不显示。

```react
<A>
	<B />
</A>

<A>
	Hello React!
</A>
```

​		当像渲染A组件时，\<B>组件和Hello React!是不会出现在页面。只有在\<A>组件中使用，才会渲染。如

```react
// A组件
import React, { Component } from 'react'

export default class A extends Component {
  render() {
    return (
      <div>
        我是A组件
        <B />
        Hello React!
      </div>
    )
  }
}
```

​	可以在使用children prop，实现组件和标签的嵌套。

```react
import React, { Component } from 'react'

export default class App extends Component {
  render() {
    return (
      <div>
        <A>
          <B />
          <h2>C组件</h2>
        </A>
      </div>
    )
  }
}


class A extends Component {
  render() {
    console.log(this.props);
    return (
      <div>
        我是A组件
        {this.props.children}
      </div>
    )
  }
}

class B extends Component {
  render() {
    return (
      <div>
        我是B组件
      </div>
    )
  }
}
```

​	上面代码中，在\<A>组件中使用this.props.children，此时可以获取\<App>组件中\<A>标签的组件和html标签。当\<A>标签中有多个标签或组件，this.props.children为数组。App组件可向B组件传递prop

```react
// 在App组件中，且<A>组件使用this.props.children接收
<A>
  <B />
  <h2>C组件</h2>
</A>

// 上面等同于下面

//在<A>组件的render()方法中
<B />
<h2>C组件</h2>
```

​	当然也可以使用render属性。如

```react
import React, { Component } from 'react'

export default class Pather extends Component {
  state = {a: 1}
  render() {
    return (
      <div>
        <A render={(name) => <B a={this.state.a} name={name}/>} />
      </div>
    )
  }
}

class A extends Component {
  state = {name: 'tom'}
  render() {
    return (
      <div>
        我是A组件
        {this.props.render(this.state.name)}
      </div>
    )
  }
}

class B extends Component {
  render() {
    console.log(this.props);
    return (
      <div>
        我是B组件
      </div>
    )
  }
}
```

​	在\<A>组件中使用render prop传递一个函数，在\<A>组件中调用，当函数调用时返回\<B>组件，并且可以在\<A>组件中调用函数时传递参数。\<App>组件也可以直接向\<B>组件传递prop。

### 错误边界

 当子组件出现错误时，可以使用这个函数获取错误信息，开发环境使用不了错误边界

```react
class A extends Component {
  state = {hasError: ''}
  static getDerivedStateFromError (error) {
    return {
      hasError: error
    }
  }
  render() {
    return (
    	<div>
        this.state.hasError ? <h2>当前网络不佳</h2> : <Child />
      </div>
    )
  }
}
```

  comonentDidCatch函数，当组件渲染错误时，会调用这个生命周期，一般可以统计错误次数。





# React 18

### Hooks

#### 		1. state hook

​	使用React.useState()方法创建state，useState()接收一个初始化状态作为参数，并返回一个数组，数组第一个为你所传递的参数的状态，第二个为操作状态的方法

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
	const [count, setCount] = React.useState(0)
  
  function add () {
    setCount(count+1)
  }
  
  return (
  	<div>
      <h2>当前求和为{count}</h2>
      <button onClick={add}>+1</button>
    </div>
  )
}
```

​	点击按钮时，通过setCount()更新状态

​	setCount()方法可以传入一个函数。

```react
setCount(count => count + 1)
```

​	当setCount()接收一个函数时，会接收一个参数，该参数为状态改变之前的值。

​    假设使用`useState()`方法保存的数据是一个对象，但是需要更新的值只是该对象的某一个值，可以直接修改对象或者是像`setState()`方法传递一个函数。如：

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
	const [counter, setCount] = React.useState({
    count: 0,
    id: 1,
    name: "计数器"
  })
  
  function add () {
    setCount({...counter, count: counter.count + 1})
  }
  
  return (
  	<div>
      <h2>当前求和为{counter.count}</h2>
      <button onClick={add}>+1</button>
    </div>
  )
}
```

  函数方式：

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
	const [counter, setCount] = React.useState({
    count: 0,
    id: 1,
    name: "计数器"
  })
  
  function add () {
    setCount((prevState) => {
      return {...prevState, count: prevState.count + 1}
    })
  }
  
  return (
  	<div>
      <h2>当前求和为{counter.count}</h2>
      <button onClick={add}>+1</button>
    </div>
  )
}
```

##### 惰性state

  `useState()`方法的参数只会在组件的初始渲染中起作用，后续渲染时会被忽略。如果初始 state 需要通过复杂计算获得，则可以传入一个函数，在函数中计算并返回初始的 state，此函数只在初始渲染时被调用：

```react
const [state, setState] = useState(() => {
  // someExpensiveComputation() 函数是自定义函数
  const initialState = someExpensiveComputation(props);
  return initialState;
});
```

  惰性state的作用就是不再需要去重复计算一些复杂的初始值，当组件更新时，如果计算初始值的函数在组件内部，那么该函数在组件每次更新时都会调用一次。使用惰性state就不会在组件更新时调用该函数。

##### 跳过 state 更新

  如果你`useState()`方法返回的`setState()`方法去更新 state 。 更新的 state 与当前的 state 相同时，React 将跳过子组件的渲染并且不会触发 effect 的执行。（React 使用 [`Object.is` 比较算法](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is#Description) 来比较 state。）

  需要注意的是，React 可能仍需要在跳过渲染前渲染该组件。不过由于 React 不会对组件树的“深层”节点进行不必要的渲染，所以大可不必担心。如果你在渲染期间执行了高开销的计算，则可以使用 `useMemo` 来进行优化。

##### 批量处理

  当多次使用同一个`setState()`方法，一般情况下，最后一个`setState()`方法将会覆盖前面的`setState()`方法。如：

```react
function Counter() {
  const [count, setCount] = useState(0);

  function add() {
    setCount(count + 1)
    setCount(count + 1)
    setCount(count + 1)
  }

  return <Fragment>
    <div>{ count }</div>

    <button onClick={add} >+1</button>
  </Fragment>
}
```

  在上面的代码中，即使调用三次`setState()`方法，但每次点击按钮还是加一，这是因为 `state hook` 进行批量处理，以提高 `react` 性能。

  你可以使用`flushSync()`方法，包裹`setState()`方法，那么该方法就不会进行批量处理

```react
flushSync(callback)
```

  强制 React 同步刷新提供的回调函数中的任何更新。这确保了 DOM 会被立即更新。

```react
import {flushSync} from 'react-dom';
// Force this state update to be synchronous.
flushSync(() => {
  setCount(count + 1);
});
// By this point, DOM is updated.
```

> > `flushSync` 会对性能产生很大影响。尽量少用。
> >
> > `flushSync` 可能会迫使悬而未决的 Suspense 边界显示其 `fallback` 的状态。
> >
> > `flushSync` 也可以运行待定副作用，并在返回之前同步应用它们所包含的任何更新。
> >
> > 当需要刷新内部的更新时，`flushSync` 也可以在回调外部刷新更新。例如，如果有来自点击的未决更新。React 可能会在刷新回调之前刷新这些更新。

#### 	2. effect hook

​	函数组件一般没有生命周期钩子，通过React.useEffect()方法实现生命周期钩子。该方法接收2个参数。

​    赋值给 `useEffect` 的函数会在组件渲染到屏幕之后执行。组件挂载后，state的状态改变，创建新的元素并创建新的 React 组件树，经过diff算法比较，找到两颗组件树的差异，触发DOM改变，浏览器渲染屏幕，`useEffect()`调用。

   ` useEffect()`方法是一个异步操作，所以并不会阻止屏幕渲染。

​	参数1为函数，在特定时期调用。

​	当参数2不传时，所有的状态发生改变时，都会触发参数1函数，当参数2为[]时，只有初始化状态时才会调用。当参数2是一个带内容的[]时，数组里面的状态发生改变和初始化状态时，参数一会被调用。

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
  const [count, setCount] = React.useState(0)
  
  function add () {
    setCount(count+1)
  }
  
  React.useEffect(() => {
    console.log('被调用')
  }, [count])
  
  return (
  	<div>
      <h2>当前求和为{count}</h2>
      <button onCLick={add}>+1</button>
    </div>
  )
}
```

​	参数一函数调用时返回一个函数，返回的函数将作为componentWillUnmount()钩子使用，可在该生命周期钩子清除定时器。



#### 	3. ref hook

​	使用React.useRef()获取节点。

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
  const [value, setValue] = React.useState('')
  const myRef = React.useRef()
  function changeHandle () {
    setValue(value = myRef.current.value)
  }
  
  return (
  	<div>
      <input ref={myRef} onChange={changeHandle}/>
      <span>{value}</span>
    </div>
  )
}
```

​    调用`useRef()`方法时，如果传递参数，那么初始返回的 ref 对象是参数值。

    使用`useRef()`方法可以获取到 class 定义的组件的实例。

##### 获取dom数组

  如果想获取dom节点，但是dom节点有多个，那么就需要使用`useRef([])`方法时传入参数为数组，并且在获取dom的节点处使用函数进行捕获

```react
import React from 'react'
// Demo为函数定义的组件
function Demo () {
  const refs = React.useRef([])
  function clickHandle () {
    for(const ref of refs.current) {
      console.log(ref)
		}
  }
  
  return (
  	<div>
      <p ref={(ref) => refs.current.push(ref)}>1</p>
      <p ref={(ref) => refs.current.push(ref)}>2</p>
      <p ref={(ref) => refs.current.push(ref)}>3</p>
      <p ref={(ref) => refs.current.push(ref)}>4</p>
      
  		<button onClick={clickHandle}>点击</button>
    </div>
  )
}
```

##### 保存变量

  用useRef来保存变量，注意：useRef 每次都会返回相同的引用

  每次修改state时，组件都会重新渲染，重新渲染的组件拥有独立的props和state。

```react
import React, { useState, useRef, use } from 'react';

export default function Demo() {
  const [count, setCount] = useState(0);
  
  const countUseRef = useRef(count)
  const countCreateRef = createRef(count)

  const handleClick = () => {
    setLike(like + 1);
  };

  const getLikeValue = () => {
    setTimeout(() => {
      alert(`countCreateRef: ${countCreateRef}，countUseRef：${countUseRef}`);
    }, 2000);
  };

  return (
    <div>
      <div>{count}</div>
      <button onClick={handleClick}>+</button>
      <button onClick={getLikeValue}>获得count值</button>
    </div>
  );
}
```

  当我们点击按钮修改count值时，页面发生变化，多次点击`+`按钮，页面count显示为6，然后点击`获得count值`按钮，2秒后触发alert方法。此时，再次点击`+`按钮，count值增加，页面重新渲染，count值为10，当alert方法触发时`countUseRef`和`countCreateRef`分别是多少？

  `countUseRef`为10，`countCreateRef`为6。

  count值发生改变，组件重新渲染，此时会生成新的state和props，当点击`获得count值`按钮时，获取的是当前组件状态的state，所以`countCreateRef`值为6。而useRef或获取最新state。

  `useRef()`返回的对象的`current`属性更改时，并不会触发更新

#### 	4. context hook

    Context 设计目的是为了共享那些对于一个组件树而言是“全局”的数据，例如当前认证的用户、主题或首选语言。`useContext()`方法接收一个 context 对象（`React.createContext` 的返回值）并返回该 context 的当前值。当前的 context 值由上层组件中距离当前组件最近的 `<MyContext.Provider>` 的 `value` prop 决定。

​    当组件上层最近的 `<MyContext.Provider>` 更新时，该 Hook 会触发重渲染，并使用最新传递给 `MyContext` provider 的 context `value` 值。即使祖先使用 [`React.memo`](https://react.docschina.org/docs/react-api.html#reactmemo) 或 [`shouldComponentUpdate`](https://react.docschina.org/docs/react-component.html#shouldcomponentupdate)，也会在组件本身使用 `useContext` 时重新渲染。

​	使用useContext()方法。

```react
const value = useContext(MyContext);
```

​    使用context之前需要创建一个context。‘

```react
import { createContext } from "react"

const TestContext = createContext()
```

​    使用`createContext()`方法，可以不用传递参数。

​    创建好的 context 对象，每个 Context 对象都会返回一个 Provider React 组件，它允许消费组件订阅 context 的变化。

```react
<MyContext.Provider value={/* 某个值 */}>
  // 需要订阅的组件
</ MyContext.Provider>
```

​    当 Provider 的 `value` 值发生变化时，它内部的所有消费组件都会重新渲染。

   订阅 context 对象的组件，如果是 class 组件，在组件内部需要使用 `static contextType` 进行订阅，`TestContext`是上面`createContext()`创建的`context`对象。

````react
class Test extends Component {
  static contextType = TestContext
}
````

​    订阅好的组件在内部如何消费 context 对象呢？通过 class 组件实例的 context 属性消费。

```react
class Test extends Component {
  static contextType = TestContext
  
  componentDidMount() {
    console.log(this.context);
  }
}
```

​    如果订阅 context 组件的是函数组件，那么就需要 `useContext()` 方法。`useContext()` 方法接收一个 context 对象。`TestContext`是上面`createContext()`创建的`context`对象。

```react
function Test() {
  const context = useContext(TestContext)
}
```

​     函数式组件消费 context 对象，是直接使用 `useContext()`方法返回值。

```react
function Test() {
  const context = useContext(TestContext)
  
  return <div>
  	{context}
  </div>
}
```

​     如果不想使用 `useContext()`方法和 `static contextType` 属性，可以使用 context 对象返回的 Consumer React 组件，在订阅 context 对象的组件内部使用。如：

```react
class Test extends Component {
	render() {
    return <TestContext.Consumer>
    	{
        value => {
        	/* 基于 context 值进行渲染*/}
      	}
      }
    </TestContext.Consumer>
  }
}
```

​    Consumer React 组件内部是一个函数，函数有一个 value 参数，这个 value 参数是最接近该组件的 context 对象。

```react
function Test() {
  return <TestContext.Consumer>
    {
      value => {
        /* 基于 context 值进行渲染*/}
      }
    }
  </TestContext.Consumer>
}
```

    如果没有用 Provider React 组件包裹需要订阅 context 对象的组件，而内部又订阅了context对象，那么订阅 context 对象的组件，其context是最近一个`createContext()`传递的参数，如果没有参数，那么就是 undfined 。

#### 5. useReducer

​    类型 redux 的一个hooks，[`useState`](https://react.docschina.org/docs/hooks-reference.html#usestate) 的替代方案。它接收一个形如 `(state, action) => newState` 的 reducer，并返回当前的 state 以及与其配套的 `dispatch` 方法。

```react
const [state, dispatch] = useReducer(reducer, initialArg, init);
```

  `initialArg`：初始化参数

  `reducer`：处理 state 的函数

  `state`：当前的状态

  `dispatch`：用来派发 action 对象

  `init`：惰性初始化 state 时使用

```react
const initialState = {count: 0};

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return {count: state.count + 1};
    case 'decrement':
      return {count: state.count - 1};
    default:
      throw new Error();
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <>
      Count: {state.count}
      <button onClick={() => dispatch({type: 'decrement'})}>-</button>
      <button onClick={() => dispatch({type: 'increment'})}>+</button>
    </>
  );
}
```

#### 6. useMemo

​    用于react性能优化的函数，`useMemo()`方法返回一个 [memoized](https://en.wikipedia.org/wiki/Memoization) 值。把“创建”函数和依赖项数组作为参数传入 `useMemo`，它仅会在某个依赖项改变时才重新计算 memoized 值。这种优化有助于避免在每次渲染时都进行高开销的计算。

```react
const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```

​    当一个组件的状态发生改变时，内部会重新渲染，如果某个函数执行需要大量时间，那么可以使用`useMemo()`方法优化。

```react
function sum(a, b) {
  const now = Date.now();
  
  while(Date.now() - now < 3000) {}
  return a + b
}


function App() {
  console.log('App');
  const [count, setCount] = useState(0);

  const num = sum(123, 456)
  console.log(num);

  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>
    </>
  );
}
```

  上面代码中，每次点击按钮需要等待很久组件才开始重新渲染。使用`useMemo()`方法可以将函数结果缓存，组件每次渲染时，不在重新执行，除非依赖值发生变化。

```react
  const num = useMemo(() => {
    return sum(123, 456)
  }, [])
```

  如果子组件每次渲染非常耗时，但是子组件的state、props、context都没有发生改变，可以使用`useMemo()`方法进行缓存

```react
function Some({a, b}) {
  const now = Date.now();
  while(Date.now() - now < 2000) {}

  return (
    <div>
      some: {a+b}
    </div>
  )
}

function App() {
  console.log('App');
  const [count, setCount] = useState(0);

  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>

      <Some a={10} b={10}/>
    </>
  );
```

  上面代码中，每次执行都会卡顿，使用`useMemo()`方法可以将组件进行缓存，也可以使用`React.memo()`方法。

```react
function Some({a, b}) {
  const now = Date.now();
  while(Date.now() - now < 2000) {}

  return (
    <div>
      some: {a+b}
    </div>
  )
}

function App() {
  console.log('App');
  const [count, setCount] = useState(0);

  const add = () => {
    setCount(count + 1);
  }
  
  const SomeEle = useMemo(() => {
    return <Some a={10} b={10}/>
  }, [])
  
  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>

      { SomeEle }
    </>
  );
```



#### 7. useCallback

  用于优化react性能。`useCallback()`方法返回一个 [memoized](https://en.wikipedia.org/wiki/Memoization) 回调函数，返回的函数不会在组件重新渲染时创建。`useCallback()`方法接收两个参数，参数1是一个函数，参数2是依赖数组。`useCallback(fn, deps)` 相当于 `useMemo(() => fn, deps)`。

```react
const memoizedCallback = useCallback(
  () => {
    doSomething(a, b);
  },
  [a, b],
);
```

  只有当依赖数组改变时，`useCallback()`方法才会重新创建函数。

```react
function App() {
  console.log('App');
  const [count, setCount] = useState(0);
  
  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>
      <A add={add} />
    </>
  );
}

const A = React.memo(function A(props) {
  console.log('A');
  const [count, setCount] = useState(0);
  
  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>A组件：{ count }</div>
			<button onClick={add} >+1</button>
      <button onClick={props.add}>App组件 +1</button>
    </>
  );
})

export default App;
```

  上面代码中修改App组件内容时，会重新创建 add() 函数，导致props每次都不一样，那么A组件也会重新渲染，即使在A组件上包裹`React.memo()`方法。由于A组件的props只接收一个函数，函数内容也没有发生任何变化，所以可以使用`useCallback()`方法进行优化。

```react
function App() {
  console.log('App');
  const [count, setCount] = useState(0);
  
  const add = useCallback(() => {
    setCount(count + 1);
  }, [])
  
  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>
      <A add={add} />
    </>
  );
}
```

  虽然这样写没有问题，但是点击按钮组件只会更新一次，因为`useCallback()`方法将`count`变量的值也保存了，也就是 state 的值不变，组件也就不会有任何渲染，可以使用`setState(fn)`方法，向方法里面传递函数，从而达到更新 state 的目的。

```react
  const add = useCallback(() => {
    setCount(x => x + 1);
  }, [])
```

#### 8. useImperativeHandle

  `useImperativeHandle()`方法 可以让你在使用 `ref` 时自定义暴露给父组件的实例值。

```react
useImperativeHandle(ref, createHandle, [deps])
```

  `useImperativeHandle()` 应当与 [`forwardRef()`](https://zh-hans.reactjs.org/docs/react-api.html#reactforwardref) 一起使用：

```react
function FancyInput(props, ref) {
  const inputRef = useRef();
  useImperativeHandle(ref, () => ({
    focus: () => {
      inputRef.current.focus();
    }
  }));
  return <input ref={inputRef} ... />;
}
FancyInput = forwardRef(FancyInput);
```

  上面代码中，如果不使用 `useImperativeHandle()`方法，那么`FancyInput`组件向外暴露的 ref 是 <input> DOM元素，如果不想暴露 DOM 元素，可以使用`useImperativeHandle()`方法暴露出一个对象，对象中可以含有操作 DOM 元素的方法。

#### 9. useLayoutEffect

  `useLayoutEffect()`方法与 `useEffect()` 用法相同，但它会在所有的 DOM 变更之后同步调用 effect。可以使用它来读取 DOM 布局并同步触发重渲染。在浏览器执行绘制之前，`useLayoutEffect` 内部的更新计划将被同步刷新。

  `useLayoutEffect` 与 `componentDidMount`、`componentDidUpdate` 的调用阶段是一样的。组件挂载后，state的状态改变，创建新的元素并创建新的 React 组件树，经过diff算法比较，找到两颗组件树的差异，触发DOM改变，`useLayoutEffect()`方法调用，浏览器渲染屏幕。

  由于`useLayoutEffect()`方法是同步操作，会阻塞浏览器屏幕渲染。`useLayoutEffect()`方法在 DOM 改变之后立即执行，所以可以用来修改DOM样式、添加动画的调整，如果是在`useEffect()`方法中修改DOM样式、添加动画，由于屏幕已经绘制结束，那么会出现屏幕闪烁的情况。

```react
```

#### 10. useInsertionEffect

  `useInsertionEffect()`方法与 `useEffect()`方法用法相同，但它在所有 DOM 改变变 *之前* 同步触发。使用它在读取 [`useLayoutEffect`](https://zh-hans.reactjs.org/docs/hooks-reference.html#useLayoutEffect) 中的布局之前将样式注入 DOM。由于这个 hook 的作用域有限，所以这个 hook 不能访问 refs（访问是ref默认值），也不能安排更新。

  主要用这个方法来动态插入 css 或 添加元素。

```react
let insertCSS = new Set();
function useCSS(file_name) {
  useInsertionEffect(() => {
    if (!insertCSS.has(file_name)) {
      var _css = document.createElement("link");
      _css.rel = "stylesheet";
      _css.href = file_name + ".css";
      document.head.appendChild(_css);
      insertCSS.add(file_name);
    }
  });
}
```

  上面代码判断一下有没有`file_name`值，如果没有就创建一个 link 标签，并导入css文件。

```react
import React from 'react';
export const UseInsertion = () => {
  React.useInsertionEffect(() =&gt; {
    const style = document.createElement('style')
    style.innerHTML = `
      .css-in-js{
        color: blue;
        font-size: 20px;
      }
    `
    document.head.appendChild(style)
  }, [])
  return (
    <&gt;
      &lt;div className="css-in-js"&gt;苏南大叔&lt;/div&gt;
    &lt;/&gt;
  );
};
```

#### 11. useDebugValue

  `useDebugValue()` 可用于在 React 开发者工具中显示自定义 hook 的标签。

```react
function useFriendStatus(friendID) {
  const [isOnline, setIsOnline] = useState(null);

  // ...

  // 在开发者工具中的这个 Hook 旁边显示标签
  // e.g. "FriendStatus: Online"
  useDebugValue(isOnline ? 'Online' : 'Offline');

  return isOnline;
}
```

   打开react开发者工具，在 Components 工具下可以找到自定义钩子（hooks）的标签名，  `useDebugValue()` 方法相当于打上一个标识。

  在某些情况下，格式化值的显示可能是一项开销很大的操作。除非需要检查 Hook，否则没有必要这么做。

  因此，`useDebugValue` 接受一个格式化函数作为可选的第二个参数。该函数只有在 Hook 被检查时才会被调用。它接受 debug 值作为参数，并且会返回一个格式化的显示值。

  例如，一个返回 `Date` 值的自定义 Hook 可以通过格式化函数来避免不必要的 `toDateString` 函数调用：

```react
useDebugValue(date, date => date.toDateString());
```

#### 12. useDeferredValue

```react
const deferredValue = useDeferredValue(value);
```

  `useDeferredValue` 接受一个值，并返回该值的新副本，该副本将推迟到更紧急地更新之后。如果当前渲染是一个紧急更新的结果，比如用户输入，React 将返回之前的值，然后在紧急渲染完成后渲染新的值。

  该 hook 与使用防抖和节流去延迟更新的用户空间 hooks 类似。使用 `useDeferredValue` 的好处是，React 将在其他工作完成（而不是等待任意时间）后立即进行更新，并且像 [`startTransition`](https://zh-hans.reactjs.org/docs/react-api.html#starttransition) 一样，延迟值可以暂停，而不会触发现有内容的意外降级。

```react
function App() {

  const [count, setCount] = useState(0);
  
  const deferredCount = useDeferredValue(count);

  console.log(count, deferredCount);

  const add = () => {
    setCount(count + 1);
  }

  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>
    </>
  );
}
```

  `useDeferredValue()`方法需要一个state作为参数，会为该state创建一个延迟值，当设置了延迟值后，每次state修改时都会触发两次重新渲染。这两次重新渲染对于其他的部分是没有区别的，对于延迟值是有区别的。

  例如上面代码，点击按钮触发`setCount()`方法，组件渲染，count值修改。但是这个组件会被渲染两次，deferredCount一次旧值（与count上一次的值一样），第二次是新值（与count当前的值一样）。

```tsx
useEffect(() => {
  console.log('渲染');
})
```

  即使上面代码也会被渲染两次，所以如果在组件中使用`useDeferredValue()`方法，需要对一些依赖进行缓存。

```tsx
useEffect(() => {
  console.log('渲染');
}, [count])
```

  给`useEffect`添加依赖，这样只会在count更新时触发一次

  第一次执行时，延迟值是state旧值，第二次执行时，是state新值。

```react
const STU_DATA = [];

for (let i = 0; i < 100; i++) {
  STU_DATA.push('学生'+ i)
}

function StudentList(props) {

  const stus = STU_DATA.filter(item => item.indexOf(props.filterWord) !== -1)

  return (
    <ul>
      {
        stus.map((item) => {
          return <li key={item}>{ item }</li>
        })
      }
    </ul>
  )
}

function App() {

  const [filterWord, setFilterWord] = useState('')

  const changeHandle = (e) => {
    setFilterWord(e.target.value)
  }

  return (
    <>
      <input value={filterWord} onChange={changeHandle} />

      <StudentList filterWord={filterWord} />
    </>
  )
}
```

  上面代码中，App组件和StudentList组件都同样使用一个state，如果其中一个组件卡顿，会造成另一个组件卡顿。在StudentList组件内部添加一个循环造成卡顿。

```react
function StudentList(props) {
  
	const now = Date.now()
  while(Date.now() - now < 2000) {}
  
 	...
}
```

  当向输入框输入时，会明显感觉到卡顿，这样用户体验很差，这时候就可以使用`useDeferredValue()`方法。

```react
const STU_DATA = [];

for (let i = 0; i < 100; i++) {
  STU_DATA.push('学生'+ i)
}

function StudentList(props) {

  const now = Date.now()

  while(Date.now() - now < 2000) {}

  const stus = STU_DATA.filter(item => item.indexOf(props.filterWord) !== -1)

  return (
    <ul>
      {
        stus.map((item) => {
          return <li key={item}>{ item }</li>
        })
      }
    </ul>
  )
}

function App() {

  const [filterWord, setFilterWord] = useState('')
  const deferredFilterWord = useDeferredValue(filterWord)

  const changeHandle = (e) => {
    setFilterWord(e.target.value)
  }

  return (
    <>
      <input value={filterWord} onChange={changeHandle} />

      <StudentList filterWord={deferredFilterWord} />
    </>
  )
}
```

  虽然使用了延迟值，但是还得需要使用`useMemo()`和`React.memo()`方法配合使用。上面代码中，filterWord值发生改变，但是App组件重新渲染，会导致其子组件重新渲染，而`useDeferredValue()`会渲染2次，这就造成了更加卡顿的现象，所以得`useMemo()`和`React.memo()`方法配合使用。

```react
const StudentList = React.memo(function (props) {})
```

  与防抖和节流有点类似，但并不是防抖和节流，该渲染的地方还是会渲染。

#### 13. useTransition

```react
const [isPending, startTransition] = useTransition();
```

  返回一个状态值表示过渡任务的等待状态，以及一个启动该过渡任务的函数。

  `startTransition` 允许你通过标记更新将提供的回调函数作为一个过渡任务：

```react
startTransition(() => {
  setCount(count + 1);
})
```

  `isPending` 指示过渡任务何时活跃以显示一个等待状态，当`startTransition()`方法中的setState还在执行中，那么isPending为true。

   在开发中可以使用isPending做一些等待动画

#### 14. useId

  `useId` 是一个用于生成横跨服务端和客户端的稳定的唯一 ID 的同时避免 hydration 不匹配的 hook。可以生成一个唯一ID

```react
function Checkbox() {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>Do you like React?</label>
      <input id={id} type="checkbox" name="react"/>
    </>
  );
};
```

#### 15. useSyncExternalStore()

  语法：

```ts
useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)
```

- `subscribe`：一个函数，接收一个单独的 `callback` 参数并把它订阅到 store 上。当 store 发生改变，它应当调用被提供的 `callback`。这会导致组件重新渲染。`subscribe` 函数会返回清除订阅的函数。
- `getSnapshot`：一个函数，返回组件需要的 store 中的数据快照。在 store 不变的情况下，重复调用 `getSnapshot` 必须返回同一个值。如果 store 改变，并且返回值也不同了（用 [`Object.is`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/is) 比较），React 就会重新渲染组件。
- **可选** `getServerSnapshot`：一个函数，返回 store 中数据的初始快照。它只会在服务端渲染时，以及在客户端进行服务端渲染内容的 hydration 时被用到。快照在服务端与客户端之间必须相同，它通常是从服务端序列化并传到客户端的。如果你忽略此参数，在服务端渲染这个组件会抛出一个错误。

```tsx
import { useSyncExternalStore } from 'react';

export default function ChatIndicator() {
  const isOnline = useSyncExternalStore(subscribe, getSnapshot);
  return <h1>{isOnline ? '✅ Online' : '❌ Disconnected'}</h1>;
}

function getSnapshot() {
  return navigator.onLine;
}

function subscribe(callback) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}
```



### router 6

#### \<BrowserRouter>

​	将路由模式改为history模式

```react
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import { BrowerRouter } from 'react-router-dom';

ReactDOM.render(
  <BrowerRouter>
    <App />
  </BrowerRouter>,
  document.getElementById('root')
);
```

​	需要在\<App>组件外包裹\<BrowerRouter>组件。

#### 		\<Link>

​	用于跳转路由，react-router-dom会将其渲染为\<a>标签

​	<Link>组件需要包裹在\<BrowerRouter>或\<HashRouter>组件中，且只能包裹在同一个\<BrowerRouter>或\<HashRouter>组件中，如果在\<App>组件外已经包裹，可以忽略。

##### 		属性

​	1. to (string)

​	接收一个字符串作为跳转路径的参数，点击\<Link>跳转到对应路径

```react
// 引入Link组件
import { Link } from 'react-router-dom'

<Link to="/index">index</Link>
<Link to="/about">about</Link>
```

​	2. to (object)

​	接收一个对象作为跳转路径的参数

#### \<NavLink>

   用于跳转路由，react-router-dom会将其渲染为\<a>标签

​	<NavLink>组件需要包裹在\<BrowerRouter>或\<HashRouter>组件中，且只能包裹在同一个\<BrowerRouter>或\<HashRouter>组件中，如果在\<App>组件外已经包裹，可以忽略。

  使用<NavLink>组件会在当前的路由链接进行高亮显示，也就是渲染后给当前的a链接添加`active`类名。

```react
import { NavLink } from 'react-router-dom'

<NavLink to="/index">index</NavLink>
<NavLink to="/about">about</NavLink>
```

  自定义高亮类名，需要将className变成一个函数

```react
<NavLink to="/index" className={({isActive}) => {
    
  }}>index</NavLink>
```

  函数在每次链接被点击时触发，且会得到一个参数`{isActive: true}`。所以完整的写法为

```react
<NavLink to="/index" className={({isActive}) => isActive ? 'list abc': 'list'}>index</NavLink>
```

  上面代码中类名abc为自定义的高亮类名。

  **使用嵌套路由时，不需要在带上‘/’了。**

```react
<NavLink to="news">index</NavLink>
```

  如果有父级路由，那么这个写法会跳转到父级下的路由，也就是例如`/index/news`

  添加end属性，父路由的高亮效果，不会在子路由呈现。

#### 		\<Routes>

​	将所有的\<route>组件包裹，使\<route>匹配到的对应路径的组件时不再继续向下匹配。

```react
// 没有包裹<Routes>的<Route>组件
import { Route } from 'react-router-dom';
import Index from './pages/Index'
import About from './pages/About'

<Link to="/index">index</Link>
<Route path="/index" component={Index} />
<Route path="/index" component={About} />
```

​	当route匹配到第一个路径为index时，渲染Index组件，并继续向下匹配。遇到第二个路径为index时，渲染About组件，页面会将两个组件同时渲染到‘/index’的页面。这样的写法可以渲染但不规范，不是一个正常的代码。

```react
// 包裹<Switch>的<Route>组件
import { Route, Routes } from 'react-router-dom';
import Index from './pages/Index'
import About from './pages/About'

<Link to="/index">index</Link>
<Routes>
  <Route path="/index" component={Index} />
	<Route path="/index" component={About} />
</Routes>
```

​	当route组件包裹Routes组件时，匹配到第一个路径为index时，渲染对应组件，并结束不向下继续匹配。此时‘/index’页面只有Index组件，没有About组件。

#### \<Route>

​	用于展示路由匹配对应的组件，需要path属性和element属性，\<Route>必须包裹在\<Routes>里面。

```react
import { Route } from 'react-router-dom';
import Index from './pages/Index'

<Link to="/index">index</Link>
<Route path="/index" element={<Index />} />
```

​	\<Route>和\<Link>组件需要包裹在\<BrowerRouter>或\<HashRouter>组件中，且只能包裹在同一个\<BrowerRouter>或\<HashRouter>组件中，如果在\<App>组件外已经包裹，可以忽略。

#### 	\<Navigate>

​	当\<route>组件没有匹配到对应路径时，\<redirect>会将页面重定向到所指定的页面。

​	<Navigate>组件写在所有\<route>组件的下方，必须有to属性，还可以添加其他属性如replace

```react
import { Route, Link, Routes, Navigate } from 'react-router-dom';
import Index from './pages/Index'

<Link to="/index">index</Link>
<Routes>
  <Route path="/index" element={<Index />} />
  <Route path="/" element={<Navigate to="/about" replace/>} />
</Routes>
```

​	上面代码表示，route组件没有匹配到对应路径时，重定向到‘/about’页面。

#### useRoutes() 路由表

  可以使用useRoutes()方法定义一个路由表，像vue中的路由一样

```react
// 在组件内部
const element = useRoutes([
  {
    path: '/about',
    element: <About />
  },
  {
    path: '/',
    element: <Navigate to="/about" />
  }
])

return (
	<div>
  	{element}
  </div>
)
```

  可以将路由表的数组封装到另一个文件夹下

```react
import routes from './routes'
// 组件内部
const element = useRoutes(routes);

return <div>
	{element}
</div>
```

  路由表要在BrowserRouter或hashrouter中使用，生成的element对象路由，如果没有组件包裹，直接在App根组件中使用是报错的。

#### 嵌套路由

  在路由表中可以使用嵌套路由

```react
[
  {
    path: '/about',
    element: <About />
    children: [
     {
			path: 'news',
      element: <News />
     }
    ]
  },
  {
    path: '/',
    element: <Navigate to="/about" />
  }
]
```

  router5中，使用\<route>实现嵌套路由。

```react
<route path="/about/news" components={News} />
```

#### \<Outlet>

  指定路由呈现的位置，有点像vue中的<router-view>

```react
<Outlet />
```

#### 路由传参

##### params参数

  需要定制占位符

```react
[
  {
    path: '/about',
    element: <About />
    children: [
     {
			path: 'news',
      element: <News />
      children: [
         {
          path: 'details/:id/:title/content',
          element: <Details />
         }
        ]
     }
    ]
  },
  {
    path: '/',
    element: <Navigate to="/about" />
  }
]
```

 在Link或NavLink中定义跳转连接

```react
<NavLink to={`details/${id}/${title}/${content}`}>about</NavLink>
```

##### useParams()

  组件渲染时，可以获取当前的路由params参数。

```react
// 组件中
const {id, title, content} = useParams();
```

##### useMatch()

  需要传入参数和占位符

```react
const match = useMatch('/about/news/details/:id/:title/:content');
```

##### search参数

 不需要占位。

 在Link或NavLink中定义跳转连接

```react
<NavLink to={`details?id=${id}&title=${title}&content=${content}`}>about</NavLink>
```

##### useSearchParams()

  在组件中可以获取search参数。

```react
// 在组件中
const [search, setSearch] = useSearchParams();
```

  可以通过get()方法获取search参数。

```react
// 在组件中
const [search, setSearch] = useSearchParams();
const id = search.get('id')
```

##### state参数

  不需要占位

  需要Link或NavLink添加state属性

```react
<NavLink to='details' state={{
    id, title, content
  }}>about</NavLink>
```

##### useLocation

  在组件中使用，可以获取state参数

```react
// 在组件中
const {state: {id, title, content}} = useLocation();
```

#### 编程式路由导航

##### useNavigate

  可以实现路由式跳转

```react
const navigate = useNavigate();

// 一旦调用navigate函数，就会跳转到details子路由
// 如果加上/，比如'/details',那么跳转的页面就只是'localhost:3000/details'
navigate('details', {
  replace: false,
  state: {
    id,
    title,
    content
  }
})
```

  前进和后退

```react
navigate(1), navigate(-1)
```

  如果是params参数和search参数，直接在路径上使用。

#### useInRouterContext

  如果组件处于路由上下文（组件被browserrouter或hashrouter包裹），则为true。

```react
useInRouterContext();
```

#### useNavigateType()

  返回当前导航类型，返回值有：`POP`、`PUSH`、`REPLACE`。

  `POP`一般是指在浏览器直接打开这个路由组件（刷新页面）

```react
useNavigateType();
```

#### useOutlet()

  呈现当前组件渲染的嵌套路由

```react
const result = useOutlet();
// 如果嵌套路由没有挂载，则为null
// 如果嵌套路由已经挂载，则为嵌套路由对象
```

#### useResolvePath()

  给一个URL，解析其中的path、search、hash值

```react
useResolvePath('/user?id=1&title=12#abc')
```

  返回一个对象

```react
{
  pathname: '/user',
  search: '?id=1&title=12',
  hash: '#abc'
}
```

### react 性能优化

  react组件更新时，会重新创建一棵全新的组件树，对于没有产生变化的组件或者节点，会消耗一些时间，这是一种性能的浪费，可以使用一些方法，让react跳过一些没有变化的组件，这样可以提高性能

#### 将变的部分与不变的部分分离

  组件变化的部分分为3个：props、state、context

  对于state来说，下面这个例子。

```react
export default function App() {
  const [count, setCount] = useState(0)
  
  return <>
    <div>{ count }</div>
  	<button onClick={() => setCount(count + 1)}>A+1</button>

  	<A />
  </>
}

function A() { 
	let now = performance.now()
  while(performance.now() - now < 100){}
  console.log('耗时组件被重新渲染')
  return <div> 组件A </div>
}
```

  当我更新 App组件的状态时，其子组件 A 也将会被重新渲染，对于多个组件，这种性能消耗是非常浪费的，可以将 state 进行分离来优化性能。

```react
export default function App() {
  return <>
    <Counter />

  	<A />
  </>
}

function Counter() {
  const [count, setCount] = useState(0)
  return <>
  	<div>{ count }</div>
  	<button onClick={() => setCount(count + 1)}>A+1</button>
  </>
}

function A() { 
	let now = performance.now()
  while(performance.now() - now < 100){}
  console.log('耗时组件被重新渲染')
  return <div> 组件A </div>
}
```

  上面代码中，把与A组件无关的state与A组件分离，达到性能优化的目的。

  另一个例子，使用children分离state。

```react
export default function App() {
  const [count, setCount] = useState(0)
  
  return <div title={count}>
    <div>{ count }</div>
  	<button onClick={() => setCount(count + 1)}>A+1</button>

  	<A />
  </div>
}

function A() { 
	let now = performance.now()
  while(performance.now() - now < 100){}
  console.log('耗时组件被重新渲染')
  return <div> 组件A </div>
}
```

  上面代码中，A组件的上一节点有用到state，那么就不能简单的将其分离，可以通过children组件进行state分离。

```react
export default function App() {
  return <CountWapper>
  	<A />
  </CountWapper>
}

function CountWapper({ children }) {
  const [count, setCount] = useState(0)
  
  return <div title={count}>
    <div>{ count }</div>
  	<button onClick={() => setCount(count + 1)}>A+1</button>

  	{ children }
  </div>
}

function A() { 
	let now = performance.now()
  while(performance.now() - now < 100){}
  console.log('耗时组件被重新渲染')
  return <div> 组件A </div>
}
```

  使用children组件，将不变的组件与state分离。

#### 比较props

  比较props分为浅比较和深比较

### Portals

  Portal 提供了一种将子节点渲染到存在于父组件以外的 DOM 节点的优秀的方案。

```react
ReactDOM.createPortal(child, container)
```

  第一个参数（`child`）是任何[可渲染的 React 子元素](https://react.docschina.org/docs/react-component.html#render)，例如一个元素，字符串或 fragment。第二个参数（`container`）是一个 DOM 元素。

```javascript
function Modal({ children }) {
 	return ReactDOM.createPortal(
  	children, document.querySelector('#modal')
	)
}
```

  虽然使用`createPortal()`方法将组件渲染到不同的地方，但是从 portal 内部触发的事件会一直冒泡至包含 *React 树*的祖先，即便这些元素并不是 *DOM 树* 中的祖先。

```react
// 在 DOM 中有两个容器是兄弟级 （siblings）
const appRoot = document.getElementById('app-root');
const modalRoot = document.getElementById('modal-root');

class Modal extends React.Component {
  constructor(props) {
    super(props);
    this.el = document.createElement('div');
  }

  componentDidMount() {
    // 在 Modal 的所有子元素被挂载后，
    // 这个 portal 元素会被嵌入到 DOM 树中，
    // 这意味着子元素将被挂载到一个分离的 DOM 节点中。
    // 如果要求子组件在挂载时可以立刻接入 DOM 树，
    // 例如衡量一个 DOM 节点，
    // 或者在后代节点中使用 ‘autoFocus’，
    // 则需添加 state 到 Modal 中，
    // 仅当 Modal 被插入 DOM 树中才能渲染子元素。
    modalRoot.appendChild(this.el);
  }

  componentWillUnmount() {
    modalRoot.removeChild(this.el);
  }

  render() {
    return ReactDOM.createPortal(
      this.props.children,
      this.el
    );
  }
}

class Parent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {clicks: 0};
    this.handleClick = this.handleClick.bind(this);
  }

  handleClick() {
    // 当子元素里的按钮被点击时，
    // 这个将会被触发更新父元素的 state，
    // 即使这个按钮在 DOM 中不是直接关联的后代
    this.setState(state => ({
      clicks: state.clicks + 1
    }));
  }

  render() {
    return (
      <div onClick={this.handleClick}>
        <p>Number of clicks: {this.state.clicks}</p>
        <p>
          Open up the browser DevTools
          to observe that the button
          is not a child of the div
          with the onClick handler.
        </p>
        <Modal>
          <Child />
        </Modal>
      </div>
    );
  }
}

function Child() {
  // 这个按钮的点击事件会冒泡到父元素
  // 因为这里没有定义 'onClick' 属性
  return (
    <div className="modal">
      <button>Click</button>
    </div>
  );
}

const root = ReactDOM.createRoot(appRoot);
root.render(<Parent />);
```

  上面代码中，虽然 Modal 组件不在 root 元素中，但还在react树，所以 Modal 组件的冒泡事件还会向上传递，一直到 App 组件。

### React.memo

  用于react性能优化。当组件更新时，会重新渲染子组件。使用`React.memo()`可以避免性能消耗。

```react
function App() {
  console.log('app')
  
  const [count, setCount] = useState(0);
  
  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>
      <A />
    </>
  );
}

function A() {
  console.log('A')
  
  const [count, setCount] = useState(0);
  
  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>A组件：{ count }</div>
			<button onClick={add} >+1</button>
    </>
  );
}
```

  当App组件发生更新时，其子组件A也会重新渲染。

  使用`React.memo()`返回一个组件，也就是`React.memo()`是一个高阶组件。只有组件的props、state、context发生变化才会重新渲染。

```react
function App() {
  console.log('app')
  
  const [count, setCount] = useState(0);
  
  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>App组件：{ count }</div>
			<button onClick={add} >+1</button>
      <A />
    </>
  );
}

const A = React.memo(function () {
  console.log('A')
  
  const [count, setCount] = useState(0);
  
  const add = () => {
    setCount(count + 1);
  }
  
  return (
    <>
    	<div>A组件：{ count }</div>
			<button onClick={add} >+1</button>
    </>
  );
})
```

### React.forwardRef

  `React.forwardRef` 会创建一个React组件，这个组件能够将其接受的 [ref](https://zh-hans.reactjs.org/docs/refs-and-the-dom.html) 属性转发到其组件树下的另一个组件中。

```react
const FancyButton = React.forwardRef((props, ref) => (
  <button ref={ref} className="FancyButton">
    {props.children}
  </button>
));

const ref = React.createRef();
<FancyButton ref={ref}>Click me!</FancyButton>;
```

  在上述的示例中，React 会将 `<FancyButton ref={ref}>` 元素的 `ref` 作为第二个参数传递给 `React.forwardRef` 函数中的渲染函数。该渲染函数会将 `ref` 传递给 `<button ref={ref}>` 元素。

  因此，当 React 附加了 ref 属性之后，`ref.current` 将直接指向 `<button>` DOM 元素实例。

  因此对于函数式组件，可以使用`React.forwardRef()`方法包裹函数式组件，该组件就可以使用`ref`，将ref转发。

### startTransition()

  对组件渲染进行优先级比较，在`startTransition()`回调函数内部使用的setState()会在其他setState()生效后生效，相当于组件会渲染2次。

```react
const STU_DATA = [];

for (let i = 0; i < 100; i++) {
  STU_DATA.push('学生'+ i)
}

function StudentList(props) {

  const now = Date.now()

  while(Date.now() - now < 2000) {}

  const stus = STU_DATA.filter(item => item.indexOf(props.filterWord) !== -1)

  return (
    <ul>
      {
        stus.map((item) => {
          return <li key={item}>{ item }</li>
        })
      }
    </ul>
  )
}

function App() {

  const [filterWord, setFilterWord] = useState('')
  const [deferredFilterWord, setDeferredFilterWord] = useState('')

  const changeHandle = (e) => {
    setFilterWord(e.target.value)
    setDeferredFilterWord(e.target.value)
  }


  return (
    <>
      <input value={filterWord} onChange={changeHandle} />

      <StudentList filterWord={deferredFilterWord} />
    </>
  )
}
```

  上面代码中，虽然使用两个state变量，但是一个组件卡顿还是会造成另一个组件卡顿，这时可以使用`startTransition()`方法，将渲染等级低的放入`startTransition()`方法中。

```react
  const changeHandle = (e) => {
    setFilterWord(e.target.value)

    startTransition(() => {
      setDeferredFilterWord(e.target.value)
    })
  }
```

  还得需要`useMemo()`或`React.memo()`配合使用。

```react
const StudentList = React.memo(function (props) {})
```

### 严格模式

  `StrictMode` 是一个用来突出显示应用程序中潜在问题的工具。与 `Fragment` 一样，`StrictMode` 不会渲染任何可见的 UI。它为其后代元素触发额外的检查和警告。

  开启严格模式：

```react
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

  `StrictMode` 目前有助于：

* [识别不安全的生命周期](https://zh-hans.reactjs.org/docs/strict-mode.html#identifying-unsafe-lifecycles)

  * [`UNSAFE_componentWillMount()`](https://zh-hans.reactjs.org/docs/react-component.html#unsafe_componentwillmount)
  * [`UNSAFE_componentWillUpdate()`](https://zh-hans.reactjs.org/docs/react-component.html#unsafe_componentwillupdate)
  * [`UNSAFE_componentWillReceiveProps()`](https://zh-hans.reactjs.org/docs/react-component.html#unsafe_componentwillreceiveprops)

* [关于使用过时字符串 ref API 的警告](https://zh-hans.reactjs.org/docs/strict-mode.html#warning-about-legacy-string-ref-api-usage)

* [关于使用废弃的 findDOMNode 方法的警告](https://zh-hans.reactjs.org/docs/strict-mode.html#warning-about-deprecated-finddomnode-usage)

* [检测意外的副作用](https://zh-hans.reactjs.org/docs/strict-mode.html#detecting-unexpected-side-effects)

  * 从概念上讲，React 分两个阶段工作：

  * **渲染** 阶段会确定需要进行哪些更改，比如 DOM。在此阶段，React 调用 `render`，然后将结果与上次渲染的结果进行比较。

  * **提交** 阶段发生在当 React 应用变化时。（对于 React DOM 来说，会发生在 React 插入，更新及删除 DOM 节点的时候。）在此阶段，React 还会调用 `componentDidMount` 和 `componentDidUpdate` 之类的生命周期方法。

  * 提交阶段通常会很快，但渲染过程可能很慢。因此，即将推出的 concurrent 模式 (默认情况下未启用) 将渲染工作分解为多个部分，对任务进行暂停和恢复操作以避免阻塞浏览器。这意味着 React 可以在提交之前多次调用渲染阶段生命周期的方法，或者在不提交的情况下调用它们（由于出现错误或更高优先级的任务使其中断）。

  * 渲染阶段的生命周期包括以下 class 组件方法：

    - `constructor`
    - `componentWillMount` (or `UNSAFE_componentWillMount`)
    - `componentWillReceiveProps` (or `UNSAFE_componentWillReceiveProps`)
    - `componentWillUpdate` (or `UNSAFE_componentWillUpdate`)
    - `getDerivedStateFromProps`
    - `shouldComponentUpdate`
    - `render`
    - `setState` 更新函数（第一个参数）

    因为上述方法可能会被多次调用，所以不要在它们内部编写副作用相关的代码，这点非常重要。忽略此规则可能会导致各种问题的产生，包括内存泄漏和或出现无效的应用程序状态。不幸的是，这些问题很难被发现，因为它们通常具有[非确定性](https://en.wikipedia.org/wiki/Deterministic_algorithm)。

    严格模式不能自动检测到你的副作用，但它可以帮助你发现它们，使它们更具确定性。通过故意重复调用以下函数来实现的该操作：

    - class 组件的 `constructor`，`render` 以及 `shouldComponentUpdate` 方法
    - class 组件的生命周期方法 `getDerivedStateFromProps`
    - 函数组件体
    - 状态更新函数 (即 `setState` 的第一个参数）
    - 函数组件通过使用 `useState`，`useMemo` 或者 `useReducer`

* [检测过时的 context API](https://zh-hans.reactjs.org/docs/strict-mode.html#detecting-legacy-context-api)

* [确保可复用的状态](https://zh-hans.reactjs.org/docs/strict-mode.html#ensuring-reusable-state)

### 组件样式

#### 类名

  组件样式可以使用类名修改样式

```css
p{
  color: red;
}

.title {
  color: skyblue;
}
```

  在组件中引入css

```react
function App() {

  return <p>
    hello，<span className="title">react</span>
  </p>
}
```

#### 内联样式

```react
function App() {

  return <p style={{color: 'red'}}>
    hello，<span style={{color: 'skyblue'}}>react</span>
  </p>
}
```

#### css_module

  使用css模块，可以减少类名重复，css模块需要用`.module.css`文件名结尾

```css
// app.module.css
p{
  color: red;
}

.title {
  color: skyblue;
}

#title {
  color: yellow;
}
```

  使用时需要import导入

```react
// app.js
import app from './app.css'

function App() {
  return (
    <>
      <p>hello, react</p>
      <p className='title'>hello, react</p>
      <p className={app.title}>hello, react</p>
      <p id='title'>hello, react</p>
      <p id={app.title}>hello, react</p>
    </>
  )
}
```

  上面代码中，只有第3和第5颜色不是 red

#### styled-components

  需要下载插件

```react
npm install --save styled-components
```

  如果没有使用模块管理工具或者包管理工具,也可以使用官方托管在 unpkg CDN 上的构建版本.只需在HTML文件底部添加以下`<script>`标签:

```html
<script src="https://unpkg.com/styled-components/dist/styled-components.min.js"></script>
```

  添加 styled-components 之后就可以访问全局的 `window.styled` 变量.

```react
const Component = window.styled.div`
  color: red;
`
```

> 注意
>
> 这用使用方式需要页面在 styled-components script 之前引入 [react CDN bundles](https://reactjs.org/docs/cdn-links.html)

  基本使用

  `styled-components` 通过标记的模板字符来设置组件样式.

  它移除了组件和样式之间的映射.当我们通过`styled-components`定义样式时,我们实  际上是创建了一个附加了样式的常规 React 组件.

  以下的例子创建了两个简单的附加了样式的组件, 一个`Wrapper`和一个`Title`:

```react
// 创建一个 Title 组件,它将渲染一个附加了样式的 <h1> 标签
const Title = styled.h1`
  font-size: 1.5em;
  text-align: center;
  color: palevioletred;
`;

// 创建一个 Wrapper 组件,它将渲染一个附加了样式的 <section> 标签
const Wrapper = styled.section`
  padding: 4em;
  background: papayawhip;
`;

// 就像使用常规 React 组件一样使用 Title 和 Wrapper 
render(
  <Wrapper>
    <Title>
      Hello World!
    </Title>
  </Wrapper>
);
```

### React.Suspense

  `React.Suspense` 可以指定加载指示器（loading indicator），以防其组件树中的某些子组件尚未具备渲染条件。

```react
// 该组件是动态加载的
const OtherComponent = React.lazy(() => import('./OtherComponent'));

function MyComponent() {
  return (
    // 显示 <Spinner> 组件直至 OtherComponent 加载完成
    <React.Suspense fallback={<Spinner />}>
      <div>
        <OtherComponent />
      </div>
    </React.Suspense>
  );
```

  `lazy` 组件可以位于 `Suspense` 组件树的深处——它不必包装树中的每一个延迟加载组件。最佳实践是将 `<Suspense>` 置于你想展示加载指示器（loading indicator）的位置，而 `lazy()` 则可被放置于任何你想要做代码分割的地方。

### React.lazy

  动态引入组件

```react
const OtherComponent = React.lazy(() => import('./OtherComponent'));
```

  `React.lazy` 接受一个函数，这个函数需要动态调用 `import()`。它必须返回一个 `Promise`，该 Promise 需要 resolve 一个 `default` export 的 React 组件。

  然后应在 `Suspense` 组件中渲染 lazy 组件，如此使得我们可以使用在等待加载 lazy 组件时做优雅降级（如 loading 指示器等）。

```react
import React, { Suspense } from 'react';

const OtherComponent = React.lazy(() => import('./OtherComponent'));

function MyComponent() {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <OtherComponent />
      </Suspense>
    </div>
  );
}
```

  `fallback` 属性接受任何在组件加载过程中你想展示的 React 元素。你可以将 `Suspense` 组件置于懒加载组件之上的任何位置。你甚至可以用一个 `Suspense` 组件包裹多个懒加载组件。

```react
import React, { Suspense } from 'react';

const OtherComponent = React.lazy(() => import('./OtherComponent'));
const AnotherComponent = React.lazy(() => import('./AnotherComponent'));

function MyComponent() {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <section>
          <OtherComponent />
          <AnotherComponent />
        </section>
      </Suspense>
    </div>
  );
}
```

  任何组件都可能因渲染而暂停，甚至是已经展示给用户的组件。为了使屏幕内容始终一致，如果一个已经显示的组件暂停，React 必须隐藏它的树，直到最近的 `<Suspense>` 边界。然而，从用户的角度来看，这可能会使人很困惑。

```react
import React, { Suspense } from 'react';
import Tabs from './Tabs';
import Glimmer from './Glimmer';

const Comments = React.lazy(() => import('./Comments'));
const Photos = React.lazy(() => import('./Photos'));

function MyComponent() {
  const [tab, setTab] = React.useState('photos');
  
  function handleTabSelect(tab) {
    setTab(tab);
  };

  return (
    <div>
      <Tabs onTabSelect={handleTabSelect} />
      <Suspense fallback={<Glimmer />}>
        {tab === 'photos' ? <Photos /> : <Comments />}
      </Suspense>
    </div>
  );
}
```

  上面代码中，如果tab值从 `'photos'` 切换为 `'comments'`，但 `Comments`组件会暂停渲染，用户会看到屏幕闪烁。这符合常理，因为用户不想看到 `'photos'`，而 `Comments` 组件还没有准备好渲染其内容，而 React 为了保证用户体验的一致性，只能显示上面的 `Glimmer`组件，别无选择。

  然而，有时这种用户体验并不可取。特别是在准备新 UI 时，展示 “旧” 的 UI 会体验更好。你可以尝试使用新的 [`startTransition`](https://zh-hans.reactjs.org/docs/react-api.html#starttransition) API 来让 React 实现这一点：

```react
function handleTabSelect(tab) {
  startTransition(() => {
    setTab(tab);
  });
}
```

  此处代码会告知 React，将tab切换为 `'comments'` 不会标记为紧急更新，而是标记为需要一些准备时间的 [transition](https://zh-hans.reactjs.org/docs/react-api.html#transitions)。然后 React 会保留旧的 UI 并进行交互，当它准备好时，会切换为 `<Comments />`，参阅 [Transitions](https://zh-hans.reactjs.org/docs/react-api.html#transitions) 以了解更多相关信息。

#### 异常捕获边界

如果模块加载失败（如网络问题），它会触发一个错误。你可以通过[异常捕获边界（Error boundaries）](https://zh-hans.reactjs.org/docs/error-boundaries.html)技术来处理这些情况，以显示良好的用户体验并管理恢复事宜。

```react
import React, { Suspense } from 'react';
import MyErrorBoundary from './MyErrorBoundary';

const OtherComponent = React.lazy(() => import('./OtherComponent'));
const AnotherComponent = React.lazy(() => import('./AnotherComponent'));

const MyComponent = () => (
  <div>
    <MyErrorBoundary>
      <Suspense fallback={<div>Loading...</div>}>
        <section>
          <OtherComponent />
          <AnotherComponent />
        </section>
      </Suspense>
    </MyErrorBoundary>
  </div>
);
```

  在Suspense组件外包裹一个自定义组件，这个组件可以捕获子组件错误。

### 路由懒加载

  大多数网络用户习惯于页面之间能有个加载切换过程。你也可以选择重新渲染整个页面，这样您的用户就不必在渲染的同时再和页面上的其他元素进行交互。

  这里是一个例子，展示如何在你的应用中使用 `React.lazy` 和 [React Router](https://reactrouter.com/) 这类的第三方库，来配置基于路由的代码分割。

```react
import React, { Suspense, lazy } from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('./routes/Home'));
const About = lazy(() => import('./routes/About'));

const App = () => (
  <Router>
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </Suspense>
  </Router>
);
```

# redux toolkit

### 安装

  使用pnpm

```bash
pnpm add @reduxjs/toolkit react-redux
```

  [**Redux Toolkit**](https://redux-toolkit.js.org/) (也称为 **"RTK"** ) 是我们官方推荐的编写 Redux 逻辑的方法。`@reduxjs/toolkit` 包封装了核心的 `redux` 包，包含我们认为构建 Redux 应用所必须的 API 方法和常用依赖。 Redux Toolkit 集成了我们建议的最佳实践，简化了大部分 Redux 任务，阻止了常见错误，并让编写 Redux 应用程序变得更容易。

### 创建store

  首先新建一个`store.ts`的文件

```js
import { configureStore } from '@reduxjs/toolkit'

export const store = configureStore({
  reducer: {},
})
```

  上面代码创建了 Redux store ，并且自动配置了 Redux DevTools 扩展 ，这样你就可以在开发时调试 store。

`reducer`：一个函数或一个对象，用于指定 Redux store 的 reducer。

`middleware`：一个数组，用于指定 Redux store 的中间件。

`devTools`：一个布尔值，用于指定是否启用 Redux DevTools。

`preloadedState`：一个对象，用于指定 Redux store 的初始状态。



### main.ts导入store

  创建好的store，需要在main.ts文件中导入，以便子组件可以访问

```js
import React from 'react'
import ReactDOM from 'react-dom'
import './index.css'
import App from './App'
import store from './app/store'
import { Provider } from 'react-redux'

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
)
```

  这里需要`react-redux`提供的`Provider`组件包裹<App>组件

```ts
import { Provider } from 'react-redux'
import { store } from './store.ts'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <Provider store={store}>
    <App />
  </Provider>
)
```

### 创建redux store slice

  添加src/components/Counter/counterSlice.ts 的新文件，在该文件中从 Redux Toolkit 引入 `createSlice` API。

  创建 slice 需要一个字符串名称来标识切片、一个初始 state 以及一个或多个定义了该如何更新 state 的 reducer 函数。slice 创建后 ，我们可以导出 slice 中生成的 Redux action creators 和 reducer 函数。

```ts
import { createSlice } from "@reduxjs/toolkit";

export const countSlice = createSlice({
  name: 'counter',
  initialState: 0,
  reducers: {
    
  }
})
```

  创建slice需要一个CreateSliceOptions类型的对象，该对象有3个必须的参数

* `name`：创建这个slice的名字
* `initial`：初始值
* `reducers`：改变初始值的方法

  完整的样子应该是

```ts
import { createSlice } from '@reduxjs/toolkit'
import type { PayloadAction } from '@reduxjs/toolkit'

export interface CounterState {
  value: number
}

// 初始值
const initialState: CounterState = {
  value: 0,
}

export const counterSlice = createSlice({
  // slice 的名字
  name: 'counter',
  // 初始值放置的位置
  initialState,
  reducers: {
    // 加 1
    increment: (state) => {
      state.value += 1
    },
    // 减 1
    decrement: (state) => {
      state.value -= 1
    },
    // 加上 payload 的值
    incrementByAmount: (state, action: PayloadAction<number>) => {
      state.value += action.payload
    },
  },
})

// 这里使用 es6 的解构赋值之后再导出变量
export const { increment, decrement, incrementByAmount } = counterSlice.actions

// 默认导出 reducer
export default counterSlice.reducer
```

* `extraReducers`

  使用`createReducer()`方式创建reducer

```js
const userInfoSlice = ReduxToolkit.createSlice({
    name: 'userInfo',
    initialState: {name: '张三', age: 18},
    reducers: {},
    extraReducers: (builder) => {
        builder
            .addCase(changeUserNameAction, (state, action) => {
                state.name = action.payload
            })
            .addCase(changeUserAgeAction, (state, action) => {
                state.age = action.payload
            })
            .addDefaultCase((state, action) => {
                return state
            })
    }
})
```



### 将 Slice Reducers 添加到 Store 中

  下一步，我们需要从counter slice中引入 reducer 函数，并将它添加到我们的 store 中。通过在 reducer 参数中定义一个字段，我们告诉 store 使用这个 slice reducer 函数来处理对该状态的所有更新。

  在store.ts文件中添加

```ts
import counterReducer from '../components/Counter/counterSlice'

reducer: {
  counter: counterReducer,
},
```

  完整的store.ts文件

```ts
import { configureStore } from '@reduxjs/toolkit'
import counterReducer from '../components/Counter/counterSlice'

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
})
```

  给 store.ts 添加类型

```ts
// Infer the `RootState` and `AppDispatch` types from the store itself
export type RootState = ReturnType<typeof store.getState>
// Inferred type: {posts: PostsState, comments: CommentsState, users: UsersState}
export type AppDispatch = typeof store.dispatch
```

  `typeof store.getState`获取`store.getState`这个方法的类型，`ReturnType`获取类型中的返回值，也就是说`ReturnType<typeof store.getState>`获取`store.getState`方法的返回值。相当于获取了store的state类型

### 在组件中使用和更新状态

  原来的count组件

```tsx
import { useState } from "react"


export default function Count() {
  const [count, setCount] = useState(0)

  return <>
    <p>count的值 { count }</p>
    <button onClick={() => setCount(count + 1)}>+</button>
    <button onClick={() => setCount(count - 1)}>-</button>
  </>
}
```

  添加count slice，修改count组件

  使用`useSelector()`方法获取redux中的state

  使用`useDispatch()`方法修改redux中的state

```ts
import { useSelector, useDispatch } from 'react-redux'
import { decrement, increment } from './counterSlice'
import { RootState } from '../../store'


export default function Count() {
  const count = useSelector((state: RootState) => state.counter.value)
  const dispatch = useDispatch()

  return <>
    <p>count的值 { count }</p>
    <button onClick={() => dispatch(increment())}>+</button>
    <button onClick={() => dispatch(decrement())}>-</button>
  </>
}
```

  这里dispatch传递需要修改的方法

### API

#### createAction

  RTK 提供了`createAction`,可以帮助我们更方便地编写 action 和 action Creator

```js
import { createAction } from "@reduxjs/toolkit";

const incrementCount = createAction('incrementCount')
const decrementCount = createAction('decrementCount')

console.log(incrementCount(3), decrementCount(2))
```

  执行该action函数并打印，我们将得到两个action对象，对象中默认包含type和payload属性，type的值就是我们传入的action type字符串，payload就是我们传的参数值

![image.png](D:/typora复制的图片/464aae46262f4874b7f1af2c8adbc7b3tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp)

#### createReducer

  `createReducer` 的主要作用是帮助开发者更轻松地创建 Redux 中的 reducer 函数，从而简化代码编写和管理。它提供了一种声明性的方式来定义 reducer，使其更易读、易理解，同时还可以自动处理更新状态的操作。

  使用createReducer创建reducer函数时有两种方式，区别于第二个参数传递的值。createReducer函数接收两个参数，第一个参数为初始state的值，第二个参数可以是个对象或者一个回调函数

```js
const userInfoReducer = createReducer({name: '张三', age: 18}, {
    "CHANGE_USER_NAME": (state, action) => state.name = action.payload,
    "CHANGE_USER_NAME": (state, action) => state.age = action.payload,
})
// 或者
const changeUserNameAction = createAction('CHANGE_USER_NAME')
const changeUserAgeAction = createAction('CHANGE_USER_AGE')

const userInfoReducer = createReducer({name: '张三', age: 18}, {
    [changeUserNameAction]: (state, action) => state.name = action.payload,
    [changeUserAgeAction]: (state, action) => state.age = action.payload,
})
// 或者
const changeUserNameAction = createAction('CHANGE_USER_NAME')
const changeUserAgeAction = createAction('CHANGE_USER_AGE')

const userInfoReducer = createReducer({name: '张三', age: 18}, {
    [changeUserNameAction().type]: (state, action) => state.name = action.payload,
    [changeUserAgeAction().type]: (state, action) => state.age = action.payload,
})
```

 这三种方式设置key都可以，不过推荐使用第二种，最简单而且清晰。并且在这里我们可以看出，我们设置姓名或者年龄时没有像之前那样返回一个新的对象，而是直接给对象的属性赋值`state.name = action.payload`这就是createReducer带来的优势

  **函数形式：**

  回调函数中接收一个构建器`builder`，builder构建器中有三个属性`addCase，addMatcher，addDefaultCase`，他们分别的作用是

* `addCase`：用于添加指定 action 类型的处理逻辑。它接受两个参数：action 类型和处理函数。处理函数会接收当前状态和 action 作为参数，并返回一个更新后的状态对象。
* `addMatcher`：用于根据自定义的匹配函数来添加处理逻辑。它接受两个参数：匹配函数和处理函数。匹配函数会接收 action 作为参数，如果匹配成功，则调用对应的处理函数。
* `addDefaultCase`：用于添加默认的处理逻辑，适用于没有匹配到任何已定义的 action 类型时的情况。它接受一个处理函数作为参数，处理函数会接收当前状态state和 action 作为参数，并返回一个更新后的状态对象。

```js
const changeUserNameAction = createAction('CHANGE_USER_NAME')
const changeUserAgeAction = createAction('CHANGE_USER_AGE')

const userInfoReducer = createReducer({ name: '张三', age: 18 }, (builder) => {
    builder
        .addCase(changeUserNameAction, (state, action) => {
            state.name = action.payload
        })
        .addCase(changeUserAgeAction, (state, action) => {
            state.age = action.payload
        })
        .addMatcher((action) => action.payload === 'whg', (state, action) => {
            state.name = action.payload
        })
        .addDefaultCase((state, action) => {
            return state
        })
})
```

  `addCase()`函数相当于switch里面的case，`addDefaultCase()`函数相当于switch里面的default。

  在addCase中我们第一个参数可以传一个字符串也可以传一个createAction生成的action函数，若传的是action函数，则redux-toolkit内部会自动匹配该action函数返回的type属性。即如上面案例中changeUserNameAction等价于'CHANGE_USER_NAME'

#### createAsyncThunk

  在我们之前的redux中处理异步改变state用的是`redux-thunk`中间件，让我们可以返回一个异步执行的action。在redux-toolkit中封装了该方法，并生成一个新的函数`createAsyncThunk`用来生成异步action。
`createAsyncThunk`接收两个参数：

1. 一个字符串，用作生成的 action types 的前缀
2. 一个 payload creator 回调函数，应该返回一个 Promise。这通常使用 async/await 语法编写，因为 async 函数会自动返回一个 Promise。

  我们使用setTimeout模拟一个异步请求

```javascript
// 模拟异步请求
const simulateApiRequest = (value, delay) => {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve(value)
        }, delay)
    })
}

// 创建异步thunk action
const asyncChangeUserNameAction = createAsyncThunk('asyncChangeUserName', async (value) => {
    const response = await simulateApiRequest(value, 1000)
    return response
})

const userInfoSlice = ReduxToolkit.createSlice({
    name: 'userInfo',
    initialState: { name: '张三', age: 18 },
    reducers: {
        changeUserNameAction(state, action) {
            state.name = action.payload
        },
        changeUserAgeAction(state, action) {
            state.age = action.payload
        },
        changeUserAgeAddTwo: {
            reducer(state, action) {
                state.age = action.payload
            },
            prepare(payload) {
                payload = payload + 2
                return { payload }
            }
        }
    },
    extraReducers: (builder) => {
        builder
            .addCase(asyncChangeUserNameAction.pending, (state, action) => {
                console.log('pending')
            })
            .addCase(asyncChangeUserNameAction.fulfilled, (state, action) => {
                console.log('fulfilled')
                state.name = action.payload
            })
            .addCase(asyncChangeUserNameAction.rejected, (state, action) => {
                console.log('rejected')
            })
    }
})

dispatch(asyncChangeUserNameAction(whg))
```

  我们传递`'asyncChangeUserName'`作为字符串前缀，以及一个调用 API 并返回包含获取数据的 promise 的 payload creator 函数。在内部，`createAsyncThunk` 将生成三个 action creators 和 action types，以及一个在调用时自动 dispatch 这些 actions 的 thunk 函数。在这种情况下，action creators 和它们 types 是：

1. `asyncChangeUserNameAction.pending：userInfo/asyncChangeUserName/pending`
2. `asyncChangeUserNameAction.fulfilled：userInfo/asyncChangeUserName/fulfilled`
3. `asyncChangeUserNameAction.rejected：userInfo/asyncChangeUserName/rejected`

但是，这些 action creators 和 types 是在 createSlice 调用 之外 定义的。我们无法在 createSlice.reducers 中处理它们，因为它们也会生成新的 action types。此时我们需要用上面所介绍的`extraReducers`来处理这些action。

