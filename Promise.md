### Promise

#### 		创建Promise实例

​		promise用于处理异步任务。

​		如何新建一个promise实例。

```js
const p1 = new Promise((resolve, reject) => {
              setTimeout(() => {
                resolve(xxx)
                reject(xxx)
              }, 2000)
            })
```

​		通过new Promise生成Promise实例。Promise构造函数接收函数作为参数，该函数又接收2个参数，resolve和reject。两个都是方法。在Promise构造函数的回调函数(参数函数)中处理异步任务，成功时调用resolve()方法，将结果传递，失败时调用reject()方法，将错误信息传递。



#### 	Promise状态

  1.   **Fulfilled**

       表示成功的状态，此时可以调用then()

  2.   **Rejected**

       表示失败的状态，此时可以调用catch()

  3.   **Pending**

       不是成功状态，也不是失败状态，表示Promise初始化状态。



#### 	Promise API

##### 	1. then()

​		实例方法Promise.prototype.then()，可以获取Promise成功状态的值。

```javascript
const p1 = new Promise((resolve, reject) => {
              setTimeout(() => {
                resolve(1)
              }, 2000)
            })
p1.then((res) => {
  console.log(res) // 控制台输出1
})
```

​		创建Promise实例，并调用resolve()方法将成功状态的值传递。通过实例then()获取值。多次调用

resolve()方法只有第一个传递的值才会成功。

​		then()方法每次返回一个新的Promise实例，如果在then()方法继续return值，又可以继续通过链式调用then()方法获取上一个then()方法return的值。

​		另外一种获取方法。

```javascript
const p1 = new Promise((resolve, reject) => {
              setTimeout(() => {
                resolve(1)
              }, 2000)
            }).then((res) => {
							console.log(res) //控制台输出1
            })
```

​	

##### 	2. catch()

​		实例方法Promise.prototype.catch()，可以获取Promise失败状态的值。

```javascript
const p1 = new Promise((resolve, reject) => {
              setTimeout(() => {
                reject('失败了')
              }, 2000)
            })
p1.catch((err) => {
  console.log(err) // 控制台输出失败了
})
```

​		通过catch()方法获取reject()方法传递失败的状态。

​		另一种获取失败状态的方法

```javascript
const p1 = new Promise((resolve, reject) => {
              setTimeout(() => {
                reject('失败了')
              }, 2000)
            }).then((err) => {
							console.log(err) //控制台输出失败了
            })
```



##### 		3. finally()

​		实例方法Promise.prototype.finally()，不管Promise对象的状态是否成功还是失败的状态，最终都会调用finally()方法。

```javascript
const p1 = new Promise((resolve, reject) => {
              setTimeout(() => {
                resolve(1)
              }, 2000)
            })
p1.then((res) => {
  console.log(res) // 控制台输出1
})
p1.finally((arg) => {
  console.log(2, arg) // 控制台输出2 , undefined
})
```

​		finally()方法不接受任何参数，只是不管Promise的状态如何都会执行的操作。



##### 		4. Promise.resolve()

​		相当于一个语法糖

```javascript
const p1 = Promise.resolve(1)

// 相当于
const p1 = new Promise((resolve, rejrct) => {
	resolve(1)
})
```

​		上面都有通过then()方法获取成功状态

​		该方法用于快速创建一个成功状态的Promise实例，还可以将一个具有then()方法的对象转换成Promise对象，或将一个普通对象、原始值转换成一个Promise对象。



##### 	5.Promise.reject()

​		相当于一个语法糖

```javascript
const p1 = Promise.reject('出错了')

// 相当于
const p1 = new Promise((resolve, reject) => {
	reject('出错了')
})
```

​		上面都有通过catch()方法获取失败状态



##### 	6. Promise.all()

​		all()方法接收一个数组作为参数，数组的每一个值都是Promise实例，如果不是Promise实例，则会通过Promise.resolve()将其转换为Promise对象。当参数数组所有的Promise状态都是resolve时，就会调用Promise.all()的then()方法，但只要参数数组中有一个状态是reject时，则只会调用Promise.all()的catch()方法，并将第一个数组参数状态为reject的所传递的值，传递给Promise.all()的catch()

  		1. 当数组所有Promise实例状态都为resolve时

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 2000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(7)
      }, 10000)
    })

		const p = Promise.all([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		此时控制台等待10s后才输出[5, 6, 7]，all()是一个集中处理Promise的方法。

  		2. 当某个Promise实例状态是reject

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 2000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(7)
      }, 10000)
    })

		const p = Promise.all([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		上面代码4s后输出6。数组参数p2，p3的状态为reject，此时Promise.all()方法调用catch()获取错误，由于p2是第一个状态为reject的Promise对象。所有控制台输出6。

  3.   当数组参数有自己的catch方法时

       当数组参数有自己的catch方法时，就是参数状态为reject，Promise.all()会走then()方法。

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 2000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(6)
      }, 4000)
    }).catch(err => console.log(err))

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(7)
      }, 10000)
    })

		const p = Promise.all([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		由于p2参数有自己的catch()方法，所以Promise.all()会走then()方法，控制台输出[5, undefined, 7]



##### 	6. Promise.race()

​		与all()方法一样，用于并发处理多个异步任务。但race()方法只获取处理速度最快的一个Promise对象。

race()方法接收一个数组作为参数，数组每个值都是Promise对象，如果不是，则会通过Promise.resolve()将其转换为Promise对象。

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 2000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(7)
      }, 10000)
    })

		const p = Promise.race([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		由于p1的状态第一个改变，且状态为resolve，所以控制台输出5。并且Promise.race()调用的是then()

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 5000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(7)
      }, 10000)
    })

		const p = Promise.race([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		由于p2的状态第一个改变，且状态为reject，所以控制台输出6。并且Promise.race()调用的是catch()



##### 		7. Promise.allSettled()

​		用于并发处理Promise对象。

​		allSettled()方法接收一个数组为参数，数组每个值都为Promise对象，如果不是则会通过Promise.resolve()方法将其转换为Promise对象。不管参数数组中的每一个Promise对象状态是resolve还是reject。allSettled()方法返回的Promise对象的状态都为resolve。

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 5000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(7)
      }, 10000)
    })

		const p = Promise.allSettled([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })

// 参数数组每个Promise对象都是reject时
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(5)
      }, 5000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(7)
      }, 10000)
    })

		const p = Promise.allSettled([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		结果都是then()方法被调用。

​		通过then()方法获取的是一个数组，数组每一个值都为一个对象。

​		当Promise.allSettled()的数组参数接受的Promise状态为resolve时，通过Promise.allSettled().then()方法获取的相对应的对象时具有两个属性status，value。

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 5000)
    })

		const p = Promise.allSettled([p1])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		控制台打印[{status: 'fulfilled', value: 5}]；status表示p1的状态("fulfilled"和resolve代表同一个意思，resolve只是个人习惯，正确的是"fulfilled")；value获取的值是p1通过resolve()方法传递过来的值。

​		当Promise.allSettled()的数组参数接受的Promise状态为reject时，通过Promise.allSettled().then()方法获取的相对应的对象时具有两个属性status，reason。

```javascript
    const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject('出错了')
      }, 5000)
    })

		const p = Promise.allSettled([p1])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		控制台打印[{{status: 'rejected', reason: '出错了'}}]；status表示p1的状态；reason获取的值是p1通过reject()方法传递过来的错误信息。



##### 		8. Promise.any()

​		any()方法接收一个数组为参数，数组每一个值为Promise对象，如果不是则通过Promise.resolve()转换。参数数组中只要有一个Promise对象状态是resolve，则any()方法返回的Promise状态为resolve。只有全部是reject时，则any()方法返回的Promise状态为reject。

​		当any()方法返回的Promise状态为resolve，调用then()方法返回使any()改变状态的第一个Promise所传递的值。

```javascript
const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(5)
      }, 5000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(7)
      }, 10000)
    })

		const p = Promise.any([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		控制台输出5，由于p1的状态是resolve，且是第一个，所以any()方法通过then()获取的是5。

​		当参数数组所有的Promise对象状态为reject时

```javascript
const p1 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(5)
      }, 5000)
    })

    const p2 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(6)
      }, 4000)
    })

    const p3 =  new Promise((resolve, reject) => {
      setTimeout(() => {
        reject(7)
      }, 10000)
    })

		const p = Promise.any([p1, p2, p3])
    p.then((res) => {
      console.log(res);
    }).catch((err) => {
      console.log(err);
    })
```

​		通过catch()方法获得

​		AggregateError: All promises were rejected

​		字符串