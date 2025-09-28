# vue3



一、 vue原理

### 	1. vue2原理

> Object.defineProperty()

​		vue2通过Object.defineProperty()方法监听对象类型数据的改变。Object.defineProperty()方法作用是给一个对象添加一个新属性或修改该现有属性，并将该对象返回。对于数组类型的数据vue2通过二次封装数组方法实现拦截。



##### 	1.1 Object.defineProperty()参数

> Object.defineProperty(obj,  prop,  descriptor)

​		obj：需要添加或修改属性的对象(object)。

​		prop：需要添加或修改该对象的属性名是什么(一般为string)。

​		descriptor：给添加或修改的属性定义属性描述符(object)。



######  	1.1.1 descriptor

​		descriptor为一个对象，具体值有6个

​		**(1) configurable **

​			configurable值默认为false，表示该对象的属性不可被删除。

```javascript
	const obj = {
    a: 100
  }；
  
  console.log(obj.a)  // 100
  delete obj.a  // true(删除obj对象中的a属性)
  console.log(obj.a)  // undefined

	const obj2 = {
    b: 200
  }
  
  Object.defineProperty(obj2, 'b', {
    configurable: false
  })
  
  console.log(obj2.b)  // 200
	delete obj2.b  // false(删除obj2对象中的b属性)
	console.log(obj2.b)  // 200
```

> delete xxx 删除某个值时，成功返回true，失败返回false



​		**(2) enumerable**

​			enumerable值默认为false，表示对象的属性不可被枚举。

>      不可枚举的属性是不能被for...in等一些遍历对象的方法获取(不可枚举你可以简单的认为是不参加遍历)

```javascript
  const obj = {
    a: 100,
    b: 200
  };
  
	for (const i in obj) {
    console.log(obj[i])  // 第一次输出100，第二次输出200
	};

	Object.defineProperty(obj, 'a', {
    enumerable: false
  });

	for (const i in obj) {
    console.log(obj[i])  // 第一次输出200
	};
```



​		**(3) value**

​			value值默认为undefined，表示对象的属性的值为undefined。

```javascript
	const obj = {
    b: 100
  };
	
	Object.defineProperty(obj, 'a', {});

	console.log(obj.b);  // 100

	Object.defineProperty(obj, 'b', {
    value: 200
  });

	console.log(obj.a);  // undefined
	console.log(obj.b);  // 200
```



​		**(4) writable**

​			writable值默认为false，表示对象的属性的值不可被修改。

```javascript
	const obj = {
    a: 100,
    b: 200
  };
  
  Object.defineProperty(obj, 'a', {
    writable: false
  });

	obj.a = 300;
	obj.b = 300;
	console.log(obj.a);  // 100
	console.log(obj.b);  // 300
```



***  (5) get()**

​		get()是一个函数，对象属性的getter函数。当访问对象的属性时会调用get()，该函数不需要传递参数，且函数的返回值会作为访问的结果。

```javascript
	const obj = {
    a: 100,
    b: 200,
    c: 300
  };

	console.log(obj.a);  // 100
	console.log(obj.b);  // 200
	console.log(obj.c);  // 300

	Object.defineProperty(obj, 'a', {
    get(){
      return '访问了a属性'；
    }
  })

	Object.defineProperty(obj, 'b', {
    get(){
      return 400；
    }
  })

	Object.defineProperty(obj, 'c', {
    value: 400,
    get(){
      return '访问了b属性'；
    }
  })

	console.log(obj.a);  // '访问了a属性'
	console.log(obj.b);  // 400
	console.log(obj.c);  // 报错
```

​		当有人==访问==对象的属性的值时，当前对象属性的getter函数会被调用，getter函数的返回值会作为访问的结果。当descriptor(属性描述符)同时出现了==value、get()== 或 ==writable 、set()==时会报错。

> ==get(){}== 是Es6中新增的语法，相当于 ==get : function () {}==



  ***  (6) set()**

​		set()是一个函数，对象属性的setter函数。当有人==修改==对象属性的值时，对象属性的set()方法会被调用。该函数接收一个参数，函数返回值没有作用。

```javascript
	const obj = {
    a: 100,
    b: 200,
    c: 300
	};

	obj.a = 200;
	console.log(obj.a);  // 200

	Object.defineProperty(obj, 'b', {
    set(value){
      console.log(value)
      return value + 100;
    }
  })

	obj.b = 300;
	// set()中value值为 300
	console.log(obj.b);  // undefined

	let num = 500;
	Object.defineProperty(obj, 'c', {
    get(){
      return num
		},
    set(value){
      num += value
    }
  })
	obj.c = 200;
	console.log(obj.c);  // 700
```

​		为什么==console.log(obj.b)==为undefined？因为set()方法的返回值没有作用，而==console.log(obj.b)==相当于在访问obj中的b属性，由于没有定义get()，默认返回undefined。



​		**7. 注意事项**

1. set() 得与 get()一起使用。

2. 当使用Object.defineProperty()添加一个新属性时，第三个参数(属性描述符)不传==configurable== 、==enumerable==、==writable==默认为==false==。

   ```javascript
   	const obj = {};
   	obj.a = 1;
   	//相当于：
     Object.defineProperty(obj, "a", {
       value: 1,
       writable: true,
       configurable: true,
       enumerable: true
     });

   	Object.defineProperty(o, "b", { value : 1 });
     // 相当于：
     Object.defineProperty(o, "b", {
       value: 1,
       writable: false,
       configurable: false,
       enumerable: false
     });
   ```

3. 继承方面，还没研究后面在研究



#### 2. 原理

​		通过Object.defineProperty()监听Vue中的数据、当别人修改时Vue的data时，触发Vue的data的set()方法，通过set()修改数据并更新html模板



### 2. vue3 原理

​		通过js内置的构造函数Proxy实现数据代理。

```javascript
	const objProxy = {
    name: '张三',
    age； 18
  }；
  
	const obj = new Proxy(objProxy, {});  // 实现对objProxy的代理
```

​			

#### 	1. Proxy

​		js内置构造函数，通过new Proxy()调用。

​	

##### 		1.1  参数

​		Proxy接受两个参数

> const obj = new Proxy(obj, option)

​		obj：需要代理的对象。

​		options：配置对象。



###### 		1.1.1  options

​		options为一个对象，配置项有三个。



​		**(1) get(target, propName)**

​			当你访问代理对象的属性时，get()方法会被调用。get()方法接受2个参数，target为new Proxy(==obj==, options)时传入的第一个参数(==obj==)，propName为你所访问的属性。函数的返回值为你访问的结果。

```javascript
	const objProxy = {
    name: '张三',
    age: 18
  }
  
  const obj = new Proxy(objProxy, {
    get(target, propName){
			console.log(target, propName);
      return target[propName]
    }
  })
  
  console.log(obj.name);
	// console.log(target, propName)打印出 objProxy、'name', 并返回张三
	console.log(obj.age);
	// console.log(target, propName)打印出 objProxy、'age', 并返回18
  
```

> 由于propName为字符串，所以得通过target[propName]获取target的属性值



​		**(2) set(target, propName, value)**

​		当你修改代理对象的属性时，set()方法会被调用。set()方法接受三个参数，target为new Proxy(==obj==, options)时传入的第一个参数(==obj==)，propName为你所修改的属性，value为你修改的值。

```javascript
	const objProxy = {
    name: '张三',
    age: 18
  }
  
  const obj = new Proxy(objProxy, {
    set(target, propName, value){
			console.log(target, propName, value);
    }
  })
  
  obj.name = '李四';
  // console.log(target, propName， value)打印出 objProxy、'name'、李四
  obj.age = 20;
  // console.log(target, propName， value)打印出 objProxy、'age'、20
```

​	

​		**(3) deleteProperty(target, propName)**

​		当你删除代理对象的属性时，deleteProperty()方法会被调用。deleteProperty()方法接受两个参数，target为new Proxy(==obj==, options)时传入的第一个参数(==obj==)，propName为你所删除的属性。==函数的返回值为true时，才会删除属性。==

```javascript
	const objProxy = {
    name: '张三',
    age: 18
  }
  
  const objProxy2 = {
    name: '李四',
    age: 20
  }
  
  const obj = new Proxy(objProxy, {
    deleteProperty(target, propName){
			console.log(target, propName);
    }
  })
  
  const obj2 = new Proxy(objProxy2, {
    deleteProperty(target, propName){
			console.log(target, propName);
      return 100
    }
   })
  
  console.log(delete obj.name);  // false
  // console.log(target, propName)打印出 objProxy、'name'
	console.log(delete obj.age);  // false
	// console.log(target, propName)打印出 objProxy、'age'

	console.log(delete obj2.name);  // true
	// console.log(target, propName)打印出 objProxy、'name'
```

​		deleteProperty()方法的返回值为真才会删除属性，没有返回值默认为undefined。但是写100，true不合适，所以deleteProperty()方法中可以return delete target[PropName]

> deleteProperty(){
>
> ​	return delete target[PropName]
>
> }

​		delete target[PropName]的返回值为Boolean，删除成功返回true，deleteProperty()的返回值为true。失败返回false，deleteProperty()的返回值为false·。



#### 	2. Reflect

​		vue3通过get()、set()、deleteProperty()实现对数据的监听。而对数据的添加、修改、删除不是直接通过obj.prop、delete obj.prop，而是通过Reflect。Reflect为js内置方法。

​		**(1) Reflect.get(obj, propName)**

​		读取数据通过Reflect.get()方法读取，Reflect.get(obj, propName)接受两个参数，obj所读取数据的对象，propName所读取对象身上的属性名(==传入的值为一个字符串==)。

```javascript
	const obj = {
    name: '张三',
    age: 18
  }
  
  console.log(Reflect.get(obj, 'name'));  // '张三'
	console.log(Reflect.get(obj, 'age'));  // 18
```

​		**(2) Reflect.set(obj, propName, value)**

​		修改数据通过Reflect.set()修改，Reflect.set(obj, propName, value)接受三个参数，obj所修改数据的对象，propName所修改对象身上的属性名(==传入的值为一个字符串==)，value为修改的值。修改成功函数返回true。

```javascript
	const obj = {
    name: '张三',
    age: 18
  }

  console.log(Reflect.set(obj, 'name', '李四'));  // true
	console.log(obj.name);  // '李四'
	console.log(Reflect.set(obj, 'age', 20));  // true
	console.log(Reflect.get(obj, 'age'))  // 20
```

​		**(3) Reflect.deleteProperty(obj, propName)**

​		删除数据通过Reflect.deleteProperty()方法删除，Reflect.deleteProperty(obj, propName)接受两个参数，obj所删除数据的对象，propName所删除对象身上的属性名(==传入的值为一个字符串==)。删除成功返回true。

```javascript
	const obj = {
    name: '张三',
    age: 18
  }
  
  console.log(Reflect.deleteProperty(obj, 'name'));  // true
	console.log(Reflect.deleteProperty(obj, 'age'));  // true
	console.log(obj)  // {}
```

 

Reflect这么麻烦为什么vue3使用 Reflect ？

​		因为ECMAScript组织正在将对象上所有的方法移植到 Reflect 身上

 Reflect 有什么作用 ？

```javascript
	const obj = {};
	
	Object.defineProperty(obj, 'a', {
    get(){
      return 100
    }
  })

	console.log(1)

	Object.defineProperty(obj, 'a', {
    get(){
      return 200
    }
  })

	console.log(2)

	// 控制台输出1， 然后报错
```

```javascript
	const obj = {};
	
	const result1 = Reflect.defineProperty(obj, 'a', {
    get(){
      return 100
    }
  })
	
  console.log(result1)
	console.log(1)

	const result2 = Reflect.defineProperty(obj, 'a', {
    get(){
      return 200
    }
  })
	
	console.log(result2)
	console.log(2)

	// 控制台输出 true, 1, false, 2
```

​		当出现一些错误时，使用Object方法直接报错，程序不往下执行；而Reflect不会报错，而是将有问题的代码返回false。



### 	3.  setup

#### 1. setup() 注意点

##### 	1.1 this

​		setup()函数执行时机比beforeCreate()早，所以this为undefined。

##### 	1.2 生命周期

​		setup()中可以使用的生命周期

​		**(1) onBeforeMount()**

​			在实例挂在之前调用

​		**(2) onMounted()**

​			在实例挂载之后调用，可以访问dom

​		**(3) onBeforeUpdate()**

​			组件数据更新之前调用

​		**(4) onUpdated()**

​			组件数据更新之后调用

​		**(5) onBeforeUnmount**

​			组件卸载(销毁)之前调用

​		**(6) onUnmounted**

​			组件卸载(销毁)之后调用

​		**(7) onActivated**

​			被 keep-alive 缓存的组件激活时调用

​		**(8) onDeactivated**

​			被 keep-alive 缓存的组件停用时调用

​		**(9) onErrorCaptured(新增)**

​			当捕获一个来自子孙组件的错误时被调用

​		**(10) onRenderTracked(新增)**

​			跟踪虚拟 DOM 重新渲染时调用

​		**(11) onRenderTriggered(新增)**

​			当虚拟 DOM 重新渲染被触发时调用

##### 	1.3 setup() 接收参数

​		setup()函数被调用时，接受两个参数。

###### 		1. props

​			父组件向子组件传递prop时，子组件可以通过setup()中的第一个参数props接收。props为一个对象，包含了父组件向子组件传递的prop。

###### 		2. context

​			setup()函数的上下文。context为一个对象，里面包含三个属性。

​		**(1) attrs**

​			作用类似于this.$attrs，用于在setup()函数中接收父组件向子组件传递的prop，但子组件没有接收的prop

​		**(2) emit**

​			用于在setup()中触发父组件自定义事件。在vue3中触发自定义事件时，得用emits选项说明该事件是自定义事件，否则vue3会警告。

​		**(3) slots**

​			作用类似于this.$slots，用于接收父组件向子组件传递的，但子组件没有使用的插槽(该值为VNode)



#### 		2. 组合式api

##### 			1. ref() 函数

​		通过ref()创建基本数据类型的响应式引用对象

```javascript
	setup () {
		const name = ref(‘张三’);

		const changeName = (value) => {
    	name.value = value
  	}

    return {
      name,
      changeName
    }
  }
```

​		通过ref()函数创建的响应式数据，在修改时需要通过 ==.value== 修改，如修改name值，通过name.value修改。

​		通过ref()创建复杂数据类型的响应式引用对象

```javascript
	setup () {
    const obj = ref({
      name: '张三',
      age； 18,
      hobby: {
        a: '打游戏'
      }
    });

    const changeName = (value) => {
      obj.value.name = value
    }

    const changeHobby = (value) => {
      obj.value.hobby.a = value
    }

    return {
      obj,
      changeobj
    }
  }
```

​		通过ref()函数创建的复杂数据类型的响应式数据，在修改时需要通过 ==.value== 修改，如修改hobby值，通过obj.value获取对象，再修改对象的属性值修改，obj.value.hobby.a 。

​		ref()函数创建的响应式引用对象，当传递的是基本数据类型，ref()内部使用对象的截取器（属性的get()和set()）实现响应式。当传递的是复杂数据类型，ref()内部使用Proxy实现响应式数据。

​		

##### 	2. reactive() 函数

​		通过reactive()创建复杂数据类型的响应式数据，==reactive()创建不了基本数据类型的响应式数据==

```javascript
	const person = reactive({
    name: '张三',
    age: 18,
    hobby: {
      a: '打游戏'
    }
  })
  
  const changePerson = (name, age，hobby) => {
    person.name = name;
    person.age = age;
    person.hobby.a = hobby;
  }
  
  return {
    person
  }
```

​		通过reactive()创建的响应式数据不用==.value==获取，直接修改就可以了



##### 	3. ref() 与 reactive() 对比

1. ref()基本上用于定义==基本数据类型==的响应式数据，reactive()用于定义==复杂数据类型==的响应式数据。
2. ref()可以定义==基本数据类型==的响应式数据和==复杂数据类型==的响应式数据，reactive()只能定义==复杂数据类型==的响应式数据。
3. ref()通过==Object.defineProperty()==进行数据劫持，reactive()通过==Proxy==进行数据代理。(当ref()接受的参数是复杂数据类型，ref()内部会求助于reactive()，对参数进行响应式处理)
4. 在修改ref()的数据时，需要通过==.value==修改(html模板中不需要)。reactive()不需要(html模板中不需要)



##### 	4. computed() 计算属性

​		在vue3的setup()中使用计算属性，通过computed()函数使用。

​		computed()函数接收一个函数作为参数。

```javascript
	setup(){
    const person = reactive({
      firstName: '张',
      lastName: '三'
    })
    
    person.fullName = computed(() => {
      return person.firstName + person.lastName
    })
    
    return {
      person
    }
  }
```

​		用reactive()定义的数据是响应式的，可以直接在person身上添加一个响应式属性，该属性是一个计算属性返回的值

```html
  姓: <input type="text" v-model="person.firstName">
	名: <input type="text" v-model="person.lasttName">
	<span> {{ person.fullName }} </span>
```

​		在输入框中输入值，span标签中的fullName跟着改变

​		上面是简写形式，下面为完整形式，可以修改fullName的值，firstName与lastName跟着改变，简写形式只有get()方法。完整形式有get()和set()，此时==computed()方法传递的参数为一个对象==，不是函数。

```javascript
	setup(){
    const person = reactive({
      firstName: '张',
      lastName: '三'
    })
    
    person.fullName = computed({
      get(){
        return person.firstName + person.lastName;
      },
      set(value){
        const nameArr = value.spilt('-');
        person.firstName = nameArr[0];
        person.lastName = nameArr[1];
      }
    })
    
    return {
      person
    }
  }
```

```html
  姓: <input type="text" v-model="person.firstName">
	名: <input type="text" v-model="person.lasttName">
	<span> {{ person.fullName }} </span>
	姓名: <input type="text" v-model="person.fullName">
```

​		由于姓有复姓，名也有多个，所以输入全名时用 ‘-’ 分开，否则测试时代码会报错。



##### 	5. watch() 侦听器

​		在vue3的setup()函数中使用侦听器，通过watch()函数使用。

​		watch()函数使用时传递2个参数，参数一侦听的对象， 参数二函数(==该函数接收2个参数，参数一newValue，参数二oldValue==)。当侦听的对象发生改变时，watch()会自动调用参数二的函数。

```javascript
	setup () {
    const num = ref(0);
    
    watch(num, (newValue, oldValue) => {
      console.log(newValue, oldValue)
    })
    
    return {
      num
    }
  }
```

```html
	<div> {{ num }} </div>
	<button @click="num++">点我num+1</button>
```

​		第一次点击输出1，0；第二次点击输出2，1。可见newValue是改变后的值，oldValue是改变之前的值。

​		watch()侦听多个ref()数据。

```javascript
	setup () {
    const num = ref(0);
    const name = ref('张三');
    
    watch([num, name], (newValueArr, oldValueArr) => {
      console.log(newValueArr, oldValueArr);
    })

    return {
      num,
      name
    }
  }
```

```html
	<div> {{ num }} </div>
	<button @click="num++" id="btn1">点我num + 1</button>
	<div> {{ name }} </div>
	<button @click="name += '!'" id="btn2">点我name + !</button>
```

​		当点击btn1时，控制台打印[1, ‘张三’]，[0, ‘张三’]；再点击一次控制台打印[2, ‘张三’]，[1, ‘张三’]；继续点击btn2时，控制台打印[2, ‘张三!’]，[2, ‘张三’]；再点击btn2，控制台打印[2, ‘张三!!’], [2, ‘张三!’]

​		newValueArr，oldValueArr都是数组，newValueArr保存改变后的值，oldValueArr保存改变之前的值。

​		当watch()函数传递第三个参数时，该参数为一个配置对象。

```javascript
	setup () {
    const num = ref(0);
    
    watch(num, (newValue, oldValue) => {
      console.log(newValue, oldValue)
    }, {
      immediate: true,
      deep: true
    })
    
    return {
      num
    }
  }
```

​		immediate: true页面初始化时函数调用一次，deep: true开启深度监视。

​		watch()侦听reactive()创建的对象。

```javascript
	setup() {
    const person = reactive({
      age: 18
    });

    watch(person, (newValue, oldValue) => {
      console.log(newValue, oldValue);
    })

    return {
      person
    }
  }
```

```html
  <div> {{ person.age }} </div>
  <button @click="person.age++">点击</button>
```

​		当点击按钮时，person.age++，watch()侦听到person的改变，触发函数，控制台打印出newValue，oldValue。但newValue与oldValue一致。这是vue3的问题。ref({})也会出现这个问题。

​		watch()侦听强制开启深度侦听，deep：false无效。

​		watch()默认参数一只能侦听ref，reactive，array类型的数据，如果要侦听reactive()创建对象中的某个属性，需要将watch()第一个参数变为函数，函数的返回值为侦听的对象。

```javascript
	setup() {
    const person = reactive({
      age: 18,
      a: {
        b: 20
      }
    });

    watch(() => person.a.b, (newValue, oldValue) => {
      console.log(newValue, oldValue);
    })

    return {
      person
    }
  }
```

> ()=>person.a.b 箭头函数简写形式

​		如果要侦听reactive()创建对象中的某些属性，需要将watch()第一个参数变成数组，数组中保存函数，函数的返回值为侦听对象

```javascript
	setup() {
    const person = reactive({
      age: 18,
      a: {
        b: 20
      }
    });

    watch([() => person.age, () => person.a.b], (newValueArr, oldValueArr) => {
      console.log(newValueArr, oldValueArr);
    })

    return {
      person
    }
  }
```

​		如果侦听reactive()创建对象中的某个属性，该属性是一个对象时，则需要deep：true

```javascript
	setup() {
    const person = reactive({
      age: 18,
      a: {
        b: 20
      }
    });

    watch(person.a, (newValueArr, oldValueArr) => {
      console.log(newValue, oldValue);
    })

    return {
      person
    }
  }
```

```html
  <div> {{ person.a.b }} </div>
  <button @click="person.a.b++">点击</button>
```

​		此时点击按钮页面发生变化，但控制台不打印数据，得将deep修改为true



##### 	6. watchEffect()

​		watchEffect()函数作用相当于计算属性加侦听器的效果，传递一个函数做为参数。当函数中使用的响应式数据发生变化时，函数会被调用。

```javascript
	setup() {
    const person = reactive({
      age: 18,
      a: {
        b: 20
      }
    });

    watchEffect(() => {
      const result = person.a.b
    })

    return {
      person
    }
  }
```

​		当b发生变化时，watchEffect()所传递的函数会被调用，可以侦听多个值。

​		watchEffect()方法传入的函数还可以接收一个参数，该参数是一个函数

##### 	7. toRef()

​		创建一个ref对象，其value值指向另一个对象的的某个属性。说直白点，就是将一个对象的属性变成ref对象。

​		toRef()接收两个参数，参数一对象，参数二对象的属性名。

```javascript
	setup() {
    const person = reactive({
      age: 18,
      a: {
        b: 20
      }
    });

    return {
      age: toRef(person, 'age'),
      b: toRef(person.a, 'b')
    }
  }
```

```html	
	<div> {{ age }} </div>
	<button @click="age++" id="btn1">点我numage++</button>
	<div> {{ b }} </div>
	<button @click="b++" id="btn2">点我b++</button>
```

​		在html模板中就不需要person.a.b，可以直接修改b的值



##### 	8. toRefs()

​		toRefs()是将一个对象的所有属性，转化成ref对象。

​		toRef()是将对象的某个属性转化成ref对象，toRefs()是一个对象的所有属性转化成ref对象(浅层)。

```javascript
	setup() {
    const person = reactive({
      age: 18,
      a: {
        b: 20
      }
    });

    return {
      ...toRefs(person)
    }
  }
```

```html
	<div> {{ age }} </div>
	<button @click="age++" id="btn1">点我age++</button>
	<div> {{ a.b }} </div>
	<button @click="a.b++" id="btn2">点我a.b++</button>
```

​		由于toRefs()转化成的ref对象是浅层的，所有person里的a是ref对象，person.a.b并不是ref对象。



##### 	9. shallowReactive()

​		shallowReactive()只生成浅层次的响应式对象。

```javascript
	const person = shallowReactive({
    name: '张三',
    age: 18,
    hobby: {
      a: '打游戏'
    }
  })
  
  return {
    person
  }
```

```html
	<div> {{ person.age }} </div>
	<button @click="person.age++" id="btn1">点我age++</button>
	<div> {{ person.name }} </div>
	<button @click="person.name += '!'" id="btn2">点我name改变</button>
	<div> {{ person.hobby.a }} </div>
	<button @click="person.hobby.a += '!'" id="btn1">点我a改变</button>
```

​		点击三个按钮，a没有发生改变。shallowReactive只考虑对象的第一层响应式数据。



##### 	10. shallowRef()

​		当shallowRef()接收参数为基本数据类型时，ref()与shallowRef()没有区别，但当传入数据是复杂数据类型时，shallowRef()不考虑生成响应式对象。

```javascript
	setup () {
		const person1 = ref({
      age: 18
    });
    
    const person2 = shallowRef({
      age: 18
    })

    return {
			person1,
      person2
    }
  }
```

```html
	<div> {{ person1.age }} </div>
	<button @click="person1.age++" id="btn1">点我person1.age</button>
	<div> {{ person2.age }} </div>
	<button @click="person2.age++" id="btn1">点我person2.age</button>
```

​		点击第二个按钮时，页面不发生变化。



##### 	11. readonly()

​		readonly()方法接收一个响应式数据，使响应式数据只可读，不可更改。

```javascript
	let person = reactive({
    name: '张三',
    age: 18,
    hobby: {
      a: '打游戏'
    }
  })
  
  person = readonly(person)
  
  return {
    person
  }
```

```html
	<div> {{ person.age }} </div>
	<button @click="person.age++" id="btn1">点我age++</button>
	<div> {{ person.name }} </div>
	<button @click="person.name += '!'" id="btn2">点我name改变</button>
	<div> {{ person.hobby.a }} </div>
	<button @click="person.hobby.a += '!'" id="btn1">点我a改变</button>
```

​		点击按钮页面不更改，且数据不发生变化。



##### 	12. shallowReadonly()

​		shallowReadonly()方法接收一个响应式数据，使响应式数据第一层只可读，不可更改。

```javascript
	let person = reactive({
    name: '张三',
    age: 18,
    hobby: {
      a: '打游戏'
    }
  })
  
  person = shallowReadonly(person)
  
  return {
    person
  }
```

```html
	<div> {{ person.age }} </div>
	<button @click="person.age++" id="btn1">点我age++</button>
	<div> {{ person.name }} </div>
	<button @click="person.name += '!'" id="btn2">点我name改变</button>
	<div> {{ person.hobby.a }} </div>
	<button @click="person.hobby.a += '!'" id="btn1">点我a改变</button>
```

​		点击按钮1、按钮2页面和数据不发生改变；点击按钮3页面和数据发生改变。



##### 	13. toRaw()

​		将一个响应式数据变为普通数据。

```javascript
	const person = reactive({
    name: '张三',
    age: 18,
    hobby: {
      a: '打游戏'
    }
  })
  
  const showRawPerson = () => {
    const p = toRaw(person);
    console.log(p)
  }
  
  return {
    person,
    showRawPerson
  }
```

```html
	<button @click="showRawPerson">点我</button>
```

​		控制台输出的对象不再是Proxy对象，而是源对象(一个普通的对象)。

​		toRaw()只能处理reactive()创建的响应式对象。ref()不行。



##### 	14. markRaw()

​		标记一个对象，使其永远不会成为响应式对象。

```javascript
	const person = reactive({
    name: '张三',
    age: 18,
    hobby: {
      a: '打游戏'
    }
  })
  
  const addProp = () => {
    const job = {salary: 20}
    person.job = markRaw(job)
  }
  
  return {
    person,
    addProp
  }
```

```html
	<button @click="addProp">点我</button>
```

​		应用场景：第三方库或渲染一个不可变的列表



##### 	15. customRef()

​		创建一个自定义的ref。

```javascript
	setup () {
		const myRef = (value) => {
      let timer
      return customRef((track, trigger) => {
        return {
          get () {
            track() // 通知vue追踪value的变化
            return value
          },
          set (newValue) {
            clearTimeout(timer)
            timer = setTimeout(() => {
              value = newValue
            	trigger() // 通知vue更新模板
            }, 1000)
          }
        }
      })
    }
    
    const num = myRef(0)
    
    return {
      num
    }
  }
```

```html
	<input type="text" v-model="num">
	<div> {{ num }} </div>
```

​		创建自定义ref时，需要return customRef()。

​		customRef()接收一个函数做为参数，这个函数需要return一个对象，对象中有get()和set()。

​		当模板解析时，customRef()回调函数中的 return 的对象中get()方法会被调用，模板中用到几次自定义创建的ref，get()就调用几次，get()方法return的值，为模板解析的值。当修改自定义ref的值时，set()会被调用，接收一个参数。

​		虽然修改了num(自定义ref)的值，但是模板没有更新，这是因为你得去手动更新模板。

​		如何通知vue更新模板？ 调用customRef()的回调函数的参数trigger()，当trigger()被调用时，通知vue更新模板。

​		虽然通知了vue更新模板，但是页面还是没有变化，这是因为你得通知vue追踪num的变化。

​		如何通知vue追踪num的变化?  调用customRef()的回调函数的参数track()，当track()被调用时，vue会自动追踪num的变化。



##### 	16. isRef()、isReactive()、isReadonly()、isProxy()

​		isRef：检查一个值是否是ref对象

​		isReactive： 检查一个对象是否是reactive所创建的代理

​		isReadonly： 检查一个对象是否是readonly所创建的只读代理

​		isProxy：检查一个对象是否是reactive或readonly所创建的代理

​		返回值都是布尔值。

```javascript
	setup () {
    const num = ref(0);
    const person = reactive({
      age: 18
    });
    const person2 = readonly(person);
    
    console.log(isRef(num))  // true
    console.log(isReactive(person))  // true
    console.log(isReadonly(person2))  // true
    console.log(isProxy(person))  // true
    console.log(isProxy(num))  // false
  }
```



### 4. vue3语法

#### 	1. 插值表达式

​		在vue3的模板中，可以使用 {{ 变量 }} 的形式渲染模板。

```vue
<template>
  <div>{{ num }}</div>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const num = ref(0)

    return {
      num
    }
  }
}
</script>
```

​		在插值表达式中可以写js语法。

```vue
<template>
  <div>{{ num++ }}</div>
	<div>{{ num * Math.PI }}</div>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const num = ref(0)

    return {
      num
    }
  }
}
</script>
```

​		不推荐这么写，可以使用计算属性代替。

#### 2. 指令

```vue
  <template>
    <p v-text="username"></p>
    <div v-text="num"></div>
		<div v-text="msg"></div>
  </template>

  <script>
    import {ref} from 'vue';

    export default {
      name: 'App',

      setup () {
        const username = ref('张三')
        const num = ref(0)
        const msg = ref('<h3 style="color: red">hello world</h3>')

        return {
          username,
          num,
          msg
        }
      }
    }
  </script>
```

​		详细跳转[vue3指令](#4. vue3指令)

#### 3. class与style绑定

##### 	1. class

###### 		1.1 class对象语法

```vue
<template>
  <div :class="{ color:isColor, active : isActive }">class对象语法测试</div>
  <div class="background" :class="{ color : isColor}">动态添加的class可以和原有的class一起使用</div>
  <button @click="changeColor">点击切换类名</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const isColor = ref(true)
    const isActive = ref(true)
    const changeColor = () => {
      isColor.value = !isColor.value
    }

    return {
      isColor,
      isActive,
      changeColor
    }
  }
}
</script>

<style>
  .background {
    color: #000;
    background-color: springgreen;
  }

  .color {
    color: pink;
  }

  .active {
    font-size: 30px;
    font-weight: 600;
  }
</style>
```

​		对于class的对象操作，vue3是通过操作类名的添加和删除，来实现class的对象操作。

​		动态添加的class可以和原有的class一起使用，两个类名如果都添加相同样式，看谁的css权限高；如果css权限一样高，看类名的书写顺序(就近原则)。

###### 		1.2 class对象语法使用计算属性

​		对于class的对象写法，可以使用计算属性来实现，计算属性return的一定是对象。

```vue
<template>
  <div :class="classComputed">class对象语法测试</div>
  <div class="background" :class="classComputed">动态添加的class可以和原有的class一起使用</div>
  <button @click="changeColor">点击切换类名</button>
</template>

<script>
import {computed, ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const isColor = ref(true)

    const classComputed = computed(() => {
      return {
        color: isColor.value,
        active: true
      }
    })

    const changeColor = () => {
      isColor.value = !isColor.value
    }

    return {
      classComputed,
      changeColor
    }
  }
}
</script>

<style>
  .color {
    color: pink;
  }

  .background {
    color: #000;
    background-color: springgreen;
  }


  .active {
    font-size: 30px;
    font-weight: 600;
  }
</style>
```

​		computed计算属性return的值一定是对象，而对象的属性为你要操作的class类名，且属性值一定是一个响应式数据。

###### 		1.3 class数组语法

​		我们可以把一个数组传给 ==:class==。

```vue
<template>
  <div :class="classArray">calss数组语法</div>
  <button @click="changeClass">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const classArray = ref(['color', 'background', 'active'])

    const changeClass = () => {
      classArray.value[0] = ''
    }

    return {
      classArray,
      changeClass
    }
  }
}
</script>

<style>
  .color {
    color: pink;
  }

  .background {
    background-color: springgreen;
  }

  .active {
    font-size: 30px;
    font-weight: 600;
  }
</style>
```

​		还可以分开来写

```vue
<template>
  <div :class="[calssArrayColor, calssArrayActive, calssArrayBackground]">calss数组语法</div>
  <button @click="changeClass">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const calssArrayColor = ref('color')
    const calssArrayActive = ref('active')
    const calssArrayBackground = ref('background')

    let flag = true

    const changeClass = () => {
      calssArrayColor.value = flag ? '' : 'color'
      flag = !flag
    }

    return {
      calssArrayColor,
      calssArrayActive,
      calssArrayBackground,
      changeClass
    }
  }
}
</script>

<style>
  .color {
    color: pink;
  }

  .background {
    background-color: springgreen;
  }

  .active {
    font-size: 30px;
    font-weight: 600;
  }
</style>
```

​		可以通过三元表达式来实现class的切换

```vue
<template>
  <div :class="[isActive ? calssArrayColor : calssArrayBackground]">calss数组语法</div>
  <button @click="changeClass">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const isActive = ref(true)
    const calssArrayColor = ref('color')
    const calssArrayBackground = ref('background')

    const changeClass = () => {
      isActive.value = !isActive.value
    }

    return {
      isActive,
      calssArrayColor,
      calssArrayBackground,
      changeClass
    }
  }
}
</script>

<style>
  .background {
    background-color: springgreen;
  }

  .color {
    color: pink;
  }
</style>
```

​		在数组中还可以嵌套class的对象语法。

```vue
<template>
  <div :class="[{background: isBackground}, calssArrayColor]">calss数组语法</div>
  <button @click="changeClass">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const isBackground = ref(true)
    const calssArrayColor = ref('color')

    const changeClass = () => {
      isBackground.value = !isBackground.value
    }

    return {
      isBackground,
      calssArrayColor,
      changeClass
    }
  }
}
</script>

<style>
  .background {
    background-color: springgreen;
  }

  .color {
    color: pink;
  }
</style>
```

###### 		1.4 组件中使用class

​		对于组件，class的对象语法和数组语法都不会覆盖原有的class，使用方法没有变化

```vue
<template>
  <Child :class="{ color: isColor }"></Child>
  <button @click="isColor = !isColor">点击</button>
</template>

<script>
import {ref} from 'vue';
import Child from './components/Child.vue';

export default {
  components: { Child },
  name: 'App',

	setup () {
    const isColor = ref(true)

    return {
      isColor
    }
  }
}
</script>

<style>
  .color {
    color: red;
  }
</style>
```

​		对于子组件有多个根元素，则在想要添加类名的根元素使用$attrs.class

​	

##### 	2. style

###### 		1. 对象语法

​		style的对象语法看起来像css的写法，但style的对象写法其实是js对象。

```vue
<template>
  <div :style="{ color: 'red', backgroundColor: 'skyblue' }">style对象语法</div>
</template>
```

​		可以直接绑定到一个对象，这样模板看起来更加的清晰，简洁。

```vue
<template>
  <div :style="styleObject">style对象语法</div>
</template>

<script>
import { reactive } from '@vue/reactivity'

export default {
  name: 'App',

	setup () {
    const styleObject = reactive({
      color: 'red',
      backgroundColor: 'skyblue'
    })

    return {
      styleObject
    }
  }
}
</script>
```

###### 		2. 数组语法

```vue
<template>
  <div :style="[styleObject, styleObject2]">style对象语法</div>
</template>

<script>
import { reactive } from '@vue/reactivity'

export default {
  name: 'App',

	setup () {
    const styleObject = reactive({
      color: 'red',
      backgroundColor: 'skyblue'
    })

    const styleObject2 = reactive({
      fontSize: '30px'
    })

    return {
      styleObject,
      styleObject2
    }
  }
}
</script>
```

​		将多个style样式对象放置在数组中。

##### 	3. 样式冲突

​		在父组件定义的样式会影响到子组件，子组件样式也会影响到父组件样式。

​		解决方法，在vue的<style>标签中使用scoped属性。

```vue
<style scoped>

</style>
```

​		父组件和子组件样式之间不会产生冲突。

​		由于<style>标签中使用scoped属性，但如果想在父组件对子组件添加样式，vue3中可以使用样式穿透==:deep()==

```vue
<style scoped>
  :deep(.child) {
		color: red
  }
</style>
```

​		让子组件的className为child的，添加字体为红色。



#### 4. 模板引用

​		在HTML模板中，给一个元素添加ref属性，在mounted生命周期钩子中，可以获取到dom元素。

```vue
<template>
  <div ref="div">模板引用</div>
</template>

<script>
import { ref } from '@vue/reactivity';
import { onMounted } from '@vue/runtime-core';

export default {
  name: 'App',

  setup() {
    const div = ref(null)
    onMounted(() => {
      console.log(div.value);
    })

    return {
      div
    }
  }

}
</script>
```

​		使用ref声明的对象与模板中元素绑定ref的值一致，否则获取不到dom元素



### 5. vue3指令

#### 	1. 内置指令

##### 		1.1 v-text

​		将v-text的值渲染到v-text所在的标签，v-text只能渲染纯文本内容。

```vue
  <template>
    <p v-text="username"></p>
    <div v-text="num"></div>
		<div v-text="msg"></div>
  </template>

  <script>
    import {ref} from 'vue';

    export default {
      name: 'App',

      setup () {
        const username = ref('张三')
        const num = ref(0)
        const msg = ref('<h3 style="color: red">hello world</h3>')

        return {
          username,
          num,
          msg
        }
      }
    }
  </script>
```

​		页面渲染出张三，0.，<h3 style="color: red">hello world</h3>；v-text所在的的标签不能出现子元素，否则vue会报错。

##### 		1.2 v-html

​		将v-html的值渲染到v-html所在的标签，v-html可以渲染文本内容和html标签。

```vue
  <template>
    <p v-html="username"></p>
    <div v-html="num"></div>
    <div v-html="msg"></div>
  </template>

  <script>
  import {ref} from 'vue';

    export default {
      name: 'App',

      setup () {
        const username = ref('张三')
        const num = ref(0)
        const msg = ref('<h3 style="color: red">hello world</h3>')

        return {
          username,
          num,
          msg
        }
      }
    }
  </script>
```

​		页面渲染出张三，0， hello world(字体为红色加粗)；v-html所在的的标签不能出现子元素，否则vue会报错。

##### 		1.3 v-bind

​		动态绑定元素的属性。

```vue
  <template>
    <input type="text" placeholder="123">
    <input type="text" placeholder="inputValue">
    <input type="text" v-bind:placeholder="inputValue">
    <input type="text" placeholder="{{inputValue}}">
    <input type="text" :placeholder="inputValue">
  	<button @click="clickHandle">点击</button>
  </template>

  <script>
    import {ref} from 'vue';

    export default {
      name: 'App',

      setup () {
        const inputValue = ref('动态绑定属性')
        const clickHandle = () => {
          inputValue.value = 'hello world'
        }

        return {
          inputValue,
          clickHandle
        }
      }
    }
  </script>
```

​		只有第三个与第五个input标签成功渲染出 动态绑定属性，点击按钮第三个与第五个input标签成功渲染hello world。==v-bind:prop== 简写为 ==:prop==

##### 		1.4 v-on

​		事件绑定指令。

```vue
<template>
  <p v-text="num"></p>
  <button v-on:click="clickHandle">点击</button>
  <button @click="clickHandle">点击</button>
	<button @click="num++">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const num = ref(0)
    const clickHandle = (e) => {
      num.value++
      console.log(e)
    }

    return {
      num,
      clickHandle
    }
  }
}
</script>
```

​		给按钮绑定点击事件，==v-on:Event==简写形式为==@Event==，v-on后面可以直接处理一些简单的事件。事件对象可以通过参数e获取。

​		如果需要传递参数且需要事件对象，则

```vue
<template>
  <p v-text="num"></p>
  <button @click="clickHandle(2)">点击</button>
	<button @click="clickHandle(3, $event)">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const num = ref(0)
    const clickHandle = (step, e) => {
      num.value += step
      console.log(e)
    }

    return {
      num,
      clickHandle
    }
  }
}
</script>
```

​		点击按钮1，p标签的值+=2，控制台打印undefined。点击按钮2，页面p标签+=3，控制台打印出事件对象e。当传递参数时，事件对象e会被覆盖，所以得用vue提供的==event==获取事件对象。

##### 		1.5 v-model

​		数据双向绑定指令。

```vue
<template>
  <p>用户名：{{username}}</p>
  <input type="text" v-model="username">
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const username = ref('hello world')

    return {
      username
    }
  }
}
</script>
```

​		当输入框的值变化后，p标签的值跟着变化。

​		==v-model==可以看成是==:value==和==@input==。

```vue
  <input type="text" v-model="username">
  // 上面代码等价于下面
	<input type="text" :value="username" @input="username = $event.target.value">
```

​		v-model只能用于==<input>==， ==<select>==， ==<textarea>==， ==组件(components)==

​		不同的input类型，value类型不一样。

###### 		1. text

```vue
<template>
  <p>用户名：{{username}}</p>
  <input type="text" v-model="username">
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const username = ref('hello world')

    return {
      username
    }
  }
}
</script>
```

###### 		2. checkbox

​		对于复选框(checkbox)只有一个时，v-model绑定为一个布尔值。

```vue
<template>
  <input type="checkbox"  v-model="checked" id="checkbox"/>
  <label for="checkbox">{{ checked }}</label>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const checked = ref(true)

    return {
      checked
    }
  }
}
</script>
```

​		==v-model==相当于==:checkbox==和==@change==

```vue
  <input type="checkbox"  v-model="checked" id="checkbox"/>
  // 上面代码等价于下面
	<input type="checkbox"  :checkbox="checkbox" @change="ckeckbox = !checkbox" id="checkbox"/>
```

​		对于多个复选框(checkbox)，v-model绑定为一个数组

```vue
<template>
  <input type="checkbox"  value="A" v-model="checkedNames" id="A"/>
  <label for="A">A</label>
  <input type="checkbox"  value="B" v-model="checkedNames" id="B"/>
  <label for="B">B</label>
  <input type="checkbox"  value="C" v-model="checkedNames" id="C"/>
  <label for="C">C</label>
  <br />
  <span>checked-array: {{ checkedNames }}</span>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const checkedNames = ref(['A'])

    return {
      checkedNames
    }
  }
}
</script>
```

​		对于多个复选框，v-model绑定数组。且需要绑定的input标签有value属性

###### 		3. radio

```vue
<template>
	<input type="radio" id="one" value="One" v-model="picked" />
  <label for="one">One</label>
  <br />
  <input type="radio" id="two" value="Two" v-model="picked" />
  <label for="two">Two</label>
  <br />
  <span>Picked: {{ picked }}</span>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const picked = ref('')

    return {
      picked
    }
  }
}
</script>
```

​		单选框的v-model绑定的是==:checked==和==@change==

###### 		4. select下拉菜单

```vue
<template>
  <select v-model="selected">
     <option value="">请选择</option>
     <option>A</option>
     <option>B</option>
     <option>C</option>
   </select>
  <span>Selected: {{ selected }}</span>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const selected= ref('')

    return {
      selected
    }
  }
}
</script>
```

​		select的v-model相当于==:value==和==@change==

###### 		5. v-model指令修饰符

​		vue提供3个v-model修饰符，对表单进行处理。

​		**1.   .number**

​		将用户的输入值转为数值类型

```vue
	<input v-model.number="age"/>
```

​		如果这个值无法被 ==parseFloat()==解析，则会返回原始的值.

​		**2.  .lazy**

​		双向绑定时，将@input替换成@change

```vue
	<input v-model.lazy="msg" />
```

​		**3.  .trim**

​		去掉用户输入的首尾空白字符

```vue
	<input v-model.trim="msg" />
```

##### 		1.6 v-if

​		条件渲染指令，只有当v-if绑定的表达式为true时，才会渲染。

​		v-if可以和<template>一起使用。

```vue
<template>
  <div v-if="msg">hello world</div>
  <button @click="msg = !msg">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const msg= ref(true)

    return {
      msg
    }
  }
}
</script>
```

​		点击按钮，div隐藏。

​		在同一标签中同时使用v-if和v-for，==vue3==中==v-if==的优先级比==v-for==的==高==

##### 		1.7 v-else-if

​		条件渲染指令，使用v-esle-if的标签之前必须有v-if或v-else-if，不能单独使用。只有当v-else-if绑定的表达式为true时，才会渲染

```vue
<template>
  <div v-if="msg">hello world</div>
	<p v-else-if="!msg">你好，世界</p>
  <button @click="msg = !msg">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const msg= ref(true)

    return {
      msg
    }
  }
}
</script>
```

​		v-if和v-else-if相当于js中的if...else if...

##### 		1.8 v-else

​		条件渲染指令，使用v-esle的标签之前必须有v-if或v-else-if，不能单独使用。v-else没有表达式，与v-if互斥。

```vue
<template>
  <div v-if="msg">hello world</div>
	<p v-else>你好，世界</p>
  <button @click="msg = !msg">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const msg= ref(true)

    return {
      msg
    }
  }
}
</script>
```

##### 		1.9 v-show

​		条件渲染指令，当v-show绑定的表达式为true时，才会显示；为false时，会通过css属性display：none隐藏掉所绑定的标签

```vue
<template>
  <div v-show="msg">hello world</div>
  <button @click="msg = !msg">点击</button>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const msg= ref(true)

    return {
      msg
    }
  }
}
</script>
```

​		v-if和v-show的区别，v-if是真正的惰性渲染，而v-show只是隐藏掉标签。

​		v-if有更高的切换渲染开销，v-show有更高的初始渲染开销。

​		v-show适用于来回切换隐藏的场景。

##### 	1.10 v-for

​		列表渲染指令。

```vue
<template>
  <div v-for="(item, i) in list" :key="i">
    <div>第{{ i }}个</div>
    <p>姓名：{{ item.name }}</p>
    <p>年龄：{{ item.age }}</p>
  </div>
</template>

<script>
import {ref} from 'vue';

export default {
  name: 'App',

	setup () {
    const list = ref([
      { name:'张三', age:18 },
      { name:'李四', age:22 }
    ])

    return {
      list
    }
  }
}
</script>
```

​		v-for需要绑定==:key==，且==:key==不能是重复的值，==:key==的值只能是string或number。v-for="(item, i) in list"，item为循环的每一项，i为当前循环索引，list为循环对象。

##### 1.11 v-slot

​		使用插槽时，父组件的<template>使用v-slot告诉vue将内容放置在子组件的那个插槽中。

##### 1.12 v-pre

​		绑定的标签和子元素不进行编译

##### 1.13  v-cloak

​		解决插值表达式存在闪动问题

```vue
// 第一步在css
	[v-cloak] {
		display: none;
	}
// 第二步在html模板
<div v-cloak>
  {{msg}}
</div>
```

##### 1.14 v-once

​	让该元素只编译一次



#### 2. 自定义指令

​		在组件中，配置一个directives对象，组件私有的自定义指令放置在directives对象中。

```vue
<template>
  <input type="text" v-focus>
</template>

<script>
export default {
  name: 'Child',

  directives: {
    focus: {
      mounted (el) {
        el.focus()
      }
    }
  }
}
</script>
```





### 6. 组件

#### 	1. 组件注册

##### 		1.1 全局组件

​		通过调用vue的component方法

```vue
import { createApp } from 'vue'
import App from './App.vue'
import MyComponentName  from './components/MyComponentName.vue';

const app = createApp(App)
// 参数App为根组件，调用createApp返回vue实例

app.component('my-component-name', MyComponentName)
```

​		在构建工具使用vue3，调用component()方法，传递template，vue3会发出警告。

```vue
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)
// 参数App为根组件，调用createApp返回vue实例

app.component('my-component-name', {
	template: `<div>hello world</div>`
})
//vue3会发出警告
```

​		通过<my-component-name></my-component-name>或<MyComponentName></MyComponentName>使用，全局注册只能在main.js文件中注册。全局注册的组件能过在所有组件中使用，包括其他的子组件。

##### 		1.2 局部注册

```vue
<template>
  <my-component-name></my-component-name>
</template>

<script>
import MyComponentName './components/my-component-name.vue'
  
export default {
  name: 'App',
	
  components: {
    MyComponentName
  }
}
</script>
```

​		局部注册的组件只能在当前注册的父组件中调用



#### 	2. props

​		props是组件自定义属性，组件的使用者可以通过props将数据传递给子组件。

```vue
//在App根组件中
<template>
  <child title="hello world" :num="15"></child>
</template>

<script>
// import { reactive } from '@vue/reactivity'
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  }
}
</script>
```

```vue
// 在Child组件中
<template>
  <p> {{num1}}</p>
  <div>{{ title }}</div>
  <button @click="num1++">num1++</button>
</template>

<script>
import { ref } from '@vue/runtime-core'
export default {
  name: 'Child',

  props: ['title', 'num'],

  setup(props){
    const num1 = ref(props.num + 10)

    return {
      num1
    }
  }
}
</script>
```

​		在子组件，通过props接收父组件传过来的数据，模板中可以直接使用。

​		如果想对父组件传递过来的数据进行修改，可以使用setup()函数中的第一个参数，setup()函数的第一个参数是一个对象，里面包含了子组件接收父组件的数据。

​		props可以传递string，number，boolean，array，object数据，父组件可以通过==:attribute==动态的传递数据。

​		如果父组件传递属性，子组件没接收，子组件只有一个根标签，子组件根标签会自动继承父组件传递过来但子组件没有接受的属性。如果子组件不止一个根标签，子组件不会自动继承，并发出警告。

​		如果子组件接收一个父组件没有传递的数据，一般为undefined。



##### 		1.1 props验证

​		在子组件中，通过type来验证父组件传递过来的数据

```vue
// 基本的props验证
props: {
	title: String,
	num: Number,
	status: Boolean
}


// 多个类型的props
props: {
	num: [String, Number]
}
// 此时num的类型可以是String，Number


// 必填属性
props: {
	num: {
		type: Number,
		required: true  //当前num属性必填
	}
}


// 属性默认值
props: {
	num: {
		type: Number,
		default: 100  //当父组件没有向子组件传递该属性时，该属性默认值为100
	}
}
```

​		props验证还可以用自定义函数验证。

```vue
// 属性默认值
  props: {
    num: {
      validator(value){
        return value >= 100
      }
    }
  },
// 当num>=100时，验证才通过
```

​		validator是一个函数，参数value为你传递的数据，函数return true时验证通过。

##### 		1.2 非prop的attribute

​			对于父组件传值，子组件没有通过props接收，vue会将其放置在子组件实例的==$attrs==中，如果子组件只有一个根标签，则子组件根标签自动继承传递过来的属性。如果子组件有多个根标签，子组件根标签不会继承属性，并发出警告。

​		对于多个根标签的子组件，如何去掉警告?

```vue
// Child组件
<template>
  <div :childTitle="$attrs.title"></div>
  <p> {{num1}}</p>
  <button @click="num1++">num1++</button>
</template>
```

​		在子组件的模板中，子组件某个根标签可以通过访问组件==$attrs==来获取没有通过props接收的属性，此时vue不会警告。

​		那么对于父组件传递过来的的class和style属性，可以不会props接收，可以通过$attrs来接收。

​		在setup()函数中，由于没有this指向组件实例。通过参数二context中的attrs属性，该属性值为一个对象，作用类似this.$attrs。[setup(props, context)](#1.3 setup() 接收参数)

​		如果不想继承父组件传递过来的属性，那么在子组件中使用inheritAttrs: false，虽然子组件没有继承，但还是会将其放入$attrs。

```vue
// Child组件
<template>
	<div>
    <p> {{num}}</p>
  </div>
</template>

<script>
export default {
  name: 'Child',

  inheritAttrs: false,
  
  props: {
    num: Number
  }
</script>
```

​		Child子组件中唯一的一个根标签不会自动继承父组件传递的属性，包括class、style和事件监听。



#### 	3. 自定义事件

##### 		1. emit

​		在父组件中，通过==@自定义事件名==监听事件，如何调用父组件的方法? 在子组件中通过this.$emit调用父组件自定义事件。vue3中，通过setup()函数的第二个参数context触发。[setup(props, context)](#1.3 setup() 接收参数)

```vue
// App根组件中
<template>
  <child :num="num" @changeNum="num++"></child>
</template>

<script>
import { ref } from '@vue/reactivity'
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  },

  setup() {
    const num = ref(15)

    return {
      num
    }
  }
}
</script>
```

​		在App根组件中通过定义了一个自定义事件(@changeNum)

```vue
<template>
  <p> {{num}}</p>
  <button @click="$emit('changeNum')">num1++</button>
</template>

<script>
export default {
  name: 'Child',

  props: {
    num: Number
  }
}
</script>


// 或者使用setup()函数
<template>
  <p> {{num}}</p>
  <button @click="handelClick">num1++</button>
</template>

<script>
export default {
  name: 'Child',

  props: {
    num: Number
  },

  setup(props, { emit }) {
    const handelClick = () => {
      emit('changeNum')
    }

    return {
      handelClick
    }
  }
}
</script>
```

​		vue中父组件向子组件传值，对于这个值，子组件只能读，不可直接更改。原因是vue的组件数据是单向流数据。可以通过子组件触发父组件的自定义事件，父组件调用事件方法修改数据。

​		子组件可以通过emit方法，向父组件传值。

```vue
<template>
  <p> {{num}}</p>
  <button @click="handelClick">num1++</button>
</template>

<script>
export default {
  name: 'Child',

  props: {
    num: Number
  },

  setup(props, { emit }) {
    const handelClick = () => {
      emit('changeNum', 5, 6, 7)
    }

    return {
      handelClick
    }
  }
}
</script>
```

​		emit('changeNum', 5, 6, 7)，向父组件传递5，6，7三个值。



##### 		2. emits

​		emits是告诉vue，父组件定义了那些自定义方法。

```vue
// Child子组件中
<template>
  <p> {{num}}</p>
  <button @click="handelClick">num1++</button>
</template>

<script>
export default {
  name: 'Child',

  props: {
    num: Number
  },
  
  emits: ['changeNum'],

  setup(props, { emit }) {
    const handelClick = () => {
      emit('changeNum')
    }

    return {
      handelClick
    }
  }
}
</script>
```

​		emits接收父组件自定义事件。

​		emits为对象的时候，还可以对emit()方法中的参数(也就是子组件向父组件传递的值)进行验证。

```vue
// Child子组件
<template>
  <p> {{num}}</p>
  <button @click="handelClick">num1++</button>
</template>

<script>
export default {
  name: 'Child',

  props: {
    num: Number
  },
  
  emits: {
    changeNum: (arg1, arg2, arg3) => {
      return arg1 + arg2 + arg3 >= 15
    },
    click: null  // 对父组件的click事件不验证
  },

  setup(props, { emit }) {
    const handelClick = () => {
      emit('changeNum', 5, 6, 7)
    }

    return {
      handelClick
    }
  }
}
</script>
```

​		emits对自定义事件验证时，通过一个函数验证，函数接收子组件向父组件传递的值，当函数return true时，验证通过。如果不想验证，可以使用null。验证不通过，vue会发出警告。



#### 	4. 组件中使用v-model

​		原来vue2中，组件使用v-model，默认传递value属性，和监听input事件。

​		vue3中组件使用v-model，默认传递modelValue属性，和监听update:modelValue事件。

```vue	
// App根组件
<template>
  <child v-model="num" ></child>
</template>

<script>
import { ref } from '@vue/reactivity'
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  },

  setup() {
    const num = ref(0)

    return {
      num
    }
  }
}
</script>
```

```vue
// Child子组件
<template>
  <p> {{modelValue}}</p>
  <button @click="handelClick">num1++</button>
</template>

<script>
import {ref} from 'vue';
export default {
  name: 'Child',

  props: {
    modelValue: Number
  },

  setup(props, { emit }) {
    const num = ref(props.modelValue)
    const handelClick = () => {
      
      emit('update:modelValue', num.value++)
    }

    return {
      handelClick
    }
  }
}
</script>
```

​		vue3中可以给v-model命名，并且可以绑定多个v-model

```vue
// App根组件
<template>
  <child v-model:num="num" v-model:title="title" ></child>
</template>

<script>
import { ref } from '@vue/reactivity'
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  },

  setup() {
    const num = ref(0)
    const title = ref('hello world')

    return {
      num,
      title
    }
  }
}
</script>
```

```vue
// Child
<template>
  <p> {{num}}</p>
  <button @click="handelClick">num++</button>
  <p>{{ title }}</p>
  <button @click="titleClick">title改变</button>
</template>

<script>
import {ref} from 'vue';
export default {
  name: 'Child',

  props: {
    num: Number,
    title: String
  },

  setup(props, { attrs,emit }) {
    const num = ref(props.num)
    const handelClick = () => {
      emit('update:num', num.value++)
    }
    const title = ref(props.title)
    const titleClick = () => {
      emit('update:title', title.value+='!')
      console.log(attrs);
    }

    return {
      handelClick,
      titleClick
    }
  }
}
</script>
```

​		通过:来给v-model命名，子组件接收通过名字接收。

##### 		1. v-model修饰符

​			v-model修饰符包括==.trim==，==.lazy==，==.number==，详细看[v-model修饰符](#5. v-model指令修饰符)

##### 		2. 自定义修饰符	

​			v-model自定义修饰符，指定自定义修饰符后，会向子组件传递一个==modelModifiers==属性，如果给v-model命名，则会传递==name+Modifiers==属性

```vue
// App根组件
<template>
  <child v-model:num.myNum="num" v-model.myTitle="title" ></child>
</template>

<script>
import { ref } from '@vue/reactivity'
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  },

  setup() {
    const num = ref(0)
    const title = ref('hello world')

    return {
      num,
      title
    }
  }
}
</script>
```

​		在App根组件中，传递一个带num名字的v-model和一个普通的v-model，还有两个自定义修饰符。

```vue
// Child组件
<template>
  <p> {{num}}</p>
  <button @click="handelClick">num++</button>
  <p>{{ modelValue }}</p>
  <button @click="titleClick">title改变</button>
</template>

<script>
import {ref} from 'vue';
export default {
  name: 'Child',

  props: {
    num: Number,
    modelValue: String,
    numModifiers: {
      default: () => {{}}
    },
    modelModifiers: {
      default: () => ({})
    }
  },

  emits: ['update:num', 'update:title'],

  setup(props, { emit }) {
    const handelClick = () => {
      emit('update:num', props.num + 1)
    }
    const title = ref(props.modelValue)
    const titleClick = () => {
      emit('update:title', title.value+='!')
    }

    console.log(props.numModifiers);
    console.log(props);

    return {
      handelClick,
      titleClick
    }
  },
  created() {
    console.log(this.numModifiers, this.modelModifiers)
  }
}
</script>
```

​		在子组件中通过props接收自定义修饰符，如果是不带名字的v-model通过modelModifiers接收，且该属性，该属性返回一个空对象。在cerate函数调用时，可以访问自定义修饰符传递的属性，该属性会被自动添加

一个属性，且值为true。

​	

#### 	5. 插槽(slot)

​		在父组件中定义子组件的内容

##### 		1. 默认插槽

```vue
// App根组件
<template>
  <child>5</child>
  <child>6</child>
  <child>7</child>
</template>

<script>
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  }
}
</script>
```

​		在App根组件中，在child标签添加元素。

```vue
// Child
<template>
  <div>
    子组件的值是<slot></slot>
  </div>
</template>

<script>
export default {
  name: 'Child',
}
</script>
```

​		在子组件中，通过<slot></slot>接收。

​		如果child组件没有传递内容，可以给插槽添加一个默认的值。

```vue
// Child
<template>
  <div>
    子组件的值是<slot>666</slot>
  </div>
</template>

<script>
export default {
  name: 'Child',
}
</script>
```

​		在App根组件中，使用child组件时，没有传值，则默认值是666

##### 	2. 具名插槽

​		在父组件对子组件定义内容时，只能默认定义在子组件的<slot></slot>标签中，如果想定义多个内容，且内容按照自己的要求顺序排列，这时得使用具名插槽。

```vue
// Child组件
<template>
  <div>
    <slot name="name"></slot>
    是
    （<slot></slot>）
    班
    <slot name="num"></slot>
    号
  </div>
</template>

<script>
export default {
  name: 'Child',
}
</script>
```

​		在child组件中定义了两个具名插槽和一个默认插槽。通过slot标签的name属性给插槽定义名字。

```vue
// App根组件
<template>
  <child>
    <template v-slot:name>
      小明
    </template>
    <slot>5</slot>
    <template v-slot:num>
      30
    </template>
	</child>
</template>

<script>
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  }
}
</script>
```

​		在App根组件中，使用<template>标签包裹传递的内容，并在<template>标签中使用v-slot:xxx(xxx为你所命名的插槽)。

​		具名插槽也可以有默认值，v-slot:xxx可以简写为#xxx。

##### 	3. 作用域插槽

​		在子组件定义插槽的时候，可以绑定其他属性，这种绑定其他属性的插槽就是作用域插槽。

```vue
// Child组件
<template>
  <div>
    <slot num="10" title="hello world"></slot>
  </div>
</template>

<script>
export default {
  name: 'Child',
}
</script>
```

​		在child组件中定义两个属性，num属性和title属性

```vue
// App根组件
<template>
  <child>
    <template #default="props">
      {{props}}
    </template>
  </child>
</template>

<script>
import Child from './components/Child.vue';

export default {
  name: 'App',

	components: {
    Child
  }
}
</script>
```

​		在App根组件中如何获取子组件slot标签的属性？

​		通过<template>的v-slot:xxx=“aaa”来获取

​		xxx为你所要获取子组件哪个插槽的名字，如果是默认插槽，则xxx为default。

​		aaa为你自定义所要接收slot属性的名字，你可以随便命名，props、items都可以。



#### 	6. 动态组件

​		使用component标签，动态渲染组件

​		使用is属性渲染不同的组件

```vue
// App根组件
<template>
  <component :is='myComponent'></component>
  <button @click="change">点击切换</button>
</template>

<script>
import { ref } from '@vue/reactivity';
import Child from './components/Child.vue';
import HelloWorld from './components/HelloWorld.vue';

export default {
  name: 'App',

	components: {
    Child,
    HelloWorld
  },

  setup(){
    const myComponent = ref('child');

    const change = () => {
      myComponent.value = myComponent.value === 'hello-world' ? 'child' : 'hello-world'
    }

    return {
        myComponent,
        change
      }
    }
}
</script>
```

​		当component标签的is属性是组件注册时的名字，component就会渲染该组件，通过切换is属性的值，就可以动态渲染组件。组件的名称是在<script>标签中声明name属性。

```vue
<script>
export default {
  name: 'xxxx'
}
</script>
```





#### 	7. 保持组件状态

​		使用<keep-alive>标签包裹<component>标签，动态渲染组件时，会保存组件的状态。

```vue
<keep-alive>
  <component :is="myComponent"></component>
</keep-alive>
```



#### 	8. 异步组件

​		一般组件都是正常引入，但会造成页面初始化过久，通过异步引入组件，只有在需要的时候加载。

```vue
<template>
  <component :is='myComponent'></component>
  <button @click="change">点击切换</button>
</template>

<script>
import { ref } from '@vue/reactivity';
import Child from './components/Child.vue';
import { defineAsyncComponent } from '@vue/runtime-core';

export default {
  name: 'App',

	components: {
    Child,
    HelloWorld: defineAsyncComponent(()=>import(/*webpackChunkName:'hello'*/'./components/HelloWorld.vue'))
  },

  setup(){
    const myComponent = ref('child');

    const change = () => {
      myComponent.value = myComponent.value === 'hello-world' ? 'child' : 'hello-world'
    }

    return {
      myComponent,
      change
      }
    }
}
</script>
```

​		此时通过defineAsyncComponent方法异步引入组件



### 	7. 过渡与动画

#### 		1. css动画与class

​		通过css定义@keyframes，class调用动画，动态的添加和删除class，实现添加动画。

```vue
// App根组件
<template>
  <div :class="{animate: isAnimate}">通过class处理动画</div>
  <button @click="handleClick">点击</button>
</template>

<script>
import { ref } from '@vue/reactivity';

export default {
  name: 'App',

  setup(){
    const isAnimate = ref(false)
    const handleClick = () => {
      isAnimate.value = !isAnimate.value
    }

    return {
      isAnimate,
      handleClick
    }
  }
}
</script>

<style scoped>
.animate {
  animation: move 2s linear;
}
@keyframes move {
  0%, 100% {
    transform: translate3d(0,0,0);
  }
  25%, 75% {
    transform: translate3d(50px,0,0);
  }
  50% {
    transform: translate3d(100px,0,0);
  }
}
</style>
```

​		style与class的动画大概相似。

#### 		2. css过渡

```vue
<template>
  <div :class="css">通过class处理动画</div>
  <button @click="handleClick">点击</button>
</template>

<script>
import { reactive } from '@vue/reactivity';
export default {
  name: 'App',

  setup(){
    const css = reactive({
      transition: true,
      pink: true,
      skyblue: false
    })
    const handleClick = () => {
      css.pink = !css.pink
      css.skyblue = !css.skyblue
    }

    return {
      css,
      handleClick
    }
  }
}
</script>

<style scoped>
.transition {
  transition: background-color 2s linear;
}
.pink {
  background-color: pink;
}
.skyblue {
  background-color: skyblue;
}
</style>
```

​		通过控制css类名的添加和删除，实现css过渡效果。

#### 	3. vue过渡

​		vue通过<transition>包裹组件，再添加关键动画，实现过渡。

​		<transition>可以实现过渡的组件或元素有以下几个

   1.    条件渲染v-if

   2.    条件展示v-show

   3.    动态组件

   4.    组件根节点

     ​    

         **1. vue的class过渡**
         
         在进入和离开的时候，会有6个class切换
         
         ![transitions](D:/typora复制的图片/transitions.svg)
         
           1.   v-enter-active：定义整个过渡进入时的动画，可以定义整个过渡进入的时间，曲线，延迟时间。
         
           2.   v-leave-active：定义整个过渡离开时的动画，可以定义整个过渡离开的时间，曲线，延迟时间。
         
           3.   v-enter-from：定义整个过渡时进入的开始状态，在下一帧移除。
         
           4.   v-enter-to：定义整个过渡时进入的结束状态，在过渡结束时移除。
         
           5.   v-leave-from：定义整个过渡时离开的开始状态，在离开过渡被触发时立刻生效，下一帧被移除。
         
           6.   v-leave-to：定义整个过渡时离开的结束状态，在过渡结束时移除。
         
                使用这些class类名，需要通过<transition>标签包裹的元素或组件才能生效。
         
                如果想给不同<transition>添加不同过渡效果，则给<transition>添加name属性。如<transition name:=“myTransition">xxx</transition>，
                此时6个对应的class要变成[name]-enter-active。如v-enter-from变成myTransition-enter-from
                
         .v-enter-active,
         .v-leave-active {
           transition: opacity 0.5s ease;
         }



#### 	4. 自定义过渡class类名

​		在<transition>标签中可以添加自定义class类名。

​		enter-from-class，enter-to-class，enter-active-class，leave-from-class，leave-to-class，leave-active-class

```vue
<transition
    name="custom-classes-transition"
    enter-active-class="animate__animated animate__tada"
    leave-active-class="animate__animated animate__bounceOutRight"
  >
    <p v-if="show">hello</p>
 </transition>
```

​		enter-active-class和leave-active-class跟上class类名。使用第三方css动画库时使用。



#### 	5. 处理动画和过渡时间问题

​		如果vue过渡同时使用css过渡和css动画，并且两个效果时间不同，会造成vue过渡效果混乱

​		可以在<transition>标签添加type属性，属性值可以是‘animation’或者是‘transition’，这样vue过渡会以type属性的值作为vue过渡监听的类型，如type=‘animation’，此时vue过渡时间以css动画为基础。

​		你也可以在<transition>标签指定:duration属性，该值为number，单位ms。指定vue过渡进入和离开所花的时间。

```vue
<transition :duration="1000">...</transition>
```

​		当然也可以分别指定过渡进入时间和离开时间。

```vue
<transition :duration="{ enter: 500, leave: 800 }">...</transition>
```



#### 	6. 使用js做动画

​		使用js与<transition>做过渡，首先得在<transition>标签中声明css属性为false，也就是不使用css动画。当然你也可以使用js和css一起实现动画。

```vue
<transition :css"false">...</transition>
```

​		在<transition>标签中，使用vue自带的js钩子函数，实现js动画。这些js钩子会在vue过渡被触发时自动调用。

```vue
<transition
  @before-enter="beforeEnter"
  @enter="enter"
  @after-enter="afterEnter"
  @enter-cancelled="enterCancelled"
  @before-leave="beforeLeave"
  @leave="leave"
  @after-leave="afterLeave"
  @leave-cancelled="leaveCancelled"
  :css="false"
>
  <!-- ... -->
</transition>
```

​		这些钩子函数所对应的方法写入method中或setup中。除了enter和leave所对应的方法接收2个参数，其余的接收一个参数(el：过渡的元素)，enter和leave接收参数有(el：过渡的元素，done：回调函数，在enter和leave结束时调用，不需要传参)

#### 	7. 初始化渲染过渡

​		给<transition>添加appear属性，页面初始化时，元素就进行过渡。

```vue
<transition appear>
  <!-- ... -->
</transition
```

#### 	8. 过渡模式

​		在<transition>添加made属性，有两个值out-in和in-out

​		in-out：新元素先进入，旧元素后离开

​		out-in：旧元素先离开，新元素后进入

#### 	9. 列表过渡

​		对于多个列表，使用<transition-group>标签包裹需要过渡的列表



### 	8. provide/inject

​		依赖注入。vue组件之间通信，可以实现祖孙组件之间的通信。

```javascript
	// A组件
	import {ref, provide} from 'vue';
	import B from './components/B.vue';

  export default {
    name: 'App',

    components: {
      B
    },

    setup () {
      const money = ref(100)

      provide('money', money)

      return {
        money
      }
    }
  }
```

```html
	<div>
    <h3>我是A组件(祖)</h3>
    <span>{{ money }}</span>
    <Child></Child>
  </div>
```



```javascript
  // B组件(父)
	import {inject} from 'vue';
  import C from './C.vue';

  export default {
    name: 'B',

    components: {
      C
    },

    setup () {
      const money = inject('money')

      return {
        money
      }
    }
  }
```

```html
  <div>
    <h3>我是B组件(父)</h3>
    <span>{{ money }}</span>
    <C />
  </div>
```



```javascript
	// C组件(子)
	import {inject} from 'vue';

  export default {
    name: 'App',

    setup () {
      const money = inject('money')

      return {
        money
      }
    }
  }
```

```html
  <div>
    <h3>我是c组件(子)</h3>
    <span>{{ money }}</span>
  </div>
```

​		provide()接收2个参数，参数一为你所要传递的数据的变量名(自定义)；参数二所要传递的数据。

​		inject()接收一个参数，为你所接收数据的变量名。

​		provide/inject通信，只要是后代组件都可以得到数据，且数据是响应式数据。



### 	9. vue新增内置组件

##### 		1. Teleport

```html
	// A组件
  <template>
    <teleport to="body">
      <div>xxxx</div>
      <p>xxxx</p>
    </teleport>
    	<h3>xxx</h3>
  </template>
```

​		将teleport标签中的元素放置在body标签中，A组件中只会显示h3标签。



##### 		2. Suspense

​		异步引入组件

```javascript
  // 异步引入Child组件
	import {ref, defineAsyncComponent} from 'vue';

  export default {
    name: 'App',

    components: {
      Child: defineAsyncComponent(()=> import('./components/Child.vue'))
    },

    setup () {
      const num = ref(0)

      return {
        num
      }
    }
  }
```

​		当网速较慢时，App根组件不会等着Child组件一起渲染，会先渲染根组件，再渲染Child组件。但渲染Child组件时间过长，会出现空白

```html
	<template>
		<suspense>
       <template v-solt:default>
          <Child />
        </template>
        <template v-solt:fallback>
          <h3>加载中。。。</h3>
        </template>
    </suspense>
	</template>
```

​		当渲染Child的时，v-solt;fallback先出现，等Child组件渲染结束时，在隐藏v-solt;fallback

​		Child组件中的setup()函数可以是async函数，且返回值可以是promise实例。前提使用了defineAsyncComponent函数和suspense组件



### 10. vue迁移政策

#### 	1. v-for中ref变化

```vue
<template>
  <div v-for="item in list" :ref="setItemRef" :key="item.id">
    {{ item.name }}
  </div>
</template>

<script>
import { onMounted, ref } from 'vue'

export default {
  setup() {
    const list = ref([
      {name: '张三', id: 1},
      {name: '李四', id: 2},
      {name: '王五', id: 3},
      {name: '赵六', id: 4}
    ])
    let itemRefs = []
    const setItemRef = el => {
      if (el) {
        itemRefs.push(el)
      }
    }
    onMounted(() => {
      console.log(itemRefs);
    })
    
    return {
      list,
      setItemRef
    }
  }
}
</script>
```

​		vue3中获取v-for的数组，通过ref绑定一个函数，该函数自动调用并接收一个参数el，el为绑定当前元素。将其放入一个数组中，并在mounted生命周期钩子中获取。

#### 	2. 异步组件

​		vue3中异步组件通过defineAsyncComponent()方法引入

```vue
const asyncModal = defineAsyncComponent(() => import('./Modal.vue'))

// 带选项的异步组件
const asyncModalWithOptions = defineAsyncComponent({
  loader: () => import('./Modal.vue'),
  delay: 200,
  timeout: 3000,
  errorComponent: ErrorComponent,
  loadingComponent: LoadingComponent
})
```

#### 	3. 自定义指令

​		vue3自定义指令的生命周期钩子函数发生了变化。

#### 	4. 



### 11. vue-router

#### 	1. 使用vue-router

​		**1. 引入相关vue-router文件**

```javascript
import { createRouter, createWebHistory } from 'vue-router'
```

​		**2. 添加路由链接，如：<router-link to="/">Go to Home</router-link>**

```html
<router-link to="/">Home</router-link>
```

​		**3. 添加路由占位符，<router-view></router-view>**

```html
<router-view/>
```

​		**4. 定义路由组件**

```javascript
import Home from '../views/Home.vue'
```

​		**5. 配置路由规则**

```javascript
const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  }
]

const router = createRouter({
  history: createWebHistory(process.env.BASE_URL),
  routes
})
```

​		**6. 将路由挂载到vue**

```javascript
createApp(App).use(router).mount('#app')
```



#### 	2. 路由重定向

​		在路由规则里配置redirect属性进行重定向。

```javascript
const routes = [
  {
    path: '/',
    redirect: '/home' 
  }
]
```

​		用户访问/路径时，重定向到/home路径



#### 	3. 激活路由高亮

​		通过.router-link-active类名给激活的<route-link>添加样式。

​		在全局css中添加即可

```css
// 全局css环境
.router-link-active {
	color: red;
}
```

​		还可以自定义路由高亮类名。在配置路由规则时，添加linkActiveClass属性，指定<router-link>高亮添加的类名。

```javascript
const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  }
]

const router = createRouter({
  history: createWebHistory(process.env.BASE_URL),
  routes,
  linkActiveClass: 'active-class'
})
```

​		此时激活的router-link标签，添加的类名为active-class。



#### 	4. 嵌套路由

​		首先得声明子<router-link>和子<router-view>。

```html
//App根组件
<template>
	<router-link></router-link>
  <router-view></router-view>
</template>

// child组件
<template>
	<router-link></router-link>
  <router-view></router-view>
</template
```

​		其次在父路由规则中使用children属性，嵌套子路由规则。

```javascript
const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home,
    chuld: [
      {
        path: 'homechild',
        component: Child
      }
    ]
  }
]
```

​	

#### 	5. 动态路由匹配

​		实现路由组件复用。使用：对路由路径的可变选项定义为参数。

```javascript
const routes = [
  {
    path: '/home/:id',
    name: 'Home',
    component: Home,
  }
]
```

​		此时id为可变参数，当访问/home/1和/home/2两个是不同的路径，展示的是同一路由组件child。

​	

#### 	6. 动态路由获取参数

​		路由组件通过$route.params来获取URL路径传递过来的参数，在setup()中，通过useRoute来获取

```javascript
//child组件
import {useRoute} from 'vue-router'
export default {
  name: 'Child',
  setup(){
    const route = useRoute()
    console.log(route.params)
  }
}
```



#### 	7. 编程时导航

​		通过调用vue-router的api实现导航，就是编程时导航。

​		在setup()中，通过useRouter进行编程式导航。

```vue
// child组件
<template>
  <div class="title">
    <h1>hello world</h1>
  </div>
	<button @click="goToHome">
   	点击跳转
  </button>
</template>

<script>
import { useRouter } from 'vue-router'
export default {
  setup () {
    const route = useRouter()
    const goToHome = () => {
      router.push('/home', xxx) //xxx为参数
    }
    
    return {
      goToHome
  	}
}
</script>
```

​		编程式导航api有router.push、router.replace、router.go、router.back()



#### 	8. 命名路由

​		给路由添加name属性。name属性必须是唯一值。

```js
const routes = [
  {
    path: '/home/:id',
    name: 'Home',
    component: Home,
  }
]
```

​		当声明命名路由时，可以<router-link>的to属性可以跳转到带有命名路由的路由组件，使用params携带参数。

````vue
// child组件
<template>
  <router-link to="{name: 'Home', paeams: {id: 1} }">
  	goto-home
  </router-link>
</template>
````

​		上列跳转Home路由组件，并传递参数id=1

​		编程式导航跳转到命名路由。

```js
router.push({
  name: 'Home',
  params: {
    id: 1
  }
})
```



#### 	9. 导航守卫

​		控制路由组件的访问权限

##### 		1. 全局导航守卫



### 12. vuex

​		vuex是一个vue的一个全局状态管理

​		如何使用？

​		1. 导入相关文件

```js
import { createStore } from 'vuex'
```

​		2. 创建vuex实例

```js
const store = createStore({
  state: {
  },
  mutations: {
  },
  actions: {
  },
  modules: {
  }
})
```

​		3. 挂载到vue

```js
const app = createApp(App)

// 将 store 实例作为插件安装
app.use(store)
```

​		

#### 	1. state

​		vuex保存状态的对象。

```js
import { createStore } from 'vuex'
const store = createStore({
  state: {
    count: 0
  }
})
```

​		上述例子声明count变量，值为0。

​		在HTML模板中可以通过$store.state.count访问到vuex中state对象的状态。

```vue
<template>
	<div>
    {{$store.state.count}}
  </div>
</template>
```

​		在setup()函数中，通过useStore访问。

```vue
<script>
import { computed } from 'vue'
import { useStore } from 'vuex'

export default {
  setup () {
    const store = useStore()
		const count = computed(() => store.state.count)
    
    return {
      // 在 computed 函数中访问 state
      count
    }
  }
}
</script>
```





### 13. 使用vant3和vue3，vue-cli搭建项目

​	**1. vue create xxx**

​		使用vue create xxx创建项目(xxx为项目名称)

​	**2. 下载vant3**

​		npm i vant@next -S(vant3)

​	**3. 下载babel插件**

​		npm i babel-plugin-import -D

​	**4. 配置babel**

​		在babel.config.js文件下，配置

```js
module.exports = {
  plugins: [
    ['import', {
      libraryName: 'vant',
      libraryDirectory: 'es',
      style: true
    }, 'vant']
  ]
};
```

​	**5. 下载postcss插件**

​		npm install postcss postcss-pxtorem --save-dev

​		将px转换为rem

​	**6. 下载amfe-flexible插件**

​		npm i -S amfe-flexible

​		根据屏幕尺寸自动调节html字体大小

​	**7. 配置postcss**

​		在postcss.config.js中配置。

```js
// postcss.config.js
module.exports = {
  plugins: {
    'postcss-pxtorem': {
      rootValue: 37.5,
      propList: ['*'],
    },
  },
};
```

​		根据设计稿，可以将rootValue值改变。

​	**8. 创建style文件**

​		新建style文件，创建全局样式css文件和修改浏览器默认样式的css文件

​	**9. 导入文件**

​		在main.js文件中导入全局样式文件和amfe-flexible插件

```js
// 导入index.less全局样式
import './style/index.less'
// 导入amfe-flexible
import 'amfe-flexible'
```



### 14. vue3.2x新特性

#### 1. 新单文件组件特性

##### 1.1 \<script setup>

​	vue3的setup语法糖，在 \<script setup>中定义的变量不用return出去，就可以在模板中使用。

```vue
<template>
  <div @click="add">
    {{ count }}
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const count = ref(1)

const add = () => {
  count.value++
}
</script>

<style lang="less" scoped>
div {
  background-color: rgb(248, 183, 194);
}
</style>
```



##### 1.2 setup-components

###### 1. 组件命名

​	setup语法糖时，在 \<script setup>中使用不了name属性给组件命名。vue3.2中会自动根据文件名(你所创建的单文件组件)命名。如果想要修改文件名。则通过添加额外的\<script>进行命名。

```vue
<script>
export default {
  name: 'xxxx'
}
</script>

<script lang="ts" setup>
import { ref } from 'vue'

const count = ref(1)

const add = () => {
  count.value++
}
</script>
```

​	上述代码会将xxx作为组件名。

###### 2. 组件注册

​	在\<script setup>中使用组件不需要注册。

```vue
<template>
  <Children />
</template>

<script lang="ts" setup>
import Children from './components/Children.vue'
</script>
```

​	在setup语法糖中，引入的组件名得区分大小写，也就是在上述代码中\<Children />和\<children>不同。

###### 3. 命名空间

​	对于同时引入多个组件，可以使用命名空间。

​	原先引入组件需要一个个引入

```vue
<template>
  <Children />
	<Tabbar />
</template>

<script lang="ts" setup>
import Children from './components/Children.vue'
import Tabbar from './components/Tabbar.vue'
</script>
```

​	在vue3.2中使用命名空间。

​	首先在定义一个js文件，这里使用index.js命名。并导入需要的组件。

```javascript
// index.js
import Children from './components/Children.vue'
import Tabbar from './components/Tabbar.vue'

export {
	Children,
  Tabbar
}
```

​	其次，在需要的vue单文件引入。

```vue
<template>
  <All.Children />
	<All.Tabbar />
</template>

<script lang="ts" setup>
import * as All from './components/index.js'
</script>
```

​	*代表全部，as代表别名。



##### 1.3 setup-props

###### 1.1 defineProps

​	使用运行式声明，也就是运行时才会发现错误。

```vue
// father
<template>
  <Children title="tom" :age="18"/>
</template>

<script lang="ts" setup>
import Children from './components/Children.vue'
</script>
```

​	在chilren组件使用defineProps

```vue
// children
<template>
  <div class="title">
    {{ title }}
  </div>
	<div>
    {{ age }}
  </div>
</template>

<script lang="ts" setup>
	defineProps({
    title: {
      type: String,
      required: true
    },
    age: {
      type: Number,
      required: true
    }
  })
</script>
```

​	

​	使用类型式声明。只用修改children组件。

```vue
// children
<template>
  <div class="title">
    {{ title }}
  </div>
	<div>
    {{ age }}
  </div>
</template>

<script lang="ts" setup>
	defineProps<{
    title?: string,
    age: number
  }>()
</script>
```

​	类型声明使用的是Ts语法，title后面？代表required：false。

​	defineProps会返回一个对象，可以在\<script>中使用父组件传递的props，类型声明与运行时声明不能同时使用。



###### 1.2 withDefaults

​	使用setup语法糖，使用withDefaults可以为props设置默认值，主要是给类型声明使用。

​	在children组件中，将defaultProps的返回值作为第一个参数使用，参数2是一个配置对象，给props配置默认值。

```vue
// children
<template>
  <div class="title">
    {{ title }}
  </div>
	<div>
    {{ age }}
  </div>
</template>

<script lang="ts" setup>
	withDefaults(defineProps<{
    title?: string,
    age: number
  }>(), {
    title: 'jerry'
  })
</script>
```

​		当父组件不传值时，children组件title默认值为‘jerry’；



##### 1.4 defineEmits

​	在setup语法糖中子组件如何触发父组件的自定义事件，通过defineEmits()方法接收，并通过defineEmits()方法的返回值触发父组件的自定义事件。

```vue
// father
<template>
  <Children @fatherClick="clickHandle"/>
</template>

<script lang="ts" setup>
import Children from './components/Children.vue'
  
const clickHandle = () => {
  console.log('父组件自定义事件被触发了')
}
</script>
```

```vue
// children
<template>
  <div>{{ count }}</div>
	<button @click="childrenClick">
    +1
  </button>
</template>

<script lang="ts" setup>
import { ref } from 'vue';

const count = ref(0)

const emits = defineEmits(['fatherClick'])
const childrenClick = () => {
	emits('fatherClick')
}
</script>
```

​	defineEmist()接收数组，数组每一项是父组件自定义事件，通过defineEmits的返回值触发。

​	通过ts进行类型校验。

```vue
// children
<template>
  <div>{{ count }}</div>
	<button @click="childrenClick">
    +1
  </button>
</template>

<script lang="ts" setup>
import { ref } from 'vue';

const count = ref(0)

const emits = defineEmits<{
  (e: 'fatherClick'): void
  // 如果有参数传递(e: 'fatherClick'， data: number): void
}>()
const childrenClick = () => {
	emits('fatherClick')
  // 需要传参emits('fatherClick'， 2) 只能传递number
}
</script>
```



##### 1.5 defineExpose

​		通过setup语法糖获取不到子组件的属性和方法，因为默认setup语法糖关闭状态。可以通过defineExpose()方法暴露给父组件。

```vue
// children
<template>
  <div>{{ count }}</div>
	<button @click="childrenClick">
    +1
  </button>
</template>

<script lang="ts" setup>
import { ref } from 'vue';
  
const count = ref(0)

const childrenClick = () => {
	count.value++
  console.log('这是子组件的方法')
}

defineExpose({
  childrenClick
})
</script>
```

```vue
// father
<template>
  <Children ref="child"/>
</template>

<script lang="ts" setup>
import Children from './components/Children.vue'
import { onMounted, ref } from 'vue'

const child = ref(null)
  
onMounted(() => {
  child.value.childrenClick() //调用子组件方法
})
</script>

```



##### 1.6 useSlots

​	可以在子组件中拿到父组件使用的插槽信息。

```vue
// father
<template>
  <Info>
  	<template #header>
			<p>父组件使用了header插槽</p>
		</template>
  	<template #footer>
			<p>父组件使用了footer插槽</p>
		</template>
		父组件使用了默认插槽
  </Info>
</template>

<script lang="ts" setup>
import Info from './components/Info.vue'
</script>
```

```vue
// Info
<template>
	<h1>Info 组件</h1>
	<slot></slot>
  <slot name="header"></slot>
  <slot name="footer"></slot>
</template>

<script lang="ts" setup>
import { onMounted, useSlots } from 'vue';
  
const slots = useSlots()

onMounted(() => {
  console.log(slots)
  console.log(slots.header())
  console.log(slots.footer())
  console.log(slots.default())
})
</script>
```

​	调用useSlots()方法，返回一个对象，该对象中包含在Info组件中定义插槽的信息。这些信息都是方法，方法名与slot中name属性相同。调用同名方法，可以获取同名插槽信息。



##### 1.7 useAttrs

​	可以获取父组件给子组件传递的props，但获取不到defineProps已经声明接收的属性。

```vue	
// father
<template>
  <Info title="info组件" :age="18"/>
</template>

<script lang="ts" setup>
import Info from './components/Info.vue'
</script>
```

```vue
// Info
<template>
	<h1>Info 组件</h1>
</template>

<script lang="ts" setup>
import { onMounted, useAttrs } from 'vue';
  
const attrs = useAttrs()

onMounted(() => {
  console.log(attrs)
  console.log(attrs.data)
})
</script>
```

​	第二个console.log()打印18；所有useAttrs()可以获取父组件传递的信息。



##### 1.8 await

​	在setup语法糖中，使用async、await时，不需要在定义异步函数。

```vue
// index
<template>
  <Info/>
</template>

<script lang="ts" setup>
import Info from './components/Info.vue'
  
const res = await axios.get('xxx')
</script>
```

​	使用await时，不在需要async。



#### 2. css-module

##### 1. useCssModule

​	在老版本的vue中，可以在\<style>标签中使用module属性。

```vue
// info
<template>
	<p class="red">字体颜色测试</p>
</template>

<style module>
  .red {
    color: red;
  }
</style>
```

​	使用css-module属性时，vue会自动给当前\<style>标签的类名添加一个随机的哈希值，实现样式之间不冲突。如\<p>标签中的class属性中的red可能会被解析为\<p class=“_red_xad9b_2”>字体颜色测试\</p>。

​	可以给module属性添加name。

```vue
<template>
	<p class="testColor.red">字体颜色测试</p>
</template>

<style module="testColor">
  .red {
    color: red;
  }
</style>
```

​	给module属性添加名字，使用里面的类名时，需要添加module的名字。

​	在setup语法糖中通过useCssModule()方法获取在\<style>标签中使用的module属性的类名和值。

```vue
// info
<template>
	<p class="testColor.red">字体颜色测试</p>
</template>

<script setup>
import { useCssModule } from 'vue';
  
const cssObj = useCssModule('testColor');

console.log(cssObj)
</script>

<style module="testColor">
  .red {
    color: red;
  }
</style>
```

​	使用useCssModule()方法时，如果\<style>标签中的module属性有名字，则将名字作为参数传递，没有则不需要传递。

##### 2. v-bind style

​	在setup语法糖中定义\<script>标签定义的变量可以在\<style>中使用。状态驱动样式。

```vue
// Info
<template>
	<h1 class="color">Info 组件</h1>
  <input type="text" v-model.lazy="color">
</template>

<script lang="ts" setup>
import { ref } from 'vue';

const color = ref('red')
</script>

<style>
.color {
  color: v-bind(color);
}
</style>
```

​	当输入框的值变化时，h1绑定的类名样式发生改变。

​	

#### 3. web components

​	vue3.2新特性提供一个方案，可以通过单文件组件编写web components组件。

​	使用defineCustomElement()创建。

​	普通写法，定义在js或ts文件中。

```javascript
// index.js
import { defineCustomElement } from vue;

const mycomponents = defineCustomComponents({
  props: {},
  emits: {},
  template: ``,
  style: []
})

customElement.define('my-define-web-components', mycomponents)
```

​	在main.js或main.ts引入。

```javascript
// main.js
import './components/index.js'
```

​	在vite.comfig.js配置

```js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: [
      { find: 'vue', replacement: 'vue/dist/vue.esm-bundler.js'}
    ]
  }
})
```

​		如果通过vue单文件定义web components，首先得将文件名，.vue改变为.ce.vue。

```vue
// mycomponent.ce.vue
<template>
	<div>{{ title }}</div>
</template>

<script setup>
defineProps({
  title: {
    type: String
  }
})
</script>

<style>
  div {
    background-color: pink;
  }
</style>
```

​		其次定义一个js或ts文件，将其导入。

```javascript
import { defineCustomElement } from vue;
import mycomponent from './mycomponent.ce.vue'

const mydefinewebcomponents = defineCustomElement(mycomponent)

customElement.define('my-define-web-components', mydefinewebcomponents)
```

​		在main.js中引入，并配置vite，最后便可以在组件中任何地方使用。传递属性时基本数据类型时，可以直接通过：props传递，而复杂数据类型，则需要通过==.props==传递。



#### 4. Effect作用域

​		vue3.2引入Effect Api，可以控制computed和watch响应式执行。

```vue
// Test.vue
<template>
	<div>{{ count }}</div>
	<button @click="add">点击+1</button>
	<button @click="stop">点击停止watch</button>
</template>

<script lang="ts" setup>
import { ref, watch, effectScope } from 'vue';

const count = ref(0)

const add = () => {
  count.value++
}

const scope = effectScope();
scope.run(() => {
  watch(() => count.value, () => {
    console.log('count变化了')
  })
})

const stop = () => {
  scope.stop()
}
</script>
```

​		点击按钮

## setup

### API

#### ref

  接受一个内部值，返回一个响应式的、可更改的 ref 对象，此对象只有一个指向其内部值的属性 `.value`。

  ref 对象是可更改的，也就是说你可以为 `.value` 赋予新的值。它也是响应式的，即所有对 `.value` 的操作都将被追踪，并且写操作会触发与之相关的副作用。

  如果将一个对象赋值给 ref，那么这个对象将通过 [reactive()](https://cn.vuejs.org/api/reactivity-core.html#reactive) 转为具有深层次响应式的对象。这也意味着如果对象中包含了嵌套的 ref，它们将被深层地解包。

  若要避免这种深层次的转换，请使用 [`shallowRef()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowref) 来替代。

  示例：

```js
const count = ref(0)
console.log(count.value) // 0

count.value = 1
console.log(count.value) // 1
```

#### computed

  接受一个 getter 函数，返回一个只读的响应式 [ref](https://cn.vuejs.org/api/reactivity-core.html#ref) 对象。该 ref 通过 `.value` 暴露 getter 函数的返回值。它也可以接受一个带有 `get` 和 `set` 函数的对象来创建一个可写的 ref 对象。

```vue
<template>
  <div>{{ count }}</div>
  <div>{{ plusOne }}</div>

  <button @click="add">+</button>
  <button @click="sub">-</button>
</template>

<script setup>
import { computed, ref } from 'vue';

const count = ref(1)
const plusOne = computed(() => count.value + 1);

const add = () => {
  count.value++;
};

const sub = () => {
  count.value--;
};

</script>
```

  `computed()`函数接受一个 getter 函数，如果这个getter函数返回一个函数，那么这个计算属性使用时，可以传入参数。

```js
const plusNum = computed(() => (num) => count.value + num);
```

  修改上面的`plusOne`。

```vue
<template>
  <div>{{ count }}</div>
  <div>{{ plusNum(10) }}</div>
	<div>{{ plusNum(11) }}</div>

  <button @click="add">+</button>
  <button @click="sub">-</button>
</template>

<script setup>
import { computed, ref } from 'vue';

const count = ref(1)
const plusNum = computed(() => (num) => count.value + num);

const add = () => {
  count.value++;
};

const sub = () => {
  count.value--;
};

</script>
```

  此时：

`<div>{{ plusNum(10) }}</div>`渲染为`<div>11</div>`

``<div>{{ plusNum(11) }}</div>`渲染为`<div>12</div>`

  并且还具有响应式的效果。

  `computed()`函数还能接收一个对象作为参数，该对象有`getter`方法和`setter`方法

当给计算属性重新赋值时，就会调用`setter()`方法，并将修改的值作为参数传递

```vue
<template>
  姓: <input type="text" v-model="person.firstName">
	名: <input type="text" v-model="person.lastName">
	<span> {{ person.fullName }} </span>
	姓名: <input type="text" v-model="person.fullName">
</template>

<script setup>
  import { reactive, computed } from 'vue';

  const person = reactive({
    firstName: '张',
    lastName: '三'
  });

  person.fullName = computed({
    get(){
      return person.firstName + person.lastName;
    },
    set(value){
      person.firstName = value[0]
      person.lastName = value.slice(1)
    }
  });
</script>
```

  我们在输入框中使用`v-model`修改`person.fullName`时，由于`person.fullName`是计算属性，并且有`setter()`方法，所以`setter()`方法会被自动调用。

#### reactive

  返回一个对象的响应式代理。

**示例**：

```js
const obj = reactive({ count: 0 })
obj.count++
```

  响应式转换是“深层”的：它会影响到所有嵌套的属性。一个响应式对象也将深层地解包任何 [ref](https://cn.vuejs.org/api/reactivity-core.html#ref) 属性，同时保持响应性。

```js
const count = ref(1)
const obj = reactive({ count })

// ref 会被解包 
console.log(obj.count === count.value) // true

// 会更新 `obj.count`
count.value++
console.log(count.value) // 2
console.log(obj.count) // 2

// 也会更新 `count` ref
obj.count++
console.log(obj.count) // 3
console.log(count.value) // 3
```

  上面的代码中`obj.count`访问count时，不需要`.value`访问

  值得注意的是，当访问到某个响应式数组或 `Map` 这样的原生集合类型中的 ref 元素时，不会执行 ref 的解包。

```js
const books = reactive([ref('Vue 3 Guide')])
// 这里需要 .value
console.log(books[0].value)

const map = reactive(new Map([['count', ref(0)]]))
// 这里需要 .value
console.log(map.get('count').value)
```

  若要避免深层响应式转换，只想保留对这个对象顶层次访问的响应性，请使用 [shallowReactive()](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreactive) 作替代。

  返回的对象以及其中嵌套的对象都会通过 [ES Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) 包裹，因此**不等于**源对象，建议只使用响应式代理，避免使用原始对象。

#### readonly

  接受一个对象 (不论是响应式还是普通的) 或是一个 [ref](https://cn.vuejs.org/api/reactivity-core.html#ref)，返回一个原值的只读代理。

  只读代理是深层的：对任何嵌套属性的访问都将是只读的。它的 ref 解包行为与 `reactive()` 相同，但解包得到的值是只读的。

  要避免深层级的转换行为，请使用 [shallowReadonly()](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreadonly) 作替代。

**示例：**

```javascript
const original = reactive({ count: 0 })

const copy = readonly(original)

watchEffect(() => {
  // 用来做响应性追踪
  console.log(copy.count)
})

// 更改源属性会触发其依赖的侦听器
original.count++

// 更改该只读副本将会失败，并会得到一个警告
copy.count++ // warning!
```

#### watchEffect

  立即运行一个函数，同时响应式地追踪其依赖，并在依赖更改时重新执行。也就是`watchEffect()`函数刚开始会直接调用

**示例：**

```js
const count = ref(0)

watchEffect(() => console.log(count.value))
// -> 输出 0

count.value++
// -> 输出 1
```

  `watchEffect(effect)`函数的第一个参数就是要运行的副作用函数。这个副作用函数的参数也是一个函数，用来注册清理回调。清理回调会在该effect下一次执行前被调用，可以用来清理无效的副作用，例如等待中的异步请求 

```js
watchEffect(async (onCleanup) => {
  const { response, cancel } = doAsyncWork(id.value)
  // `cancel` 会在 `id` 更改时调用
  // 以便取消之前
  // 未完成的请求
  onCleanup(cancel)
  data.value = await response
})
```

  `onCleanup()`函数会在`effect()`方法下一次执行之前先执行，所以可以清理一些副作用。并且这个函数会在组件被销毁的时候和使用`stop()`方法停止`watchEffect()`时候被调用

  第二个参数是一个可选的选项，可以用来调整副作用的刷新时机或调试副作用的依赖，默认`flush: 'pre'`。

  默认情况下，侦听器将在组件渲染之前执行。设置 `flush: 'post'` 将会使侦听器延迟到组件渲染之后再执行。详见[回调的触发时机](https://cn.vuejs.org/guide/essentials/watchers.html#callback-flush-timing)。在某些特殊情况下 (例如要使缓存失效)，可能有必要在响应式依赖发生改变时立即触发侦听器。这可以通过设置 `flush: 'sync'` 来实现。然而，该设置应谨慎使用，因为如果有多个属性同时更新，这将导致一些性能和数据一致性的问题。

```js
watchEffect(() => {}, {
  flush: 'post',
  onTrack(e) {
    debugger
  },
  onTrigger(e) {
    debugger
  }
})
```

  返回值是一个用来停止使用`watchEffect()`。

```js
const stop = watchEffect(() => {})

// 当不再需要此侦听器时:
stop()
```

#### watchPostEffect()

  [`watchEffect()`](https://cn.vuejs.org/api/reactivity-core.html#watcheffect) 使用 `flush: 'post'` 选项时的别名。

#### watchSyncEffect()

  [`watchEffect()`](https://cn.vuejs.org/api/reactivity-core.html#watcheffect) 使用 `flush: 'sync'` 选项时的别名。

#### watch()

  侦听一个或多个响应式数据源，并在数据源变化时调用所给的回调函数。**默认刚开始是不会直接执行**

**示例：**

  count是一个ref对象。

```js
watch(count, (newVal, oldVal) => {
  console.log('count change', newVal, oldVal);
})
```

  `watch()` 默认是懒侦听的，即仅在侦听源发生变化时才执行回调函数。

  第一个参数是侦听器的**源**。这个来源可以是以下几种：

- 一个函数，返回一个值
- 一个 ref
- 一个响应式对象
- ...或是由以上类型的值组成的数组

  第二个参数是在发生变化时要调用的回调函数。这个回调函数接受三个参数：新值、旧值，以及一个用于注册副作用清理的回调函数。该回调函数会在副作用下一次重新执行前调用，可以用来清除无效的副作用，例如等待中的异步请求。

  当侦听多个来源时，回调函数接受两个数组，分别对应来源数组中的新值和旧值。

  第三个可选的参数是一个对象，支持以下这些选项：

- **`immediate`**：在侦听器创建时立即触发回调。第一次调用时旧值是 `undefined`。
- **`deep`**：如果源是对象，强制深度遍历，以便在深层级变更时触发回调。参考[深层侦听器](https://cn.vuejs.org/guide/essentials/watchers.html#deep-watchers)。
- **`flush`**：调整回调函数的刷新时机。参考[回调的刷新时机](https://cn.vuejs.org/guide/essentials/watchers.html#callback-flush-timing)及 [`watchEffect()`](https://cn.vuejs.org/api/reactivity-core.html#watcheffect)。
- **`onTrack / onTrigger`**：调试侦听器的依赖。参考[调试侦听器](https://cn.vuejs.org/guide/extras/reactivity-in-depth.html#watcher-debugging)。
- **`once`**：回调函数只会运行一次。侦听器将在回调函数首次运行后自动停止。 

  与 [`watchEffect()`](https://cn.vuejs.org/api/reactivity-core.html#watcheffect) 相比，`watch()` 使我们可以：

- 懒执行副作用；
- 更加明确是应该由哪个状态触发侦听器重新执行；
- 可以访问所侦听状态的前一个值和当前值。

**函数：**

```js
const state = reactive({ count: 0 })
watch(
  () => state.count,
  (count, prevCount) => {
    /* ... */
  }
)
```

  如果不使用`{ deep: true }`，那么侦听的函数的返回值就不能是一个对象

**ref：**

```js
const count = ref(0)
watch(count, (count, prevCount) => {
  /* ... */
})
```

**侦听多个来源**

```js
watch([fooRef, barRef], ([foo, bar], [prevFoo, prevBar]) => {
  /* ... */
})
```

  当侦听多个来源时，回调函数接受两个数组，分别对应来源数组中的新值和旧值

**deep: true**

  当使用 getter 函数作为源时，回调只在此函数的返回值变化时才会触发。如果你想让回调在深层级变更时也能触发，你需要使用 `{ deep: true }` 强制侦听器进入深层级模式。在深层级模式时，如果回调函数由于深层级的变更而被触发，那么新值和旧值将是同一个对象

```js
const state = reactive({ count: 0 })
watch(
  () => state,
  (newValue, oldValue) => {
    // newValue === oldValue
  },
  { deep: true }
)
```

**reactive：**

  当直接侦听一个响应式对象时，侦听器会自动启用深层模式

```js
const state = reactive({ count: 0 })
watch(state, () => {
  /* 深层级变更状态所触发的回调 */
})
```

**调试：**

  `watch()` 和 [`watchEffect()`](https://cn.vuejs.org/api/reactivity-core.html#watcheffect) 享有相同的刷新时机和调试选项

```js
watch(source, callback, {
  flush: 'post',
  onTrack(e) {
    debugger
  },
  onTrigger(e) {
    debugger
  }
})
```

**停止侦听：**

```js
const stop = watch(source, callback)

// 当已不再需要该侦听器时：
stop()
```

**副作用清理：**

  `onCleanup()`函数会在`effect()`函数下一次执行前调用。

```js
watch(id, async (newId, oldId, onCleanup) => {
  const { response, cancel } = doAsyncWork(newId)
  // 当 `id` 变化时，`cancel` 将被调用，
  // 取消之前的未完成的请求
  onCleanup(cancel)
  data.value = await response
})
```

**刚开始立即执行**

  使用`{immediate: true}`，可以人watch中的`effect()`函数立即执行。

```js
const state = reactive({ count: 0 })
watch(
  () => state,
  (newValue, oldValue) => {
    // newValue === oldValue
  },
  { deep: true, immediate: true }
)
```

#### isRef()

  检查某个值是否为 ref。

**示例：**

```js
let foo: unknown
if (isRef(foo)) {
  // foo 的类型被收窄为了 Ref<unknown>
  foo.value
}
```

  `isRef()`函数是如何判断一个值是否是ref呢？通过ref对象身上的`__v_isRef: true`属性来判断的。

```js
isRef({__v_isRef: true})  // true
```

  如上面的代码`isRef()`函数传入了一个普通对象，但是结果却是`true`。

#### unRef()

  如果参数是 ref，则返回`ref.value`，否则返回参数本身。这是 `val = isRef(val) ? val.value : val` 计算的一个语法糖。

**示例：**

```js
function useFoo(x: number | Ref<number>) {
  const unwrapped = unref(x)
  // unwrapped 现在保证为 number 类型
}
```

#### toRef()

  可以将值、refs 或 getters 规范化为 refs

**示例：**

```js
const num = toRef(() => props.num)
const count = toRef(15)
```

  根据不同的参数有不同的返回值

**ref**

  传入一个`ref`，按原样返回现有的 ref

```js
const count = ref(1)
const countRef = toRef(count)

console.log(count === countRef)  // true
```

**普通值**

  如果传入的是一个普通对象或者一个基本数据类型的值，相当于调用`ref()`方法

```js
const count = toRef(15)

const obj = {num: 16}
const objRef = toRef(obj)
```

  修改count的值和objRef的值，也会触发响应式

```js
count.value++
objRef,value.num++
```

**函数（getter）**

  如果传入的是一个函数，那么返回的值是一个`getter`类型的Ref值

```js
const count = toRef(() => 1)
const propsNum = toRef(() => props.num)
const reactiveNum = toRef(reactive({num: 19}, 'num'))
const num = toRef(() => ({num: 20}), 'num')
```

  函数的返回值可以通过`.value`访问。但是这些ref是`getter`类型的ref，只能访问，不能被修改。

**对象属性签名**

  `toRef()`函数第一个参数是对象时，可以使用第二个参数，传入一个字符串，`toRef()`函数会根据该字符串作为参数一的key，找到对应的值去toRef，而不是整个对象。

```js
const obj = {num: 16}
const objRef = toRef(obj, 'num')
```

  上面的代码相当于

```js
toRef(16)
```

  **有一点需要注意**

```js
const state = reactive({
  foo: 1,
  bar: 2
})

// 双向 ref，会与源属性同步
const fooRef = toRef(state, 'foo')

// 更改该 ref 会更新源属性
fooRef.value++
console.log(state.foo) // 2

// 更改源属性也会更新该 ref
state.foo++
console.log(fooRef.value) // 3
```

  这不同于：

```js
const fooRef = ref(state.foo)
```

  这是因为`state.foo`是一个纯粹的数值，相当于`toRef(1)`，和`state`这个对象已经没有任何关系。

  当使用对象属性签名时，即使源属性当前不存在，`toRef()` 也会返回一个可用的 ref。这让它在处理可选 props 的时候格外实用，相比之下 [`toRefs`](https://cn.vuejs.org/api/reactivity-utilities.html#torefs) 就不会为可选 props 创建对应的 refs。

```js
const count = toRef({num: 20}, 'count')
```

  访问`count.value`，得到的值不是`undefined`，而是`'count'`字符串。

#### toValue()

  将值、refs 或 getters 规范化为值。这与 [unref()](https://cn.vuejs.org/api/reactivity-utilities.html#unref) 类似，不同的是此函数也会规范化 getter 函数。如果参数是一个 getter，它将会被调用并且返回它的返回值。

**示例：**

```js
toValue(1) //       --> 1
toValue(ref(1)) //  --> 1
toValue(() => 1) // --> 1
toValue(reactive({num: 12})) --> reactive({num: 12})
```

  如果参数是一个 getter，它将会被调用并且返回它的返回值。

```js
toValue(() => 1)  --> 1
toValue(() => ({num: 11}))  --> {num: 11}
```

  证明函数会被调用

```js
toValue(() => {
  console.log('被调用');  // 打印出
  return 1
})
```

  这可以在[组合式函数](https://cn.vuejs.org/guide/reusability/composables.html)中使用，用来规范化一个可以是值、ref 或 getter 的参数。在组合式函数中规范化参数：

```js
import type { MaybeRefOrGetter } from 'vue'

function useFeature(id: MaybeRefOrGetter<number>) {
  watch(() => toValue(id), id => {
    // 处理 id 变更
  })
}

// 这个组合式函数支持以下的任意形式：
useFeature(1)
useFeature(ref(1))
useFeature(() => 1)
```

#### toRefs()

  将一个响应式对象转换为一个普通对象，这个普通对象的每个属性都是指向源对象相应属性的 ref。每个单独的 ref 都是使用 [`toRef()`](https://cn.vuejs.org/api/reactivity-utilities.html#toref) 创建的。

**示例：**

```js
const state = reactive({
  foo: 1,
  bar: 2
})

const stateAsRefs = toRefs(state)

/*
stateAsRefs 的类型：{
  foo: Ref<number>,
  bar: Ref<number>
}
*/

// 这个 ref 和源属性已经“链接上了”
state.foo++
console.log(stateAsRefs.foo.value) // 2

stateAsRefs.foo.value++
console.log(state.foo) // 3
```

  当从组合式函数中返回响应式对象时，`toRefs` 相当有用。使用它，消费者组件可以解构/展开返回的对象而不会失去响应性：

```js
function useFeatureX() {
  const state = reactive({
    foo: 1,
    bar: 2
  })

  // ...基于状态的操作逻辑

  // 在返回时都转为 ref
  return toRefs(state)
}

// 可以解构而不会失去响应性
const { foo, bar } = useFeatureX()
```

  `toRefs` 在调用时只会为源对象上可以枚举的属性创建 ref。如果要为可能还不存在的属性创建 ref，请改用 [`toRef`](https://cn.vuejs.org/api/reactivity-utilities.html#toref)。

#### isProxy()

  检查一个对象是否是由 [`reactive()`](https://cn.vuejs.org/api/reactivity-core.html#reactive)、[`readonly()`](https://cn.vuejs.org/api/reactivity-core.html#readonly)、[`shallowReactive()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreactive) 或 [`shallowReadonly()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreadonly) 创建的代理。

**示例：**

```js
const state = reactive({num: 11})
console.log(isReactive(state);  // true
```

#### isReactive()

  检查一个对象是否是由 [`reactive()`](https://cn.vuejs.org/api/reactivity-core.html#reactive) 或 [`shallowReactive()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreactive) 创建的代理。

**示例：**

```js
const state = reactive({num: 11})
console.log(isReactive(state));  // true
```

#### isReadonly()

  检查传入的值是否为只读对象。只读对象的属性可以更改，但他们不能通过传入的对象直接赋值。

  通过 [`readonly()`](https://cn.vuejs.org/api/reactivity-core.html#readonly) 和 [`shallowReadonly()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreadonly) 创建的代理都是只读的，因为他们是没有 `set` 函数的 [`computed()`](https://cn.vuejs.org/api/reactivity-core.html#computed) ref。

**示例：**

```js
const state = readonly({num: 11})
console.log(isReadonly(state));  // true
```

#### shallowRef()

  [`ref()`](https://cn.vuejs.org/api/reactivity-core.html#ref) 的浅层作用形式。

**示例：**

```js
shallowRef({num: 11})
```

  和 `ref()` 不同，浅层 ref 的内部值将会原样存储和暴露，并且不会被深层递归地转为响应式。只有对 `.value` 的访问是响应式的。

```javascript
const obj = {num: 11}
const shallowObj = {num: 11}

const shallowNum = shallowRef(shallowObj)
const num = ref(obj)

watchEffect(() => {
  console.log('shallowNum: ' + shallowNum.value.num);
})

watchEffect(() => {
  console.log('num: ' + num.value.num); 
})
```

  分别让两个num自增

```js
num.value.num++;
shallowNum.value.num++
```

  结果只有第二个`watchEffect()`打印值。

  另外一个例子

```js
const state = shallowRef({ count: 1 })

// 不会触发更改
state.value.count = 2

// 会触发更改
state.value = { count: 2 }
```

#### triggerRef()

  强制触发依赖于一个[浅层 ref](https://cn.vuejs.org/api/reactivity-advanced.html#shallowref) 的`effect`，这通常在对浅引用的内部值进行深度变更后使用。

```js
const shallow = shallowRef({
  greet: 'Hello, world'
})

// 触发该副作用第一次应该会打印 "Hello, world"
watchEffect(() => {
  console.log(shallow.value.greet)
})

// 这次变更不应触发副作用，因为这个 ref 是浅层的
shallow.value.greet = 'Hello, universe'

// 打印 "Hello, universe"
triggerRef(shallow)
```

  除了`shallowRef`可以触发，`ref`也可以触发，但是`reactive`不会。

#### customRef()

  创建一个自定义的 ref，显式声明对其依赖追踪和更新触发的控制方式。

**示例：**

  创建一个防抖 ref，即只在最近一次 set 调用后的一段固定间隔后再调用：

```js
import { customRef } from 'vue'

export function useDebouncedRef(value, delay = 200) {
  let timeout
  return customRef((track, trigger) => {
    return {
      get() {
        track()
        return value
      },
      set(newValue) {
        clearTimeout(timeout)
        timeout = setTimeout(() => {
          value = newValue
          trigger()
        }, delay)
      }
    }
  })
}
```

  使用

```vue
<script setup>
import { useDebouncedRef } from './debouncedRef'
const text = useDebouncedRef('hello')
</script>

<template>
  <input v-model="text" />
</template>
```

  `customRef()` 预期接收一个工厂函数作为参数，这个工厂函数接受 `track` 和 `trigger` 两个函数作为参数，并返回一个带有 `get` 和 `set` 方法的对象。

  一般来说，`track()` 应该在 `get()` 方法中调用，而 `trigger()` 应该在 `set()` 中调用。然而事实上，你对何时调用、是否应该调用他们有完全的控制权。

#### shallowReactive()

  [`reactive()`](https://cn.vuejs.org/api/reactivity-core.html#reactive) 的浅层作用形式。

**示例：**

```js
const state = shallowReactive({
  foo: 1,
  nested: {
    bar: 2
  }
})
```

  和 `reactive()` 不同，这里没有深层级的转换：一个浅层响应式对象里只有根级别的属性是响应式的。属性的值会被原样存储和暴露，这也意味着值为 ref 的属性**不会**被自动解包了（解包的意思是不需要使用`.value`访问属性值）。

```js
const state = shallowReactive({
  foo: 1,
  nested: {
    bar: 2
  }
})

// 更改状态自身的属性是响应式的
state.foo++

// ...但下层嵌套对象不会被转为响应式
isReactive(state.nested) // false

// 不是响应式的
state.nested.bar++
```

#### shallowReadonly()

  [`readonly()`](https://cn.vuejs.org/api/reactivity-core.html#readonly) 的浅层作用形式

**示例：**

```js
const state = shallowReadonly({
  foo: 1,
  nested: {
    bar: 2
  }
})
```

  和 `readonly()` 不同，这里没有深层级的转换：只有根层级的属性变为了只读。属性的值都会被原样存储和暴露，这也意味着值为 ref 的属性**不会**被自动解包（解包就是不需要使用`.value`访问`ref`）

```js
const state = shallowReadonly({
  foo: 1,
  nested: {
    bar: 2
  }
})

// 更改状态自身的属性会失败
state.foo++

// ...但可以更改下层嵌套对象
isReadonly(state.nested) // false

// 这是可以通过的
state.nested.bar++
```

#### toRaw()

  根据一个 Vue 创建的代理返回其原始对象。`toRaw()` 可以返回由 [`reactive()`](https://cn.vuejs.org/api/reactivity-core.html#reactive)、[`readonly()`](https://cn.vuejs.org/api/reactivity-core.html#readonly)、[`shallowReactive()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreactive) 或者 [`shallowReadonly()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreadonly) 创建的代理对应的原始对象。

**示例：**

```js
const foo = {}
const reactiveFoo = reactive(foo)

console.log(toRaw(reactiveFoo) === foo) // true
```

  这是一个可以用于临时读取而不引起代理访问/跟踪开销，或是写入而不触发更改的特殊方法。不建议保存对原始对象的持久引用，请谨慎使用。

#### markRaw()

  将一个对象标记为不可被转为代理。返回该对象本身。

```js
const foo = markRaw({})
console.log(isReactive(reactive(foo))) // false

// 也适用于嵌套在其他响应性对象
const bar = reactive({ foo })
console.log(isReactive(bar.foo)) // false
```

#### effectScope()

  创建一个 effect 作用域，可以捕获其中所创建的响应式副作用 (即计算属性和侦听器)，这样捕获到的副作用可以一起处理。

```js
const count = ref(1)
const state = reactive({num: 11})

const scope = effectScope()

scope.run(() => {

  const doubled = computed(() => count.value * 2)

  watchEffect(() => {
    console.log(count.value);
  })

  watch(() => state.num, (newNum, oldNum) => {
    console.log(newNum, oldNum);
  })

  watchEffect(() => {
    console.log(doubled.value);
  })

})
```

  只要调用`scope.stop()`方法那么`scope.run()`方法中的effect函数将不会再被执行，尽管修改`ref`值和`reactive`值。

#### getCurrentScope()

  如果有的话，返回当前活跃的 [effect 作用域](https://cn.vuejs.org/api/reactivity-advanced.html#effectscope)。

**示例：**

```js
const currentScope = getCurrentScope()
```

  返回一个`EffectScope`对象，该对象上有一个`scopes`属性，是一个数组，保存着当前所有活跃的`scope`。

  如果调用`scope.stop()`，当前的`scope`将会被处理，而`getCurrentScope()`函数不会将其收集。

#### onScopeDispose()

  在当前活跃的 [effect 作用域](https://cn.vuejs.org/api/reactivity-advanced.html#effectscope)上注册一个处理回调函数。当相关的 effect 作用域停止时会调用这个回调函数。

**示例：**

```js
const scope = effectScope()

scope.run(() => {
  onScopeDispose(() => {
    console.log('effect scope 被stop');
  })
})
```

  调用`scope.stop()`方法停止当前活跃的`effectscope`，`onScopeDispose()`函数中的参数函数将会被调用。

  这个方法可以作为可复用的组合式函数中 `onUnmounted` 的替代品，它并不与组件耦合，因为每一个 Vue 组件的 `setup()` 函数也是在一个 effect 作用域中调用的。

```vue
<script setup>
import { onScopeDispose, onUnmounted } from 'vue'
  
onUnmounted(() => {
  console.log('onUnmounted: 组件被卸载');
})

onScopeDispose(() => {
  console.log('onScopeDispose: 组件被卸载');
})
</script>
```

  当组件被卸载时，`onScopeDispose()`函数将会被调用，并且会比`onUnmounted()`函数先被调用。

#### onBeforeMount()

  注册一个钩子，在组件被挂载之前被调用。

**示例：**

```vue
<script setup>
import { onBeforeMount } from 'vue'
  
onBeforeMount(() => {
  console.log('onBeforeMount: 组件将被挂载');
})
</script>
```

  当这个钩子被调用时，组件已经完成了其响应式状态的设置，但还没有创建 DOM 节点。它即将首次执行 DOM 渲染过程。

**这个钩子在服务器端渲染期间不会被调用。**

#### onMounted()

  注册一个回调函数，在组件挂载完成后执行。

**示例：**

```vue
<script setup>
import { onMounted } from 'vue'
  
onMounted(() => {
  console.log('onMounted: 组件被挂载');
})
</script>
```

  组件在以下情况下被视为已挂载：

- 其所有同步子组件都已经被挂载 (不包含异步组件或 `<Suspense>` 树内的组件)。
- 其自身的 DOM 树已经创建完成并插入了父容器中。注意仅当根容器在文档中时，才可以保证组件 DOM 树也在文档中。

  这个钩子通常用于执行需要访问组件所渲染的 DOM 树相关的副作用，或是在[服务端渲染应用](https://cn.vuejs.org/guide/scaling-up/ssr.html)中用于确保 DOM 相关代码仅在客户端执行。

**这个钩子在服务器端渲染期间不会被调用。**

#### onBeforeUpdate()

  注册一个钩子，在组件即将因为响应式状态变更而更新其 DOM 树之前调用。

**示例：**

```vue
<script setup>
import { onBeforeUpdate } from 'vue'
  
onBeforeUpdate(() => {
  console.log('onBeforeUpdate: 组件将被更新');
})
</script>
```

  该方法只有在DOM更新前才会被调用，如果DOM没有更新就不会被调用，这个钩子可以用来在 Vue 更新 DOM 之前访问 DOM 状态。在这个钩子中更改状态也是安全的。

**这个钩子在服务器端渲染期间不会被调用。**

#### onUpdated()

  注册一个回调函数，在组件因为响应式状态变更而更新其 DOM 树之后调用。

**示例：**

```vue
<script setup>
import { onUpdated } from 'vue'
  
onUpdated(() => {
  console.log('onUpdated: 组件组件更新之后');
})
</script>
```

  父组件的更新钩子将在其子组件的更新钩子之后调用。

  这个钩子会在组件的任意 DOM 更新后被调用，这些更新可能是由不同的状态变更导致的，因为多个状态变更可以在同一个渲染周期中批量执行 (考虑到性能因素)。如果你需要在某个特定的状态更改后访问更新后的 DOM，请使用 [nextTick()](https://cn.vuejs.org/api/general.html#nexttick) 作为替代。

**这个钩子在服务器端渲染期间不会被调用。**

#### onBeforeUnmount()

  注册一个钩子，在组件实例被卸载之前调用。

**示例：**

```vue
<script setup>
import { onBeforeUnmount } from 'vue'
  
onBeforeUnmount(() => {
  console.log('onBeforeUnmount: 组件将被卸载');
})
</script>
```

​    当这个钩子被调用时，组件实例依然还保有全部的功能。

**这个钩子在服务器端渲染期间不会被调用。**

#### onUnmounted()

  注册一个回调函数，在组件实例被卸载之后调用。

**示例：**

```vue
<script setup>
import { onUnmounted } from 'vue'
  
onUnmounted(() => {
  console.log('onUnmounted: 组件被卸载');
})
</script>
```

​    一个组件在以下情况下被视为已卸载：

- 其所有子组件都已经被卸载。
- 所有相关的响应式作用 (渲染作用以及 `setup()` 时创建的计算属性和侦听器) 都已经停止。

  可以在这个钩子中手动清理一些副作用，例如计时器、DOM 事件监听器或者与服务器的连接。

**这个钩子在服务器端渲染期间不会被调用。**

#### onErrorCaptured()

  注册一个钩子，在捕获了后代组件传递的错误时调用。

**示例：**

```vue
<template>
	<Child />
</template>

<script setup>
import { onErrorCaptured } from 'vue';
import Child from './child.vue';

onErrorCaptured((err, instan, info) => {
  console.log('father onErrorCaptured 被调用 ');
  // console.log(err, instan, info);
  throw new Error('父组件捕获错误')
});
</script>
```

错误可以从以下几个来源中捕获：

- 组件渲染
- 事件处理器
- 生命周期钩子
- `setup()` 函数
- 侦听器
- 自定义指令钩子
- 过渡钩子

  这个钩子带有三个实参：错误对象、触发该错误的组件实例，以及一个说明错误来源类型的信息字符串。

> 在生产环境中，第三个参数 (`info`) 是一个缩短的代码，而不是含有完整信息的字符串。错误代码和字符串的映射可以参阅[生产环境错误代码参考](https://cn.vuejs.org/error-reference/#runtime-errors)。

**错误传递规则**

* 默认情况下，所有的错误都会被发送到应用级的 [`app.config.errorHandler`](https://cn.vuejs.org/api/application.html#app-config-errorhandler) (前提是这个函数已经定义)，这样这些错误都能在一个统一的地方报告给分析服务。

```js
const app = createApp(App)

app.config.errorHandler = (err, instance, info) => {
  // 处理错误，例如：报告给一个服务
  console.log(err);
  console.log(instance);
  console.log(info);
}
```

- 如果组件的继承链或组件链上存在多个 `errorCaptured` 钩子，对于同一个错误，这些钩子会被按从底至上的顺序一一调用。这个过程被称为“向上传递”，类似于原生 DOM 事件的冒泡机制。

  >father的onErrorCaptured 被调用 ---》 grandfather onErrorCaptured 被调用 

- 如果 `errorCaptured` 钩子本身抛出了一个错误，那么这个错误和原来捕获到的错误都将被发送到 `app.config.errorHandler`。

  ```js
  children(抛出错误) --> father的onErrorCaptured 被调用 --> grandfather onErrorCaptured 被调用 --> app.config.errorHandler 被调用（打印出father组件的错误） --> 父组件抛出错误 --> grandfather onErrorCaptured 被调用 --> app.config.errorHandler 被调用（打印出children组件的错误）
  ```

- `errorCaptured` 钩子可以通过返回 `false` 来阻止错误继续向上传递。即表示“这个错误已经被处理了，应当被忽略”，它将阻止其他的 `errorCaptured` 钩子或 `app.config.errorHandler` 因这个错误而被调用。

  ```js
  <script setup>
  import { onErrorCaptured } from 'vue';
  import Child from './child.vue';
  
  onErrorCaptured((err, instan, info) => {
    console.log('father onErrorCaptured 被调用 ');
    return false
  });
  </script>
  ```

    子组件抛出错误，父组件使用`onErrorCaptured()`函数捕获，并且返回false，此时，grandfather onErrorCaptured 不会被调用，app.config.errorHandler 也不会被调用

#### onRenderTracked() 

  注册一个调试钩子，当组件渲染过程中追踪到响应式依赖时调用。如果只是响应式依赖的变更或者组件更新（使用`$forceUpdate()`更新组件）只满足其中一个，那么`onRenderTracked()`方法不会被调用。

**这个钩子仅在开发模式下可用，且在服务器端渲染期间不会被调用。**

**示例：**

```vue
<script setup>
import { onRenderTracked } from 'vue'

onRenderTracked((event) => {
  debugger
})
</script>
```

#### onRenderTriggered()

注册一个调试钩子，当**响应式依赖**的变更触发了**组件渲染**时调用。如果只是响应式依赖的变更或者组件更新（使用`$forceUpdate()`更新组件）只满足其中一个，那么`onRenderTriggered()`方法不会被调用。

**这个钩子仅在开发模式下可用，且在服务器端渲染期间不会被调用。**

**示例：**

```vue
<script setup>
import { onRenderTriggered } from 'vue'

onRenderTriggered((event) => {
  debugger
})
</script>
```

#### onActivated()

  注册一个回调函数，若组件实例是 [``](https://cn.vuejs.org/api/built-in-components.html#keepalive) 缓存树的一部分，当组件被插入到 DOM 中时调用。**这个钩子在服务器端渲染期间不会被调用。**

```vue
<script setup>
import { onActivated() } from 'vue'

onActivated(() => {
  // ...
})
</script>
```

#### onDeactivated()

  注册一个回调函数，若组件实例是 [``](https://cn.vuejs.org/api/built-in-components.html#keepalive) 缓存树的一部分，当组件从 DOM 中被移除时调用。

**这个钩子在服务器端渲染期间不会被调用。**

```vue
<script setup>
import { onDeactivated() } from 'vue'

onDeactivated(() => {
  // ...
})
</script>
```

#### provide()

  提供一个值，可以被后代组件注入。

**示例：**

```vue
<script setup>
import { ref, provide } from 'vue'
import { countSymbol } from './injectionSymbols'

// 提供静态值
provide('path', '/project/')

// 提供响应式的值
const count = ref(0)
provide('count', count)

// 提供时将 Symbol 作为 key
provide(countSymbol, count)
</script>
```

  `provide()` 接受两个参数：第一个参数是要注入的 key，可以是一个字符串或者一个 symbol，第二个参数是要注入的值。

  当使用 TypeScript 时，key 可以是一个被类型断言为 `InjectionKey` 的 symbol。`InjectionKey` 是一个 Vue 提供的工具类型，继承自 `Symbol`，可以用来同步 `provide()` 和 `inject()` 之间值的类型。

  与注册生命周期钩子的 API 类似，`provide()` 必须在组件的 `setup()` 阶段同步调用。在`setTimeout()`函数使用`provide()` ，子组件使用`inject()`函数并不会收到值。

#### inject()

  注入一个由祖先组件或整个应用 (通过 `app.provide()`) 提供的值。

  假设有一个父组件已经提供了一些值，如前面 `provide()` 的例子中所示：

```vue
<script setup>
import { inject } from 'vue'
import { countSymbol } from './injectionSymbols'

// 注入不含默认值的静态值
const path = inject('path')

// 注入响应式的值
const count = inject('count')

// 通过 Symbol 类型的 key 注入
const count2 = inject(countSymbol)

// 注入一个值，若为空则使用提供的默认值
const bar = inject('path', '/default-path')

// 注入一个值，若为空则使用提供的函数类型的默认值
const fn = inject('function', () => {})

// 注入一个值，若为空则使用提供的工厂函数
const baz = inject('factory', () => new ExpensiveObject(), true)
</script>
```

  第一个参数是注入的 key。Vue 会遍历父组件链，通过匹配 key 来确定所提供的值。如果父组件链上多个组件对同一个 key 提供了值，那么离得更近的组件将会“覆盖”链上更远的组件所提供的值。如果没有能通过 key 匹配到值，`inject()` 将返回 `undefined`，除非提供了一个默认值。

  第二个参数是可选的，即在没有匹配到 key 时使用的默认值。

  第二个参数也可以是一个工厂函数，用来返回某些创建起来比较复杂的值。在这种情况下，你必须将 `true` 作为第三个参数传入，表明这个函数将作为工厂函数使用，而非值本身。

  与注册生命周期钩子的 API 类似，`inject()` 必须在组件的 `setup()` 阶段同步调用。

  当使用 TypeScript 时，key 可以是一个类型为 `InjectionKey` 的 symbol。`InjectionKey` 是一个 Vue 提供的工具类型，继承自 `Symbol`，可以用来同步 `provide()` 和 `inject()` 之间值的类型。

#### hasInjectionContext()

  如果 [inject()](https://cn.vuejs.org/api/composition-api-dependency-injection.html#inject) 可以在错误的地方 (例如 `setup()` 之外) 被调用而不触发警告，则返回 `true`。此方法适用于希望在内部使用 `inject()` 而不向用户发出警告的库。

  简单来说，就是判断在这个上下文环境中是否可以使用`inject()`获取父组件`provide()`提供的值。

```vue
<script setup>
import { inject, hasInjectionContext  } from 'vue';

const clickHandle = () => {
  if(hasInjectionContext()) {
  	// 在自定义函数中 hasInjectionContext() 返回 false
  	count = inject('count')
    count.value++;
  }
};

let count
if(hasInjectionContext()) {
  // 一般在 setup() 函数中 hasInjectionContext() 返回 true
  count = inject('count')
}
</script>
```

#### 自定义指令

  全局注册的自定义指令将正常工作。本地的自定义指令在 `<script setup>` 中不需要显式注册，但他们必须遵循 `vNameOfDirective` 这样的命名规范：

```vue
<template>
  <input v-focus placeholder="输入框">
</template>

<script setup>
const vFocus = {
  mounted: (el) => el.focus()
}
</script>
```

  在 `<script setup>` 中，任何以 `v` 开头的驼峰式命名的变量都可以被用作一个自定义指令。在上面的例子中，`vFocus` 即可以在模板中以 `v-focus` 的形式使用。

##### 指令钩子

```js
const myDirective = {
  // 在绑定元素的 attribute 前
  // 或事件监听器应用前调用
  created(el, binding, vnode, prevVnode) {
    // 下面会介绍各个参数的细节
  },
  // 在元素被插入到 DOM 前调用
  beforeMount(el, binding, vnode, prevVnode) {},
  // 在绑定元素的父组件
  // 及他自己的所有子节点都挂载完成后调用
  mounted(el, binding, vnode, prevVnode) {},
  // 绑定元素的父组件更新前调用
  beforeUpdate(el, binding, vnode, prevVnode) {},
  // 在绑定元素的父组件
  // 及他自己的所有子节点都更新后调用
  updated(el, binding, vnode, prevVnode) {},
  // 绑定元素的父组件卸载前调用
  beforeUnmount(el, binding, vnode, prevVnode) {},
  // 绑定元素的父组件卸载后调用
  unmounted(el, binding, vnode, prevVnode) {}
}
```

  指令的钩子会传递以下几种参数：

- `el`：指令绑定到的元素。这可以用于直接操作 DOM。
- `binding`：一个对象，包含以下属性。
  - `value`：传递给指令的值。例如在 `v-my-directive="1 + 1"` 中，值是 `2`。
  - `oldValue`：之前的值，仅在 `beforeUpdate` 和 `updated` 中可用。无论值是否更改，它都可用。
  - `arg`：传递给指令的参数 (如果有的话)。例如在 `v-my-directive:foo` 中，参数是 `"foo"`。
  - `modifiers`：一个包含修饰符的对象 (如果有的话)。例如在 `v-my-directive.foo.bar` 中，修饰符对象是 `{ foo: true, bar: true }`。
  - `instance`：使用该指令的组件实例。
  - `dir`：指令的定义对象。
- `vnode`：代表绑定元素的底层 VNode。
- `prevNode`：代表之前的渲染中指令所绑定元素的 VNode。仅在 `beforeUpdate` 和 `updated` 钩子中可用。

举例来说，像下面这样使用指令：

```html
<div v-example:foo.bar="baz">
```

`binding` 参数会是一个这样的对象：

```js
{
  arg: 'foo',
  modifiers: { bar: true },
  value: /* `baz` 的值 */,
  oldValue: /* 上一次更新时 `baz` 的值 */
}
```

  和内置指令类似，自定义指令的参数也可以是动态的。举例来说：

```html
<div v-example:[arg]="value"></div>
```

  这里指令的参数会基于组件的 `arg` 数据属性响应式地更新。

#### defineProps()

  为了在声明 `props` 选项时获得完整的类型推导支持，我们可以使用 `defineProps` ，它们将自动地在 `<script setup>` 中可用：

```vue
<script setup>
const props = defineProps({
  foo: String
})
</script>
```

- `defineProps` 只能在 `<script setup>` 中使用的**编译器宏**。他们不需要导入，且会随着 `<script setup>` 的处理过程一同被编译掉。
- `defineProps` 接收与 `props` 选项相同的值
- `defineProps`  在选项传入后，会提供恰当的类型推导。
- 传入到 `defineProps` 的选项会从 setup 中提升到模块的作用域。因此，传入的选项不能引用在 setup 作用域中声明的局部变量。这样做会引起编译错误。但是，它*可以*引用导入的绑定，因为它们也在模块作用域内。

##### 类型声明

  props 可以通过给 `defineProps`  传递纯类型参数的方式来声明：

```ts
const props = defineProps<{
  foo: string
  bar?: number
}>(
```

- `defineProps` 要么使用运行时声明，要么使用类型声明。同时使用两种声明方式会导致编译报错。

- 使用类型声明的时候，静态分析会自动生成等效的运行时声明，从而在避免双重声明的前提下确保正确的运行时行为。

  - 在开发模式下，编译器会试着从类型来推导对应的运行时验证。例如这里从 `foo: string` 类型中推断出 `foo: String`。如果类型是对导入类型的引用，这里的推导结果会是 `foo: null` (与 `any` 类型相等)，因为编译器没有外部文件的信息。
  - 在生产模式下，编译器会生成数组格式的声明来减少打包体积 (这里的 props 会被编译成 `['foo', 'bar']`)。

- 在 3.2 及以下版本中，`defineProps()` 的泛型类型参数只能使用类型字面量或者本地接口的引用。

  这个限制已经在 3.3 版本中解决。最新版本的 Vue 支持在类型参数的位置引用导入的和有限的复杂类型。然而，由于类型到运行时的转换仍然基于 AST，因此并不支持使用需要实际类型分析的复杂类型，例如条件类型等。你可以在单个 prop 的类型上使用条件类型，但不能对整个 props 对象使用。

##### 为声明类型添加默认值

  针对类型的 `defineProps` 声明的不足之处在于，它没有可以给 props 提供默认值的方式。为了解决这个问题，我们还提供了 `withDefaults` 编译器宏：

```ts
// PropsType.ts
export interface Props {
  msg?: string
  labels?: string[]
}

// xxx.vue
const props = withDefaults(defineProps<Props>(), {
  msg: 'hello',
  labels: () => ['one', 'two']
})
```

  上面代码会被编译为等价的运行时 props 的 `default` 选项。此外，`withDefaults` 辅助函数提供了对默认值的类型检查，并确保返回的 `props` 的类型删除了已声明默认值的属性的可选标志。

##### 校验

- **`type`**：可以是下列原生构造函数之一：`String`、`Number`、`Boolean`、`Array`、`Object`、`Date`、`Function`、`Symbol`、任何自定义构造函数，或由上述内容组成的数组。在开发模式中，Vue 会检查一个 prop 的值是否匹配其声明的类型，如果不匹配则会抛出警告。详见 [Prop 校验](https://cn.vuejs.org/guide/components/props.html#prop-validation)。

  还要注意，一个 `Boolean` 类型的 prop 会影响它在开发或生产模式下的值转换行为。详见 [Boolean 类型转换](https://cn.vuejs.org/guide/components/props.html#boolean-casting)。

- **`default`**：为该 prop 指定一个当其没有被传入或值为 `undefined` 时的默认值。对象或数组的默认值必须从一个工厂函数返回。工厂函数也接收原始 prop 对象作为参数。

- **`required`**：定义该 prop 是否必需传入。在非生产环境中，如果 required 值为[真值](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)且 prop 未被传入，一个控制台警告将会被抛出。

- **`validator`**：将 prop 值作为唯一参数传入的自定义验证函数。在开发模式下，如果该函数返回一个[假值](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) (即验证失败)，一个控制台警告将会被抛出。

```ts
defineProps({
  // 基础类型检查
  // （给出 `null` 和 `undefined` 值则会跳过任何类型检查）
  propA: Number,
  // 多种可能的类型
  propB: [String, Number],
  // 必传，且为 String 类型
  propC: {
    type: String,
    required: true
  },
  // Number 类型的默认值
  propD: {
    type: Number,
    default: 100
  },
  // 对象类型的默认值
  propE: {
    type: Object,
    // 对象或数组的默认值
    // 必须从一个工厂函数返回。
    // 该函数接收组件所接收到的原始 prop 作为参数。
    default(rawProps) {
      return { message: 'hello' }
    }
  },
  // 自定义类型校验函数
  // 在 3.4+ 中完整的 props 作为第二个参数传入
  propF: {
    validator(value, props) {
      // The value must match one of these strings
      return ['success', 'warning', 'danger'].includes(value)
    }
  },
  // 函数类型的默认值
  propG: {
    type: Function,
    // 不像对象或数组的默认，这不是一个
    // 工厂函数。这会是一个用来作为默认值的函数
    default() {
      return 'Default function'
    }
  }
})
```

- 所有 prop 默认都是可选的，除非声明了 `required: true`。
- 除 `Boolean` 外的未传递的可选 prop 将会有一个默认值 `undefined`。
- `Boolean` 类型的未传递 prop 将被转换为 `false`。这可以通过为它设置 `default` 来更改——例如：设置为 `default: undefined` 将与非布尔类型的 prop 的行为保持一致。
- 如果声明了 `default` 值，那么在 prop 的值被解析为 `undefined` 时，无论 prop 是未被传递还是显式指明的 `undefined`，都会改为 `default` 值。

  当 prop 的校验失败后，Vue 会抛出一个控制台警告 (在开发模式下)。

  如果使用了[基于类型的 prop 声明](https://cn.vuejs.org/api/sfc-script-setup.html#type-only-props-emit-declarations) ，Vue 会尽最大努力在运行时按照 prop 的类型标注进行编译。举例来说，`defineProps<{ msg: string }>` 会被编译为 `{ msg: { type: String, required: true }}`。

  除了可以校验基础类型以外，还可以校验自定义的类或者构造函数。

```ts
class Person {
  constructor(firstName, lastName) {
    this.firstName = firstName
    this.lastName = lastName
  }
}
```

  你可以将其作为一个 prop 的类型：

```ts
defineProps({
  author: Person
})
```

  Vue 会通过 `instanceof Person` 来校验 `author` prop 的值是否是 `Person` 类的一个实例。

#### defineEmits()

  为了在声明`emits` 选项时获得完整的类型推导支持，我们可以使用 `defineProps` 和，它们将自动地在 `<script setup>` 中可用：

```vue
<script setup>
const emit = defineEmits(['change', 'delete'])
// setup 代码
</script>
```

- `defineEmits` 都是只能在 `<script setup>` 中使用的**编译器宏**。他们不需要导入，且会随着 `<script setup>` 的处理过程一同被编译掉。
- `defineEmits` 接收与 `emits` 选项相同的值。
- `defineEmits` 在选项传入后，会提供恰当的类型推导。
- 传入到 `defineEmits` 的选项会从 setup 中提升到模块的作用域。因此，传入的选项不能引用在 setup 作用域中声明的局部变量。这样做会引起编译错误。但是，它*可以*引用导入的绑定，因为它们也在模块作用域内。

##### 类型声明

  emit 也可以通过给`defineEmits` 传递纯类型参数的方式来声明：

```ts
const emit = defineEmits<{
  (e: 'change', id: number): void
  (e: 'update', value: string): void
}>()

// 3.3+：另一种更简洁的语法
const emit = defineEmits<{
  change: [id: number] // 具名元组语法
  update: [value: string]
}>()
```

   `defineEmits` 要么使用运行时声明，要么使用类型声明。同时使用两种声明方式会导致编译报错。

#### defineModel() 

  这个宏可以用来声明一个双向绑定 prop，通过父组件的 `v-model` 来使用。[组件 `v-model`](https://cn.vuejs.org/guide/components/v-model.html) 指南中也讨论了示例用法。

  `defineModel()` 返回的值是一个 ref。它可以像其他 ref 一样被访问以及修改，不过它能起到在父组件和当前变量之间的双向绑定的作用：

- 它的 `.value` 和父组件的 `v-model` 的值同步；
- 当它被子组件变更了，会触发父组件绑定的值一起更新。

  这意味着你也可以用 `v-model` 把这个 ref 绑定到一个原生 input 元素上，在提供相同的 `v-model` 用法的同时轻松包装原生 input 元素：

```vue
<script setup>
const model = defineModel()
</script>

<template>
  <input v-model="model" />
</template>
```

  在底层，这个宏声明了一个 model prop 和一个相应的值更新事件。如果第一个参数是一个字符串字面量，它将被用作 prop 名称；否则，prop 名称将默认为 `"modelValue"`。在这两种情况下，你都可以再传递一个额外的对象，它可以包含 prop 的选项和 model ref 的值转换选项。

```js
// 声明 "modelValue" prop，由父组件通过 v-model 使用
const model = defineModel()
// 或者：声明带选项的 "modelValue" prop
const model = defineModel({ type: String })

// 在被修改时，触发 "update:modelValue" 事件
model.value = "hello"

// 声明 "count" prop，由父组件通过 v-model:count 使用
const count = defineModel("count")
// 或者：声明带选项的 "count" prop
const count = defineModel("count", { type: Number, default: 0 })

function inc() {
  // 在被修改时，触发 "update:count" 事件
  count.value++
}
```

  如果为 `defineModel` prop 设置了一个 `default` 值且父组件没有为该 prop 提供任何值，会导致父组件与子组件之间不同步。在下面的示例中，父组件的 `myRef` 是 undefined，而子组件的 `model` 是 1：

```js
// 子组件：
const model = defineModel({ default: 1 })

// 父组件
const myRef = ref()
```

```html
<Child v-model="myRef"></Child>
```

##### 3.4版本之前使用v-model

  父组件传入v-model

```vue
<template>
	<Child v-modle:title.customCap="msg" />
	<p>{{ msg }}</p>
</template>

<script setup>
import { ref } from 'vue'
const msg = ref('this is father components')
</script>
```

  子组件需要接收父组件传入的v-model

```vue
<template>
  <input :value="props.title"  @input="emits('update:title', $event.target.value)">
</template>

<script setup>
const props = defineProps(['titleModifiers', 'title'])
const emits = defineEmits(['update:title'])
</script>
```

  如果`v-modal`后面没有参数，默认传递的是`modalValue`，这里`v-modal:title`后面的参数是`title`，那么子组件接收的props为`title`而不是`modalValue`，并且触发的方法变为`'update:title'`，而不是`'update:modalValue'`。

  对于`v-model`修饰符，子组件要使用`props`接收，如果`v-model`没有参数，默认修饰符收集在`props.modelModifiers`对象上，在这里修饰符收集在`props.titleModifiers`对象上。

##### 参数

  组件上的 `v-model` 也可以接受一个参数：

```html
<MyComponent v-model:title="bookTitle" />
```

  在子组件中，我们可以通过将字符串作为第一个参数传递给 `defineModel()` 来支持相应的参数：

```vue
<!-- MyComponent.vue -->
<script setup>
const title = defineModel('title')
</script>

<template>
  <input type="text" v-model="title" />
</template>
```

  如果需要额外的 prop 选项，应该在 model 名称之后传递：

```js
const title = defineModel('title', { required: true })
```

##### 处理 `v-model` 修饰符

  在学习输入绑定时，我们知道了 `v-model` 有一些[内置的修饰符](https://cn.vuejs.org/guide/essentials/forms.html#modifiers)，例如 `.trim`，`.number` 和 `.lazy`。在某些场景下，你可能想要一个自定义组件的 `v-model` 支持自定义的修饰符。

  我们来创建一个自定义的修饰符 `capitalize`，它会自动将 `v-model` 绑定输入的字符串值第一个字母转为大写：

```html
<MyComponent v-model.capitalize="myText" />
```

  通过像这样解构 `defineModel()` 的返回值，可以在子组件中访问添加到组件 `v-model` 的修饰符：

```vue
<script setup>
const [model, modifiers] = defineModel()

console.log(modifiers) // { capitalize: true }
</script>

<template>
  <input type="text" v-model="model" />
</template>
```

  为了能够基于修饰符选择性地调节值的读取和写入方式，我们可以给 `defineModel()` 传入 `get` 和 `set` 这两个选项。这两个选项在从模型引用中读取或设置值时会接收到当前的值，并且它们都应该返回一个经过处理的新值。下面是一个例子，展示了如何利用 `set` 选项来应用 `capitalize` (首字母大写) 修饰符：

```vue
<script setup>
const [model, modifiers] = defineModel({
  set(value) {
    if (modifiers.capitalize) {
      return value.charAt(0).toUpperCase() + value.slice(1)
    }
    return value
  }
})
</script>

<template>
  <input type="text" v-model="model" />
</template>
```

##### 修饰符和转换器

  为了获取 `v-model` 指令使用的修饰符，我们可以像这样解构 `defineModel()` 的返回值：

```js
const [modelValue, modelModifiers] = defineModel()

// 对应 v-model.trim
if (modelModifiers.trim) {
  // ...
}
```

  当存在修饰符时，我们可能需要在读取或将其同步回父组件时对其值进行转换。我们可以通过使用 `get` 和 `set` 转换器选项来实现这一点：

```js
const [modelValue, modelModifiers] = defineModel({
  // get() 省略了，因为这里不需要它
  set(value) {
    // 如果使用了 .trim 修饰符，则返回裁剪过后的值
    if (modelModifiers.trim) {
      return value.trim()
    }
    // 否则，原样返回
    return value
  }
})
```

##### 带参数的 `v-model` 修饰符

  这里是另一个例子，展示了如何在使用多个不同参数的 `v-model` 时使用修饰符：

```html
<UserName
  v-model:first-name.capitalize="first"
  v-model:last-name.uppercase="last"
/>
```

```vue
<script setup>
const [firstName, firstNameModifiers] = defineModel('firstName')
const [lastName, lastNameModifiers] = defineModel('lastName')

console.log(firstNameModifiers) // { capitalize: true }
console.log(lastNameModifiers) // { uppercase: true}
</script>
```

##### 在ts中使用

  与 `defineProps` 和 `defineEmits` 一样，`defineModel` 也可以接收类型参数来指定 model 值和修饰符的类型：

```ts
const modelValue = defineModel<string>()
//    ^? Ref<string | undefined>

// 用带有选项的默认 model，设置 required 去掉了可能的 undefined 值
const modelValue = defineModel<string>({ required: true })
//    ^? Ref<string>

const [modelValue, modifiers] = defineModel<string, "trim" | "uppercase">()
//                 ^? Record<'trim' | 'uppercase', true | undefined>
```

#### defineExpose()

  使用 `<script setup>` 的组件是**默认关闭**的——即通过模板引用（ref）或者 `$parent` 链获取到的组件的公开实例，**不会**暴露任何在 `<script setup>` 中声明的绑定。

  可以通过 `defineExpose` 编译器宏来显式指定在 `<script setup>` 组件中要暴露出去的属性：

```vue
<script setup>
import { ref } from 'vue'

const a = 1
const b = ref(2)

defineExpose({
  a,
  b
})
</script>
```

  当父组件通过模板引用的方式获取到当前组件的实例，获取到的实例会像这样 `{ a: number, b: number }` (ref 会和在普通实例中一样被自动解包)。

  简单来说，当我们使用`ref`绑定到组件时，应该可以使用`ref`获取组件声明的方法和属性，但是对于使用`<script setup>`语法糖来说，组件默认是不向外暴露任何的属性和方法，所以我们使用`ref`获取不到组件声明的方法和属性。

  这个时候就可以使用`defineExpose()`编译宏，vue在编译的时候，会自动向外暴露你想要暴露出去的属性和方法。

#### defineOptions()

  在之前我们定义组件的名字是使用`name`属性

```vue
<script>
export default {
  name: 'father',
  setup() {
    // do soming
  }
}
</script>
```

​    对于`<script setup>`语法糖来说，我们可以一起使用`<script>`和`<script setup>`。

```vue
<script>
export default {
  name: 'father',
}
</script>
<script setup>
</script>
```

  虽然解决了一些问题，但是感觉很不友好，所以在vue3.3中，我们可以使用`defineOptions()`来定义一些`options`

  这个宏可以用来直接在 `<script setup>` 中声明组件选项，而不必使用单独的 `<script>` 块：

```vue
<script setup>
defineOptions({
  inheritAttrs: false,
  name: 'father',
  customOptions: {
    /* ... */
  }
})
</script>
```

- 仅支持 Vue 3.3+。
- 这是一个宏定义，选项将会被提升到模块作用域中，无法访问 `<script setup>` 中不是字面常数的局部变量。

#### defineSlots()

  这个宏可以用于为 IDE 提供插槽名称和 props 类型检查的类型提示。

  `defineSlots()` 只接受类型参数，没有运行时参数。类型参数应该是一个类型字面量，其中属性键是插槽名称，值类型是插槽函数。函数的第一个参数是插槽期望接收的 props，其类型将用于模板中的插槽 props。返回类型目前被忽略，可以是 `any`，但我们将来可能会利用它来检查插槽内容。

  它还返回 `slots` 对象，该对象等同于在 setup 上下文中暴露或由 `useSlots()` 返回的 `slots` 对象。

```vue
<script setup lang="ts">
const slots = defineSlots<{
  default(props: { msg: string }): any
}>()
</script>
```

- 仅支持 Vue 3.3+。

#### `useSlots()` 和 `useAttrs()`

在 `<script setup>` 使用 `slots` 和 `attrs` 的情况应该是相对来说较为罕见的，因为可以在模板中直接通过 `$slots` 和 `$attrs` 来访问它们。在你的确需要使用它们的罕见场景中，可以分别用 `useSlots` 和 `useAttrs` 两个辅助函数：

```vue
<script setup>
import { useSlots, useAttrs } from 'vue'

const slots = useSlots()
const attrs = useAttrs()
</script>
```

  `useSlots` 和 `useAttrs` 是真实的运行时函数，它的返回与 `setupContext.slots` 和 `setupContext.attrs` 等价。它们同样也能在普通的组合式 API 中使用。

# pinia

## 简介

  Pinia 是 Vue 的专属状态管理库，它允许你跨组件或页面共享状态。如果你熟悉组合式 API 的话，你可能会认为可以通过一行简单的 `export const state = reactive({})` 来共享一个全局状态。对于单页应用来说确实可以，但如果应用在服务器端渲染，这可能会使你的应用暴露出一些[安全漏洞](https://cn.vuejs.org/guide/scaling-up/ssr#cross-request-state-pollution)。 而如果使用 Pinia，即使在小型单页应用中，你也可以获得如下功能：

- Devtools 支持
  - 追踪 actions、mutations 的时间线
  - 在组件中展示它们所用到的 Store
  - 让调试更容易的 Time travel
- 热更新
  - 不必重载页面即可修改 Store
  - 开发时可保持当前的 State
- 插件：可通过插件扩展 Pinia 功能
- 为 JS 开发者提供适当的 TypeScript 支持以及**自动补全**功能。
- 支持服务端渲染

## 快速开始

### 安装

  使用pnpm安装

```bash
pnpm add pinia
```

### 使用

  首先在`main.ts`文件中导入`pinia`。使用`use()`方法使用`pinia`。

```ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const pinia = createPinia()
const app = createApp(App)

app.use(pinia)
app.mount('#app')
```

  **创建store**

  使用`defineStore()`创建`store`。它的第一个参数要求是一个**独一无二的**名字。

```js
import { defineStore } from 'pinia'

// 你可以任意命名 `defineStore()` 的返回值，但最好使用 store 的名字，同时以 `use` 开头且以 `Store` 结尾。
// (比如 `useUserStore`，`useCartStore`，`useProductStore`)
// 第一个参数是你的应用中 Store 的唯一 ID。
export const useCountStore = defineStore('count', {
  // 其他配置...
})
```

  这个**名字** ，也被用作 *id* ，是必须传入的， Pinia 将用它来连接 store 和 devtools。为了养成习惯性的用法，将返回的函数命名为 *use...* 是一个符合组合式函数风格的约定。

  `defineStore()` 的第二个参数可接受两类值：Setup 函数或 Option 对象。

* `option`对象：与Vue的option对象类似，我们也可以传入一个带有 `state`、`actions` 与 `getters` 属性的 Option 对象

  ```js
  export const useCounterStore = defineStore('counter', {
    state: () => ({ count: 0 }),
    getters: {
      double: (state) => state.count * 2,
    },
    actions: {
      increment() {
        this.count++
      },
    },
  })
  ```

    你可以认为 `state` 是 store 的数据 (`data`)，`getters` 是 store 的计算属性 (`computed`)，而 `actions` 则是方法 (`methods`)。

* setup 函数：与 Vue 组合式 API 的 [setup 函数](https://cn.vuejs.org/api/composition-api-setup.html) 相似，我们可以传入一个函数，该函数定义了一些响应式属性和方法，并且返回一个带有我们想暴露出去的属性和方法的对象。

  ```js
  import { computed, ref } from "vue"
  import { defineStore } from 'pinia'
  
  export const useCounterStore = defineStore('counter', () => {
    const count = ref(0)
    const doubleCount = computed(() => count.value * 2)
    function increment() {
      count.value++
    }
  
    return { count, doubleCount, increment }
  })
  ```

  在 *Setup Store* 中：

  - `ref()` 就是 `state` 属性
  - `computed()` 就是 `getters`
  - `function()` 就是 `actions`

    Setup store 也可以依赖于全局**提供**的属性，比如路由。任何[应用层面提供](https://vuejs.org/api/application.html#app-provide)的属性都可以在 store 中使用 `inject()` 访问，就像在组件中一样：

  ```js
  import { inject } from 'vue'
  import { useRoute } from 'vue-router'
  
  export const useSearchFilters = defineStore('search-filters', () => {
    const route = useRoute()
    // 这里假定 `app.provide('appProvided', 'value')` 已经调用过
    const appProvided = inject('appProvided')
  
    // ...
  
    return {
      // ...
    }
  })
  ```

  **使用store**

  在组件中，导入我们之前定义的store

```vue
<script setup>
import { useCounterStore } from '@/stores/counter'
// 可以在组件中的任意位置访问 `store` 变量 
const store = useCounterStore()
</script>
```

  不管option对象还是setup函数的`useCounterStore`，在`script`和`template`中访问方式是一样。

  在`script`中访问：

```js
import { useCounterStore } from '@/stores/counter'
// 可以在组件中的任意位置访问 `store` 变量 
const store = useCounterStore()

// 访问 state
const count = store.count
```

  在`template`中访问：

```vue
<template>
	count: {{ store.count }}
</template>

<script>
import { useCounterStore } from '@/stores/counter'
// 可以在组件中的任意位置访问 `store` 变量 
const store = useCounterStore()
</script>
```

`store` 是一个用 `reactive` 包装的对象，这意味着不需要在 getters 后面写 `.value`。就像 `setup` 中的 `props` 一样，**我们不能对它进行解构**

```js
const { count } = store
```

  上面的方式是错误的，因为会破坏store的响应式。

  如果需要解构变量，需要使用`pinia`中的`storeToRefs() 函数`

```js
const { count } = storeToRefs(store)
```

  对于store的`action `对象，可以直接解构

```js
const { increment } = store
```

## state

  在大多数情况下，state 都是你的 store 的核心。人们通常会先定义能代表他们 APP 的 state。在 Pinia 中，state 被定义为一个返回初始状态的函数。这使得 Pinia 可以同时支持服务端和客户端。

```js
import { defineStore } from 'pinia'

const useStore = defineStore('storeId', {
  // 为了完整类型推理，推荐使用箭头函数
  state: () => {
    return {
      // 所有这些属性都将自动推断出它们的类型
      count: 0,
      name: 'Eduardo',
      isAdmin: true,
      items: [],
      hasChanged: true,
    }
  },
})
```

### 访问 state

  默认情况下，你可以通过 `store` 实例访问 state，直接对其进行读写。

```js
const store = useStore()

store.count++
```

### 重置state

  使用[选项式 API](https://pinia.vuejs.org/zh/core-concepts/#option-stores) 时，你可以通过调用 store 的 `$reset()` 方法将 state 重置为初始值。

```js
const store = useStore()

store.$reset()
```

  在 `$reset()` 内部，会调用 `state()` 函数来创建一个新的状态对象，并用它替换当前状态。

  在 [Setup Stores](https://pinia.vuejs.org/core-concepts/#setup-stores) 中，您需要创建自己的 `$reset()` 方法：

```js
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)

  function $reset() {
    count.value = 0
  }

  return { count, $reset }
})
```

### 变更state

  除了用 `store.count++` 直接改变 store，你还可以调用 `$patch` 方法。它允许你用一个 `state` 的补丁对象在同一时间更改多个属性：

```js
store.$patch({
  count: store.count + 1,
  age: 120,
  name: 'DIO',
})
```

  上面这种方法相当于修改了state的值，对于一些集合如：数组、map等一些创建很耗时的state，如果我们只是需要添加或者删除某些内容，那么可以使用`$patch` 接受一个函数，用函数来修改数组、map等一些集合

```js
store.$patch((state) => {
  state.items.push({ name: 'shoes', quantity: 1 })
  state.hasChanged = true
})
```

### 替换 state

  **不能完全替换掉** store 的 state，因为那样会破坏其响应性。但是，你可以 *patch* 它。

```js
// 这实际上并没有替换`$state`
store.$state = { count: 24 }
// 在它内部调用 `$patch()`：
store.$patch({ count: 24 })
```

  你也可以通过变更 `pinia` 实例的 `state` 来设置整个应用的初始 state。这常用于 [SSR 中的激活过程](https://pinia.vuejs.org/zh/ssr/#state-hydration)。

```js
pinia.state.value = {}
```

### 订阅 state

  类似于 Vuex 的 [subscribe 方法](https://vuex.vuejs.org/zh/api/index.html#subscribe)，你可以通过 store 的 `$subscribe()` 方法侦听 state 及其变化。比起普通的 `watch()`，使用 `$subscribe()` 的好处是 *subscriptions* 在 *patch* 后只触发一次

```js
cartStore.$subscribe((mutation, state) => {
  // import { MutationType } from 'pinia'
  mutation.type // 'direct' | 'patch object' | 'patch function'
  // 和 cartStore.$id 一样
  mutation.storeId // 'cart'
  // 只有 mutation.type === 'patch object'的情况下才可用
  mutation.payload // 传递给 cartStore.$patch() 的补丁对象。

  // 每当状态发生变化时，将整个 state 持久化到本地存储。
  localStorage.setItem('cart', JSON.stringify(state))
})
```

  默认情况下，*state subscription* 会被绑定到添加它们的组件上 (如果 store 在组件的 `setup()` 里面)。这意味着，当该组件被卸载时，它们将被自动删除。如果你想在组件卸载后依旧保留它们，请将 `{ detached: true }` 作为第二个参数，以将 *state subscription* 从当前组件中*分离*：

```vue
<script setup>
const someStore = useSomeStore()
// 此订阅器即便在组件卸载之后仍会被保留
someStore.$subscribe(callback, { detached: true })
</script>
```

  你可以在 `pinia` 实例上使用 `watch()` 函数侦听整个 state。

```js
watch(
  pinia.state,
  (state) => {
    // 每当状态发生变化时，将整个 state 持久化到本地存储。
    localStorage.setItem('piniaState', JSON.stringify(state))
  },
  { deep: true }
)
```

## getter

  Getter 完全等同于 store 的 state 的[计算值](https://cn.vuejs.org/guide/essentials/computed.html)。可以通过 `defineStore()` 中的 `getters` 属性来定义它们。**推荐**使用箭头函数，并且它将接收 `state` 作为第一个参数：

```js
export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0,
  }),
  getters: {
    doubleCount: (state) => state.count * 2,
  },
})
```

大多数时候，getter 仅依赖 state，不过，有时它们也可能会使用其他 getter。因此，即使在使用常规函数定义 getter 时，我们也可以通过 `this` 访问到**整个 store 实例**，**但(在 TypeScript 中)必须定义返回类型**。这是为了避免 TypeScript 的已知缺陷，**不过这不影响用箭头函数定义的 getter，也不会影响不使用 `this` 的 getter**。

```ts
export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0,
  }),
  getters: {
    // 自动推断出返回类型是一个 number
    doubleCount(state) {
      return state.count * 2
    },
    // 返回类型**必须**明确设置
    doublePlusOne(): number {
      // 整个 store 的 自动补全和类型标注 ✨
      return this.doubleCount + 1
    },
  },
})
```

  访问 store 实例上的 getter：

```vue
<script setup>
import { useCounterStore } from './counterStore'

const store = useCounterStore()
</script>

<template>
	<!-- 访问 store 实例上的 getter -->
  <p>Double count is {{ store.doubleCount }}</p>
</template>
```

### 访问其他getter

  与计算属性一样，你也可以组合多个 getter。通过 `this`，你可以访问到其他任何 getter。即使你没有使用 TypeScript，你也可以用 [JSDoc](https://jsdoc.app/tags-returns.html) 来让你的 IDE 提示类型。

```js
export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0,
  }),
  getters: {
    // 类型是自动推断出来的，因为我们没有使用 `this`
    doubleCount: (state) => state.count * 2,
    // 这里我们需要自己添加类型(在 JS 中使用 JSDoc)
    // 可以用 this 来引用 getter
    /**
     * 返回 count 的值乘以 2 加 1
     *
     * @returns {number}
     */
    doubleCountPlusOne() {
      // 自动补全 ✨
      return this.doubleCount + 1
    },
  },
})
```

### 向getter传递参数

  在vue中，`computed()`可以返回的计算属性可以接收参数。但是*Getter* 只是幕后的**计算**属性，所以不可以向它们传递任何参数。不过，你可以从 *getter* 返回一个函数，该函数可以接受任意参数：

```js
export const useUserListStore = defineStore('userList', {
  getters: {
    getUserById: (state) => {
      return (userId) => state.users.find((user) => user.id === userId)
    },
  },
})
```

  并在组件中使用：

```vue
<script setup>
import { useUserListStore } from './store'
const userList = useUserListStore()
const { getUserById } = storeToRefs(userList)
// 请注意，你需要使用 `getUserById.value` 来访问
// <script setup> 中的函数
</script>

<template>
  <p>User 2: {{ getUserById(2) }}</p>
</template>
```

  请注意，当你这样做时，**getter 将不再被缓存**，它们只是一个被你调用的函数。不过，你可以在 getter 本身中缓存一些结果，虽然这种做法并不常见，但有证明表明它的性能会更好：

```js
export const useUserListStore = defineStore('userList', {
  getters: {
    getActiveUserById(state) {
      const activeUsers = state.users.filter((user) => user.active)
      return (userId) => activeUsers.find((user) => user.id === userId)
    },
  },
})
```

  上面代码中`getActiveUserById()`方法返回一个函数，对于getter返回的函数，getter不再缓存，但是我们可以使用getter缓存一些内容，比如上面的`state.users`的结果。

### 访问其他store的getter

  想要使用另一个 store 的 getter 的话，那就直接在 *getter* 内使用就好：

```js
import { useOtherStore } from './other-store'

export const useStore = defineStore('main', {
  state: () => ({
    // ...
  }),
  getters: {
    otherGetter(state) {
      // 访问其他 store 的 getter
      const otherStore = useOtherStore()
      return state.localData + otherStore.data
    },
  },
})
```

### 使用 `setup()` 时的用法

  作为 store 的一个属性，你可以直接访问任何 getter(与 state 属性完全一样)：

```vue
<script setup>
const store = useCounterStore()
store.count = 3
store.doubleCount // 6
</script>
```

### 使用mapState()

  对于 vue 的 option 的 getter 属性，`pinia`内置`mapState()`，可以将store的state映射到 vue 的getter属性上

```vue
import { mapState } from 'pinia'
import { useCounterStore } from '../stores/counter'

export default {
  computed: {
    // 允许在组件中访问 this.doubleCount
    // 与从 store.doubleCount 中读取的相同
    ...mapState(useCounterStore, ['doubleCount']),
    // 与上述相同，但将其注册为 this.myOwnName
    ...mapState(useCounterStore, {
      myOwnName: 'doubleCount',
      // 你也可以写一个函数来获得对 store 的访问权
      double: store => store.doubleCount,
    }),
  },
}
```

## action

  Action 相当于组件中的 [method](https://v3.vuejs.org/guide/data-methods.html#methods)。它们可以通过 `defineStore()` 中的 `actions` 属性来定义，**并且它们也是定义业务逻辑的完美选择。**

```js
export const useCounterStore = defineStore('main', {
  state: () => ({
    count: 0,
  }),
  actions: {
    increment() {
      this.count++
    },
    randomizeCounter() {
      this.count = Math.round(100 * Math.random())
    },
  },
})
```

  类似 [getter](https://pinia.vuejs.org/zh/core-concepts/getters.html)，action 也可通过 `this` 访问**整个 store 实例**，并支持**完整的类型标注(以及自动补全✨)**。**不同的是，`action` 可以是异步的**，你可以在它们里面 `await` 调用任何 API，以及其他 action！

```js
export const useUsers = defineStore('users', {
  state: () => ({
    userData: null,
    // ...
  }),

  actions: {
    async registerUser(login, password) {
      try {
        this.userData = await fetch('/login', {
          username, password
        })
      } catch (error) {
        return error
      }
    },
  },
})
```

  Action 可以像函数或者通常意义上的方法一样被调用：

```vue
<script setup>
const store = useCounterStore()
// 将 action 作为 store 的方法进行调用
store.randomizeCounter()
</script>
<template>
  <!-- 即使在模板中也可以 -->
  <button @click="store.randomizeCounter()">Randomize</button>
</template>
```

### 访问其他store的action

  想要使用另一个 store 的话，那你直接在 *action* 中调用就好了：

```js
import { useAuthStore } from './auth-store'

export const useSettingsStore = defineStore('settings', {
  state: () => ({
    preferences: null,
    // ...
  }),
  actions: {
    async fetchUserPreferences() {
      const auth = useAuthStore()
      if (auth.isAuthenticated) {
        this.preferences = await fetchPreferences()
      } else {
        throw new Error('User must be authenticated')
      }
    },
  },
})
```

### mapAction()

  对于 vue 的 option 对象来说，方法都是定义在 methods 属性，对于 store 的 action 来说，我们可以使用 `mapAction()` 函数将 store 的 action 方法 映射 到 vue 的 methods 上。

```vue
import { mapActions } from 'pinia'
import { useCounterStore } from '../stores/counter'

export default {
  methods: {
    // 访问组件内的 this.increment()
    // 与从 store.increment() 调用相同
    ...mapActions(useCounterStore, ['increment'])
    // 与上述相同，但将其注册为this.myOwnName()
    ...mapActions(useCounterStore, { myOwnName: 'increment' }),
  },
}
```

### 订阅 action

  你可以通过 `store.$onAction()` 来监听 action 和它们的结果。传递给它的回调函数会在 action 本身之前执行。`after` 表示在 promise 解决之后，允许你在 action 解决后执行一个回调函数。同样地，`onError` 允许你在 action 抛出错误或 reject 时执行一个回调函数。这些函数对于追踪运行时错误非常有用，类似于[Vue docs 中的这个提示](https://v3.vuejs.org/guide/tooling/deployment.html#tracking-runtime-errors)。

  `store.$onAction()`接收一个函数作为参数，这个函数接收一个参数，这个参数有以下几个值：

* name, // action 名称
*  store, // store 实例，类似 `someStore`
* args, // 传递给 action 的参数数组
*  after, // 在 action 返回或解决后的钩子
* onError, // action 抛出或拒绝的钩子

```js
store.$onAction((option) => {
  console.log(option);
})
```

  假设有这么一个store

```js
export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  getters: {
    double: (state) => state.count * 2,
  },
  actions: {
    increment(num: number) {
      console.log('increment');

      this.count += num
      if(this.count > 5) {
        throw new Error('count > 5')
      }
    },
    decrement(num: number) {
      console.log('decrement');

      this.count -= num
    },
  },
})
```

  我们在组件中添加`onAction()`订阅action

```js
store.$onAction((option) => {
  console.log('action 名称： ', option.name);
  console.log('store 实例： ', option.store);
  console.log('action 参数： ', option.args);
  
  option.after(() => {
    console.log('after');
  })

  option.onError(() => {
    console.log('error');
  })
})
```

  点击按钮更新 store 的state

```javascript
const add = () => {
  store.increment(2)
}

const sub = () => {
  store.decrement(2)
}
```

  点击 + 按钮，每次打印：

```js
action 名称：  increment
store 实例：  Proxy(Object) {$id: 'counter', $onAction: ƒ, $patch: ƒ, $reset: ƒ, $subscribe: ƒ, …}
action 参数：  [2]
decrement
after
```

  也就是说`after()`在action之后被调用，当 state 大于 5 时，action报错，此时 `after()`函数不会被调用，而`error()`函数将会被调用。

  默认情况下，*action 订阅器*会被绑定到添加它们的组件上(如果 store 在组件的 `setup()` 内)。这意味着，当该组件被卸载时，它们将被自动删除。如果你想在组件卸载后依旧保留它们，请将 `true` 作为第二个参数传递给 *action 订阅器*，以便将其从当前组件中分离：

```vue
<script setup>
const someStore = useSomeStore()
// 此订阅器即便在组件卸载之后仍会被保留
someStore.$onAction(callback, true)
</script>
```