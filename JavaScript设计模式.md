# Java设计模式

### 简介

   在面向对象的过程中，有23种可以用来解决面向对象的编程存在某些陷阱问题的模式。这些模式**并不是算法或者具体的实现**。它们更像是**想法、观点和抽象**，辅助你去解决一些特定问题。

  根据要素的不同模式的实现也各不相同，重要的是模式背后的概念，它可以帮助我们更好地解决问题。

  设计模式是一套被反复使用的、多数人知晓的、经过分类编目的、代码设计经验的总结。使用设计模式是为了重用代码、让代码更容易被他人理解、保证代码可靠性。 毫无疑问，设计模式于己于他人于系统都是多赢的，设计模式使代码编制真正工程化，设计模式是软件工程的基石，如同大厦的一块块砖石一样。

**优点**

* 可以提高程序员的思维能力、编程能力和设计能力。
* 使程序设计更加标准化、代码编程更加工程化，使软件开发效率大大提升，从而缩短软件开发周期。
* 使用设计模式的代码可重用性高、可读性强、可靠性高、灵活性好、可维护性强。

### 设计模式准则

  做什么事都需要遵循一些准则，设计模式也不例外。我们在设计一些设计模式时，一般遵循如下七项基本原则，它们分别是:

1. 单一职责原则 (Single Responsibility Principle)
2. 开放-关闭原则 (Open-Closed Principle)
3. 里氏替换原则 (Liskov Substitution Principle)
4. 依赖倒转原则 (Dependence Inversion Principle)
5. 接口隔离原则 (Interface Segregation Principle)
6. 迪米特法则（Law Of Demeter）
7. 组合/聚合复用原则 (Composite/Aggregate Reuse Principle)

#### 1.单一职责原则 SRP

  **单一职责原则**表示一个模块的组成元素之间的功能相关性。从软件变化的角度来看，就一个类而言，应该仅有一个让它变化的原因；通俗地说，即**一个类只负责一项职责**。

  控制类的粒度大小、将对象解耦、提高其内聚性。

  对类来说的， 即一个类应该只负责一项职责。如类 A 负责两个不同职责：职责 1，职责 2。当职责 1 需求变更而改变 A 时，可能造成职责 2 执行错误，所以需要将类 A 的粒度分解为 A1，A2。

  比如一个交通工具类。

```java
class Vehicle{  
    public void run(String vehicle){  
        System.out.println(vehicle + "在公路上跑");  
    }  
}  
public class Client{  
    public static void main(String[] args){  
        Vehicle vehicle = new Vehicle();  
        vehicle.run("汽车");  
        vehicle.run("摩托车");  
        vehicle.run("飞机");  
    }  
}  
```

  在后来发现新问题，并不是所有的交通工具都在公路上跑，比如飞机是在天上飞的，修改时如果遵循单一职责原则的话，那么需要将 Vehicle 类进行拆分为`RoadVehicle`类、`AirVehicle`类、`WaterVehicle`类，代码如下：

```java
class RoadVehicle{  
    public void run(String vehicle){  
        System.out.println(vehicle + "在公路上跑");  
    }  
}  

class AirVehicle{  
    public void run(String vehicle){  
        System.out.println(vehicle + "在天上飞");  
    }  
}  

class WaterVehicle{  
    public void run(String vehicle){  
        System.out.println(vehicle + "在水中行驶");  
    }  
}  
  
public class Client{  
    public static void main(String[] args){  
        RoadVehicle roadVehicle = new RoadVehicle();  
        roadVehicle.run("汽车");  
        roadVehicle.run("摩托车");  
        AirVehicle airVehicle = new AirVehicle();  
        airVehicle.run("飞机"); 
    }  
}  
```

  在实际工作中，如果这样修改的话开销是很大的，除了将原来的 Vehicle 类分解为`RoadVehicle`类、`AirVehicle`类、`WaterVehicle`类以外还需要修改客户端（`Client 类`），而直接修改类 Vehicle 类来达到目的虽然违背了单一职责原则，但是在方法的级别上，还是遵守单一职责原则。代码如下:

```java
class Vehicle{  
    public void run(String vehicle){  
        System.out.println(vehicle + "在公路上跑");  
    }  
    public void runWater(String vehicle){  
        System.out.println(vehicle + "在水中行驶");  
    }  
    public void runAir(String vehicle){  
        System.out.println(vehicle + "在天上飞");  
    }  
}  

public class Client{  
    public static void main(String[] args){  
        Vehicle vehicle = new Vehicle();  
        vehicle.run("汽车");  
        vehicle.run("摩托车");  
        vehicle.runAir("飞机");  
    }  
}  
```

  **注意事项**

* 降低类的复杂度，一个类只负责一项职责。
* 提高类的可读性
* 降低变更引起的风险
* 通常情况下，我们应当遵守单一职责原则，只有逻辑足够简单，才可以在代码级违反单一职责原则；只有类中方法数量足够少，可以在方法级别保持单一职责原则

  

#### 2. 开放-关闭原则 OCP

  **开放-关闭原则表示软件实体 (类、模块、函数等等) 应该是可以被扩展的，但是不可被修改。(Open for extension, close for modification)，简单来说就是对扩展开放，对修改关闭。**

  如果一个软件能够满足 OCP 原则，那么它将有两项优点：

1. 能够扩展已存在的系统，能够提供新的功能满足新的需求，因此该软件有着很强的适应性和灵活性。
2. 已存在的模块，特别是那些重要的抽象模块，不需要被修改，那么该软件就有很强的稳定性和持久性。

  举个简单例子，这里有个生产电脑的公司，根据输入的类型，生产出不同的电脑，代码如下:

```java
interface Computer {}
class Macbook implements Computer {}
class Surface implements Computer {}
class Factory {
    public Computer produceComputer(String type) {
        Computer c = null;
        if(type.equals("macbook")){
            c = new Macbook();
        }else if(type.equals("surface")){
            c = new Surface();
        }
        return c;
    }   
}
```

  显然上面的代码违背了开放 - 关闭原则，如果需要添加新的电脑产品，那么修改 produceComputer 原本已有的方法，正确的方式如下：

显然上面的代码违背了开放 - 关闭原则，如果需要添加新的电脑产品，那么修改 produceComputer 原本已有的方法，正确的方式如下：

```java
interface Computer {}
class Macbook implements Computer {}
class Surface implements Computer {}
interface Factory {
    public Computer produceComputer();
}
class AppleFactory implements Factory {
    public Computer produceComputer() {
        return new Macbook();
    }
}
class MSFactory implements Factory {
    public Computer produceComputer() {
        return new Surface();
    }
}
```

  正确的方式应该是将 Factory 抽象成接口，让具体的工厂(如苹果工厂，微软工厂)去实现它，生产它们公司相应的产品，这样写有利于扩展，如果这是需要新增加戴尔工厂生产戴尔电脑，我们仅仅需要创建新的电脑类和新的工厂类，而不需要去修改已经写好的代码。

  总结：

1. OCP 可以具有良好的可扩展性，可维护性。
2. 不可能让一个系统的所有模块都满足 OCP 原则，我们能做到的是尽可能地不要修改已经写好的代码，已有的功能，而是去扩展它。

#### 3. 里氏替换原则 LSP 

* 继承包含这样一层含义：父类中凡是已经实现好的方法，实际上是在设定规范和契约，虽然它不强制要求所有的子类必须遵循这些契约，但是如果子类对这些已经实现的方法任意修改，就会对整个继承体系造成破坏。
* 继承在给程序设计带来便利的同时， ， 也带来了弊端。比如使用继承会给程序带来 侵入性，程序的可移植性降低，
  增加对象间的耦合性，如果一个类被其他的类所继承，则当这个类需要修改时，必须考虑到所有的子类，并且
  父类修改后，所有涉及到子类的功能都有可能产生故障
* 问题提出： 在编程中，如何正确的使用继承? => 里氏替换原则

  **基本介绍**

* 里氏替换原则(Liskov Substitution Principle)在 1988 年，由麻省理工学院的以为姓里的女士提出的。
* 如果对每个类型为 T1 的对象 o1，都有类型为 T2 的对象 o2，使得以 T1 定义的所有程序 P 在所有的对象 o1 都
  代换成 o2 时，程序 P 的行为没有发生变化，那么类型 T2 是类型 T1 的子类型。 换句话说，所有引用基类的地
  方必须能透明地使用其子类的对象。
*  在使用继承时，遵循里氏替换原则，在 子类中尽量不要重写父类的方法
* 里氏替换原则告诉我们，继承实际上让两个类耦合性增强了，在适当的情况下，可以通过 聚合 ， 组合 ，依赖来
  解决问题。.

  **里氏替换原则的重点在不影响原功能，而不是不覆盖原方法。**

  继承包含这样一层含义：父类中凡是已经实现好的方法（相对于抽象方法而言），实际上是在设定一系列的规范和契约，虽然它不强制要求所有的子类必须遵从这些契约，但是如果子类对这些非抽象方法任意修改，就会对整个继承体系造成破坏。而里氏替换原则就是表达了这一层含义。

  举个例子，我们需要完成一个两数相减的功能：

```java
class A{  
    public int func1(int a, int b){  
        return a-b;  
    }  
}  
```

  后来，我们需要增加一个新的功能：完成两数相加，然后再与100求和，由类B来负责。即类B需要完成两个功能：

- 两数相减
- 两数相加，然后再加100

  由于类A已经实现了第一个功能，所以类B继承类A后，只需要再完成第二个功能就可以了，代码如下:

```java
class B extends A{  
    public int func1(int a, int b){  
        return a+b;  
    }  
      
    public int func2(int a, int b){  
        return func1(a,b)+100;  
    }  
}  
```

  我们发现原来原本运行正常的相减功能发生了错误，原因就是类 B 在给方法起名时无意中重写了父类的方法，造成了所有运行相减功能的代码全部调用了类 B 重写后的方法，造成原来运行正常的功能出现了错误。在实际编程中，我们常常会通过重写父类的方法来完成新的功能，这样写起来虽然简单，但是整个继承体系的复用性比较差，特别是运行多态比较频繁的时候。

  里氏替换原则通俗的来讲就是：子类可以扩展父类的功能，但不能改变父类原有的功能。

  解决的办法是：原来的父类和子类都继承一个更通俗的基类，原有的继承关系去掉，采用依赖，聚合，组合等关系代替。

```java
class Base{  
    public int func1(int a, int b){  
        return a-b;  
    }  
}  

class A extends Base{  
    public int func1(int a, int b){  
        return a-b;  
    }  
}  

class B extends Base{  
    public int func1(int a, int b){  
        return a+b;  
    }  
      
    public int func2(int a, int b){  
        return func1(a,b)+100;  
    }  
}  
```

  如果B需要使用到A类，那么可以使用组合。

```java
class B extends Base{  
   // 组合关系
    private A a = new A();
  
    public int func1(int a, int b){  
        return a+b;  
    }  
      
    public int func2(int a, int b){  
        return func1(a,b)+100;  
    }  
    // 假设需要使用到 A 的方法
    public int func(int a, int b){  
        return this.a.func1(a,b);  
    }  
}  
```

#### 4. 依赖倒转原则 DIP

  依赖倒转原则(Dependence Inversion Principle)是指：
* 高层模块不应该依赖低层模块，二者都应该依赖其抽象
* 抽象不应该依赖细节，细节应该依赖抽象
* 依赖倒转(倒置)的中心思想是 面向接口编程
* 依赖倒转原则是基于这样的设计理念：相对于细节的多变性，抽象的东西要稳定的多。以抽象为基础搭建的架构比以细节为基础的架构要稳定的多。在 java 中，抽象指的是接口或抽象类，细节就是具体的实现类
* 使用接口或抽象类的目的是制定好规范，而不涉及任何具体的操作，把展现细节的任务交给他们的实现类去完成
* 低层模块尽量都要有抽象类或接口，或者两者都有，程序稳定性更好.
* 变量的声明类型尽量是抽象类或接口, 这样我们的变量引用和实际对象间，就存在一个缓冲层，利于程序扩展和优化
* 继承时遵循 里氏替换原则

  **依赖倒转原则的核心思想就是面向接口编程**，思考下面这样一个场景：比如有个Person类可以接收消息。

```java
class Email{  
    public String getInfo(){  
        return "电子邮件信息xxxx";  
    }  
}  
  
class Person{  
    public void receive(Email email){  
        System.out.println(email.getInfo());  
    }  
}  
  
public class Client{  
    public static void main(String[] args){  
        Person person = new Person();  
        person.receive(new Email());  
    }  
}  
```

  这种实现功能的方式比较简单，但是如果我们获取的信息不再是Email，有可能是微信、短信之类的信息，那么Person类需要增加想应的方法。

  解决思路：添加的一个抽象类或者接口，表示接收者，这样Person类与这个接口或抽象类发生依赖。

  只要微信、短信、email只要实现接口就可以了

```java
interface IReceiver {
  	public String getInfo();
}

class Email implements IReceiver{  
    public String getInfo(){  
        return "电子邮件信息xxxx";  
    }  
}  
  
class Person{  
    public void receive(IReceiver receiver){  
        System.out.println(receiver.getInfo());  
    }  
}  
  
public class Client{  
    public static void main(String[] args){  
        Person person = new Person();  
        person.receive(new Email());  
    }  
}  
```



**依赖倒转原则的核心就是要我们面向接口编程，理解了面向接口编程，也就理解了依赖倒转。**

#### 5. 接口隔离原则 ISP

  接口隔离原则，其 "隔离" 并不是准备的翻译，真正的意图是 “分离” 接口(的功能)

  接口隔离原则强调：**客户端不应该依赖它不需要的接口；一个类对另一个类的依赖应该建立在最小的接口上。**

![img](D:\typora复制的图片\v2-ec9b282b367e9c148a7963b5b23c60e7_720w.webp)

  从图中可以看出，类 A 依赖于 接口 I 中的方法 1，2，3 ，类 B 是对类 A 的具体实现。类 C 依赖接口 I 中的方法 1，4，5，类 D 是对类 C 的具体实现。对于类B和类D来说，**虽然他们都存在着用不到的方法（也就是图中红色字体标记的方法），但由于实现了接口I，所以也必须要实现这些用不到的方法。**

  用代码表示:

```java
interface I {  
    public void method1();  
    public void method2();  
    public void method3();  
    public void method4();  
    public void method5();  
}  
  
class A{  
    public void depend1(I i){  
        i.method1();  
    }  
    public void depend2(I i){  
        i.method2();  
    }  
    public void depend3(I i){  
        i.method3();  
    }  
}  
  
class B implements I{  
	 // 类 B 只需要实现方法 1，2, 3，而其它方法它并不需要，但是也需要实现
    public void method1() {  
        System.out.println("类 B 实现接口 I 的方法 1");  
    }  
    public void method2() {  
        System.out.println("类 B 实现接口 I 的方法 2");  
    }  
    public void method3() {  
        System.out.println("类 B 实现接口 I 的方法 3");  
    }  
    public void method4() {}  
    public void method5() {}  
}  
  
class C{  
    public void depend1(I i){  
        i.method1();  
    }  
    public void depend2(I i){  
        i.method4();  
    }  
    public void depend3(I i){  
        i.method5();  
    }  
}  


class D implements I{  
	// 类 D 只需要实现方法 1，4，5，而其它方法它并不需要，但是也需要实现
    public void method1() {  
        System.out.println("类 D 实现接口 I 的方法 1");  
    }  
    public void method2() {}  
    public void method3() {}  
    public void method4() {  
        System.out.println("类 D 实现接口 I 的方法 4");  
    }  
    public void method5() {  
        System.out.println("类 D 实现接口 I 的方法 5");  
    }  
}  
  
public class Client{  
    public static void main(String[] args){  
        A a = new A();  
        a.depend1(new B());  
        a.depend2(new B());  
        a.depend3(new B());  
          
        C c = new C();  
        c.depend1(new D());  
        c.depend2(new D());  
        c.depend3(new D());  
    }  
}  
```

  可以看出，如果接口定义的过于臃肿，只要接口中出现的方法，不管依赖于它的类是否需要该方法，实现类都必须去实现这些方法，这就不符合接口隔离原则，如果想符合接口隔离原则，就必须对接口 I 如下图进行拆分：

![img](D:\typora复制的图片\v2-7611098e41bcfbf5113d978b47fc8466_720w.webp)

  代码可修改为如下：



```java
interface I1 {  
    public void method1();  
}  
  
interface I2 {  
    public void method2();  
    public void method3();  
}  
  
interface I3 {  
    public void method4();  
    public void method5();  
}  
  
class A{  
    public void depend1(I1 i){  
        i.method1();  
    }  
    public void depend2(I2 i){  
        i.method2();  
    }  
    public void depend3(I2 i){  
        i.method3();  
    }  
}  
  
class B implements I1, I2{  
    public void method1() {  
        System.out.println("类 B 实现接口 I1 的方法 1");  
    }  
    public void method2() {  
        System.out.println("类 B 实现接口 I2 的方法 2");  
    }  
    public void method3() {  
        System.out.println("类 B 实现接口 I2 的方法 3");  
    }  
}  
  
class C{  
    public void depend1(I1 i){  
        i.method1();  
    }  
    public void depend2(I3 i){  
        i.method4();  
    }  
    public void depend3(I3 i){  
        i.method5();  
    }  
}  
  
class D implements I1, I3{  
    public void method1() {  
        System.out.println("类 D 实现接口 I1 的方法 1");  
    }  
    public void method4() {  
        System.out.println("类 D 实现接口 I3 的方法 4");  
    }  
    public void method5() {  
        System.out.println("类 D 实现接口 I3 的方法 5");  
    }  
}  
```

  总结：

1. 接口隔离原则的思想在于建立单一接口，尽可能地去细化接口，接口中的方法尽可能少
2. 但是凡事都要有个度，如果接口设计过小，则会造成接口数量过多，使设计复杂化。所以一定要适度。

#### 6. 迪米特法则 LOD

  迪米特法则又称为最少知道原则，它表示一个对象应该对其它对象保持最少的了解。通俗来说就是，只与直接的朋友通信。

* 一个对象应该对其他对象保持最少的了解
* 类与类关系越密切，耦合度越大
* 迪米特法则(Demeter Principle)又叫 最少知道原则，即一个类 对自己依赖的类知道的越少越好。也就是说，对于
  被依赖的类不管多么复杂，都尽量将逻辑封装在类的内部。对外除了提供的 public 方法，不对外泄露任何信息
* 迪米特法则还有个更简单的定义：只与直接的朋友通信
* 直接的朋友：每个对象都会与其他对象有耦合关系，只要两个对象之间有耦合关系，我们就说这两个对象之间是朋友关系。耦合的方式很多，依赖，关联，组合，聚合等。其中，我们称出现 成员变量， 方法参数， 方法返回值中的类为直接的朋友，而出现在局部变量中的类不是直接的朋友。也就是说，陌生的类最好不要以局部变量的形式出现在类的内部

#### 7. 组合/聚合复用原则 CRP

  组合/聚合复用原则就是在一个新的对象里面使用一些已有的对象，使之成为新对象的一部分; 新的对象通过向这些对象的委派达到复用已有功能的目的。

  在面向对象的设计中，如果直接继承基类，会破坏封装，因为继承将基类的实现细节暴露给子类；如果基类的实现发生了改变，则子类的实现也不得不改变；从基类继承而来的实现是静态的，不可能在运行时发生改变，没有足够的灵活性。于是就提出了组合/聚合复用原则，也就是在实际开发设计中，**尽量使用组合/聚合，不要使用类继承**。

  举个简单的例子，在某家公司里的员工分为经理，工作者和销售者。如果画成 UML 图可以表示为：

![img](D:\typora复制的图片\v2-dbf9093579ffaf66877abd22a387dcd9_720w.png)

  但是这样违背了组合聚合复用原则，继承会将 Employee 类中的方法暴露给子类。如果要遵守组合聚合复用原则，可以将其改为：

![img](D:\typora复制的图片\v2-924d21f47ff2b5cb65163078c9d01c1a_720w.png)

  这样做降低了类与类之间的耦合度，Employee 类的变化对其它类造成的影响相对较少。

  总结：

1. 总体说来，组合/聚合复用原则告诉我们：组合或者聚合好过于继承。
2. 聚合组合是一种 “黑箱” 复用，因为细节对象的内容对客户端来说是不可见的。

### 设计原则核心思想

* 找出应用中可能变化之处，把它们独立出来，不要和那些不需要变化的代码混在一起
* 针对接口编程，而不是针对实现编程
* 为了交互对象之间的松耦合设计而努力

### UML类图

#### 简介

  在UML的静态机制中类图是一个重点，它不但是设计人员关心的核心，更是实现人员关注的核心。建模工具也主要根据类图来产生代码。类图在UML的9个图中占据了一个相当重要的地位。James Rumbaugh对类的定义是：类是具有相似结构、行为和关系的一组对象的描述符。类是面向对象系统中最重要的构造块。类图显示了一组类、接口、协作以及他们之间的关系。在UML中问题域最终要被逐步转化，通过类来建模，通过编程语言构建这些类从而实现系统。类加上他们之间的关系就构成了类图，类图中还可以包含接口、包等元素，也可以包括对象、链等实例。接口在类图中通过版型来表示<<interface>>

  简单理解UML类图是用于描述类（对象）本身的组成和类（对象）之间的各种静态关系。

  类之间的关系：依赖、泛化（继承）、实现、关联、聚合和组合。

![img](D:/typora复制的图片/v2-e6a48521352fff8270e753ea4a79d9fb_720w.webp)

#### 依赖关系

  依赖（Dependency）关系是一种弱关联关系。如果对象A用到对象B，但是和B的关系不是太明显的时候，就可以把这种关系看作是依赖关系。如果对象A依赖于对象B，则 A “use a” B。比如驾驶员和汽车的关系，驾驶员使用汽车，二者之间就是依赖关系。

  在UML类图中，依赖关系用**一个带虚线的箭头**表示，由使用方指向被使用方，表示使用方对象持有被使用方对象的引用。

  依赖关系在Java中的具体代码表现形式为**B为A的构造器**或**方法中的局部变量**、**方法或构造器的参数**、**方法的返回值**，或者**A调用B的静态方法**

  下面我们用代码清单1和代码清单2所示的Java代码来演示对象和对象之间的依赖关系。

代码清单1所示的`B`类定义了一个成员变量 `field1`，一个普通方法 `method1()` 和一个静态方法 `method2()`。

```java
//代码清单1 B.java
public class B {
  public String field1;   //成员变量

  public void method1() {
    System.println("在类B的方法1中");
  }

  public static void method2() {                 //静态方法
    System.out.println("在类B的静态方法2中");
  }
}
```

  代码清单2所示的`A`类依赖于`B`类，在`A`类中定义了四个方法，分别演示四种依赖形式。

```java
/* 代码清单2 A.java
  A依赖于B
*/

public class A {
  public void method1() {
    //A依赖于B的第一种表现形式：B为A的局部变量
    B b = new B();
    b.method1();
  }

  public void method2() {
    //A依赖于B的第二种表现形式： 调用B的静态方法
    B.method2();
  }

  public void method3(B b)  {
    //A依赖于B的第三种表现形式：B作为A的方法参数
    String s = b.field1;
  }

  //A依赖于B的第四种表现形式：B作为A的方法的返回值
  public B method4() {
    return new B();
  }
}
```

#### 泛化关系

  泛化关系（Generalization）是指对象与对象之间的继承关系。如果对象A和对象B之间的“is a”关系成立，那么二者之间就存在继承关系，对象B是父对象，对象A是子对象。例如，一个年薪制员工“is a”员工，很显然年薪制员工Salary对象和员工Employee对象之间存在继承关系，Employee对象是父对象，Salary对象是子对象。

  在UML类图中，泛化关系用**空心三角和实线组成的箭头**表示，从子类指向父类，在Java代码中，对象之间的泛化关系可以直接翻译为关键字 `extends`。

#### 实现关系

  实现关系是指接口及其实现类之间的关系。在UML类图中，实现关系用**空心三角和虚线**组成的箭头来表示，从实现类指向接口。在Java代码中，实现关系可以直接翻译为关键字 `implements`。

#### 关联关系

  关联关系（Association）是指对象和对象之间的连接，它使一个对象知道另一个对象的属性和方法。在Java中，关联关系的代码表现形式为一个对象含有另一个对象的引用。也就是说，如果一个对象的类代码中，包含有另一个对象的引用，那么这两个对象之间就是关联关系。

  关联关系有`单向关联和双向关联`。如果两个对象都知道（即可以调用）对方的公共属性和操作，那么二者就是双向关联。如果只有一个对象知道（即可以调用）另一个对象的公共属性和操作，那么就是单向关联。大多数关联都是单向关联，单向关联关系更容易建立和维护，有助于寻找可重用的类。

  在UML图中，双向关联关系用带双箭头的实线或者无箭头的实线双线表示。单向关联用一个带箭头的实线表示，箭头指向被关联的对象，如图9所示。这就是导航性（Navigatity）。

#### 聚合关系与组合关系

  聚合（Aggregation）是关联关系的一种特例，它体现的是整体与部分的拥有关系，即 “has a” 的关系。此时整体与部分之间是可分离的，它们可以具有各自的生命周期，部分可以属于多个整体对象，也可以为多个整体对象共享，所以聚合关系也常称为共享关系。例如，公司部门与员工的关系，一个员工可以属于多个部门，一个部门撤消了，员工可以转到其它部门。

  在UML图中，聚合关系用空心菱形加实线箭头表示，空心菱形在整体一方，箭头指向部分一方。

  组合（Composition）也是关联关系的一种特例，它同样体现整体与部分间的包含关系，即 “contains a” 的关系。但此时整体与部分是不可分的，部分也不能给其它整体共享，作为整体的对象负责部分的对象的生命周期。这种关系比聚合更强，也称为强聚合。如果`A`组合`B`，则`A`需要知道`B`的生存周期，即可能`A`负责生成或者释放`B`，或者`A`通过某种途径知道`B`的生成和释放。

  例如，人包含头、躯干、四肢，它们的生命周期一致。当人出生时，头、躯干、四肢同时诞生。当人死亡时，作为人体组成部分的头、躯干、四肢同时死亡。

  在UML图中，组合关系用实心菱形加实线箭头表示，实心菱形在整体一方，箭头指向部分一方。

  在Java代码形式上，聚合和组合关系中的部分对象是整体对象的一个成员变量。但是，在实际应用开发时，两个对象之间的关系到底是聚合还是组合，有时候很难区别。在Java中，仅从类代码本身是区分不了聚合和组合的。如果一定要区分，那么如果在删除整体对象的时候，必须删掉部分对象，那么就是组合关系，否则可能就是聚合关系。从业务角度上来看，如果作为整体的对象必须要部分对象的参与，才能完成自己的职责，那么二者之间就是组合关系，否则就是聚合关系。

  例如，汽车与轮胎，汽车作为整体，轮胎作为部分。如果用在二手车销售业务环境下，二者之间就是聚合关系。因为轮胎作为汽车的一个组成部分，它和汽车可以分别生产以后装配起来使用，但汽车可以换新轮胎，轮胎也可以卸下来给其它汽车使用。如果用在驾驶系统业务环境上，汽车如果没有轮胎，就无法完成行驶任务，二者之间就是一个组合关系。再比如网上书店业务中的订单和订单项之间的关系，如果订单没有订单项，也就无法完成订单的业务，所以二者之间是组合关系。而购物车和商品之间的关系，因为商品的生命周期并不被购物车控制，商品可以被多个购物车共享，因此，二者之间是聚合关系。

### 设计模式分类

#### 创建型模式

  单例模式、抽象工厂模式、原型模式、建造者模式、工厂模式。

#### 结构型模式

  适配器模式、桥接模式、装饰模式、组合模式、外观模式、享元模式、代理模式

#### 行为模式

  模板方法模式、命令模式、访问者模式、迭代器模式、观察者模式、中介者模式、备忘录模式、解释器模式（Interpreer 模式）、状态模式、策略模式、职责链模式（责任链模式）。



### 单例模式

#### 简介

  单例模式是创建型设计模式的一种。就是采取一定的方法保证在整个软件系统中，对于某个类**只能存在一个对象实例**，如Hibernate、jQuery。

#### 单例模式的分类

* **饿汉式（静态常量）**
* **饿汉式（静态代码块）**
* 懒汉式（线程不安全）
* 懒汉式（线程安全，同步方法）
* 懒汉式（线程安全，同步代码块）
* **双重检查**
* **静态内部块**
* **枚举**

##### 饿汉式（静态常量）

  创建步骤如下：

* 构造器私有化（防止new）
* 类的内部创建对象
* 向外暴露一个静态的公共方法。getInstance

  代码实现：

  `java`实现

```java
class Singleton {
  
  // 构造器私有化
  private Singleton() {
    
  }
  
  // 本类内部创建实例对象
  private final static Singleton instance = new Singleton();
  
  // 提供一个公有的静态方法，返回实例对象
  public static Singleton getInstance() {
    return instance;
  }
}
```

  `typescript`实现

```typescript
class Singleton {
  private constructor() {

  }

  private static instance = new Singleton()

  public static getInstance() {
    return this.instance;
  }
}
```

  由于`javascript`不能私有化`constructor`，所以不能实现构造器私有化，但是可以使用静态常量实现单例模式。

```javascript
class Singleton {
  static #instance;

  constructor(x) {
    if(Singleton.#instance) {
      return Singleton.#instance
    }

    this.x = x;
    Singleton.#instance = this;
  }
}
```

相对于`java`来说优缺点说明： 

  **优点：**这种写法比较简单，就是在类装载的时候就完成实例化。避免了线程同 步问题。

  **缺点：** 

  1、在类装载的时候就完成实例化，没有达到Lazy Loading的效果。如果从始 至终从未使用过这个实例，则会造成内存的浪费 

  2、这种方式基于classloder机制避免了多线程的同步问题，不过，instance在类装载 时就实例化，在单例模式中大多数都是调用getInstance方法， 但是导致类装载 的原因有很多种，因此不能确定有其他的方式（或者其他的静态方法）导致类 装载，这时候初始化instance就没有达到lazy loading的效果 

 **结论：**这种单例模式可用，可能造成内存浪费。

##### 饿汉式（静态代码块）

  与饿汉式（静态常量）相似，只不过将 new 的实例对象放入到静态代码块中。

  `java`代码实现

```java
class Singleton {
  
  // 构造器私有化
  private Singleton() {
    
  }
 
  private final static Singleton instance;
  
  // 静态代码块，只会运行一次
  static {
    // 本类内部创建实例对象
    instance = new Singleton()
  }
  
  // 提供一个公有的静态方法，返回实例对象
  public static Singleton getInstance() {
    return instance;
  }
}
```

  `typescript`代码实现

```typescript
class Singleton {
  private constructor() {

  }

  private static instance;
  
  // 静态代码块
  static {
    this.instance = new Singleton();
  }

  public static getInstance() {
    return this.instance;
  }
}
```

  `javascript`代码实现

```javascript
class Singleton {

  constructor(x) {
    return Singleton.#instance
  }

  static #instance;

  // 静态代码块
  static {
    this.#instance = new Singleton()
  }

  static getInstance() {
    return this.#instance
  }
}
```

> >   ES2022 引入了[静态块](https://github.com/tc39/proposal-class-static-block)（static block），允许在类的内部设置一个代码块，在类生成时运行且只运行一次，主要作用是对静态属性进行初始化。以后，新建类的实例时，这个块就不运行了。
> >
> >   每个类允许有多个静态块，每个静态块中只能访问之前声明的静态属性。另外，静态块的内部不能有`return`语句。
> >
> >   静态块内部可以使用类名或`this`，指代当前类。
> >
> >   除了静态属性的初始化，静态块还有一个作用，就是将私有属性与类的外部代码分享。

  优缺点与静态常量的饿汉式一样。

##### 懒汉式（线程不安全）

  只有在使用到实例时才去new。

  `java`代码实现

```java
class Singleton {
  
  // 构造器私有化
  private Singleton() {
    
  }
 
  private final static Singleton instance;
  
  // 提供一个公有的静态方法，返回实例对象
  public static Singleton getInstance() {
    if(instance == null) {
      instance = new Singleton()
    }
    
    return instance;
  }
}
```

  `typescript`代码实现

```typescript
class Singleton {
  private constructor() {

  }

  private static instance;

  public static getInstance() {
    if(!this.instance) {
      this.instance = new Singleton()
    }
    return this.instance
  }
}
```

  如果`javascript`没有使用new来创建实例也是可以使用的。

  **优点**：起到了Lazy Loading（使用时才会new）的效果，但是只能在单线程下使用。

  **缺点**：如果在多线程下，一个线程进入了if (singleton == null)判断语句块，还未来得及往下执行，另一个线程也通过了这个判断语句，这时便会产生多个实例。所以在多线程环境下不可使用这种方式 

   **结论**：在实际开发中，不要使用这种方式

  由于JavaScript是主线程（单线程），所以不必担心会出现线程安全问题，如果使用worker_server情况可能不一样。

##### 懒汉式(线程安全，同步方法)

  `java`代码实现

```java
class Singleton {
  
  // 构造器私有化
  private Singleton() {
    
  }
 
  private final static Singleton instance;
  
  // 提供一个公有的静态方法，返回实例对象
  public static synchronized Singleton getInstance() {
    if(instance == null) {
      instance = new Singleton()
    }
    
    return instance;
  }
}
```

   **优点**：解决了线程不安全问题 

   **缺点**：效率太低了，每个线程在想获得类的实例时候，执行`getInstance()`方法都要进行同步。而其实这个方法只执行一次实例化代码就够了，后面的想获得该类实例， 直接return就行了。方法进行同步效率太低 

   **结论**：在实际开发中，不推荐使用这种方式

##### 懒汉式(线程安全，同步代码块)

  `java`代码实现

```java
class Singleton {
  
  // 构造器私有化
  private Singleton() {
    
  }
 
  private final static Singleton instance;
  
  // 提供一个公有的静态方法，返回实例对象
  public static Singleton getInstance() {
    if(instance == null) {
      synchronized(Singleton.class) {
        instance = new Singleton()
      } 
    }
    
    return instance;
  }
}
```

  这种写法更不靠谱，因为`synchronized()`方法调用时，第一个线程执行完了，第二个线程可能还会创建，不靠谱。

  这种方式，本意是想对第四种实现方式的改进，因为前面同步方法效率太低， 改为同步产生实例化的的代码块 2) 但是这种同步并不能起到线程同步的作用。跟第3种实现方式遇到的情形一 致，假如一个线程进入了if (singleton == null)判断语句块，还未来得及往下执行， 另一个线程也通过了这个判断语句，这时便会产生多个实例

  **结论**：在实际开发中，不能使用这种方

##### 双重检查

  `java`代码实现

```java
class Singleton {
  // volatile 防止构造方法的指令重排
  private static volatile Singleton instance;
  
  // 构造器私有化
  private Singleton() {
    
  }
  
  // 提供一个公有的静态方法，返回实例对象
  public static Singleton getInstance() {
    if(instance == null) {
      synchronized(Singleton.class) {
        if(instance == null) {
          instance = new Singleton()
        }
      } 
    }
    return instance;
  }
}
```

  Double-Check概念是多线程开发中常使用到的，如代码中所示，我们进行了两 次if (singleton == null)检查，这样就可以保证线程安全了。

  这样，实例化代码只用执行一次，后面再次访问时，判断if (singleton == null)， 直接return实例化对象，也避免的反复进行方法同步.

  线程安全；延迟加载；效率较高

  **结论**：在实际开发中，推荐使用这种单例设计模式

##### 静态内部类

  `java`代码实现

```java
class Singleton {  
  // 构造器私有化
  private Singleton() {
    
  }
  
  // 静态内部类
  private static class SingletonInstance {
    private static final Singleton INSTANCE = new Singleton();
  }
  
  // 提供一个公有的静态方法，返回实例对象
  public static Singleton getInstance() {
    return SingletonInstance.INSTANCE;
  }
}
```

   这种方式采用了类装载的机制来保证初始化实例时只有一个线程。

   静态内部类方式在Singleton类被装载时并不会立即实例化，而是在需要实例 时，调用getInstance方法，才会装载SingletonInstance类，从而完成Singleton的实例化。

  类的静态属性只会在第一次加载类的时候初始化，所以在这里，JVM帮助我们 保证了线程的安全性，在类进行初始化时，别的线程是无法进入的。 

  优点：避免了线程不安全，利用静态内部类特点实现延迟加载，效率高

  结论：推荐使用。

##### 枚举

  `java`代码实现

```java
enum Singlenton {
  INSTANCE,
  public void sayOk() {
    System.out.println('ok')
  }
}
```

   这借助JDK1.5中添加的枚举来实现单例模式。不仅能避免多线程同步问题，而 且还能防止反序列化重新创建新的对象。这种方式是Effective Java作者Josh Bloch 提倡的方式

   **结论**：推荐使用

##### 总结

  单例模式保证了系统内存中该类只存在一个对象，节省了系统资源，对于一些需要频繁创建销毁的对象，使用单例模式可以提高系统性能 

  当想实例化一个单例类的时候，必须要记住使用相应的获取对象的方法，而不是使 用new

  单例模式使用的场景：需要频繁的进行创建和销毁的对象、创建对象时耗时过多或耗费资源过多(即：重量级对象)，但又经常用到的对象、工具类对象、频繁访问数据库或文件的对象(比如数据源、session工厂等。

### 简单工厂模式

#### 简介

  简单工厂模式是属于创建型模式，又叫做静态工厂方法（Static Factory Method）模式，但不属于23种GOF设计模式之一。 简单工厂模式是由一个工厂对象决定创建出哪一种产品类的实例。 简单工厂模式是工厂模式家族中最简单实用的模式，可以理解为是不同工厂模式的一个特殊实现。

#### 结构

* 抽象产品 ：定义了产品的规范，描述了产品的主要特性和功能。 
* 具体产品 ：实现或者继承抽象产品的子类 
* 具体工厂 ：提供了创建产品的方法，调用者通过该方法来获取产品。

#### 例子

  假设有个咖啡店，店里可以点咖啡，还有包括店里一些咖啡产品，假设咖啡产品有美式咖啡（Americano）和拿铁咖啡（Latte）。

  根据客人的口味，咖啡可以加糖、加奶；所以将咖啡抽象成一个抽象类。

```java
public abstract class Coffee {
	public abstract String getName();
  
  public void addSugar() {
    System.out.println('加糖');
  }
  
    public void addMilk() {
    System.out.println('加奶');
  }
}
```

  那么咖啡产品继承与这个咖啡的抽象类

```java
public class AmericanoCoffee extends Coffee {
	public String getName() {
    return '美式咖啡';
  }
}
```

```java
public class LatteCoffee extends Coffee {
	public String getName() {
    return '拿铁咖啡';
  }
}
```

  在店里客人可以点咖啡。

```java
public class CoffeeStore {
	public String orderCoffee(String type) {
    Coffee coffee = null;
    
    if('americano'.equals(type)) {
      coffee = new AmericanoCoffee();
    } else if('latte'.equals(type)) {
      coffee = new LatteCoffee();
    } else {
      throw new RuntimeException('对不起，没有该类咖啡')
    }
    
    coffee.addSugar();
    coffee.addMilk();
    
    return coffee;
  }
}
```

  假如我们需要加另一类咖啡（卡布奇洛），那么就需要更改CoffeeStore类，CoffeeStore类不仅与AmericanoCoffee类和LatteCoffee类耦合，还要与新增的其他咖啡产品类耦合，违背了开闭原则。如果不仅有一家店，如果还有分店，外卖之类的，还要修改客户端的代码，所以需要创建一个工厂类。

```java
public class SimpleCoffeeFactory {
	public String orderCoffee(String type) {
    Coffee coffee = null;
    
    if('americano'.equals(type)) {
      coffee = new AmericanoCoffee();
    } else if('latte'.equals(type)) {
      coffee = new LatteCoffee();
    } else {
      throw new RuntimeException('对不起，没有该类咖啡')
    }
    
    
    return coffee;
  }
}
```

  修改CoffeeStore类

```java
public class CoffeeStore {
	public String orderCoffee(String type) {
    SimpleCoffeeFactory factory = new SimpleCoffeeFactory();
    
    Coffee coffee = factory.createCoffee(type);
    
    coffee.addSugar();
    coffee.addMilk();
    
    return coffee;
  }
}
```

  工厂（factory）处理创建对象的细节，一旦有了SimpleCoffeeFactory，CoffeeStore类中的 orderCoffee()就变成此对象的客户，后期如果需要Coffee对象直接从工厂中获取即可。这样也就 解除了和Coffee实现类的耦合，同时又产生了新的耦合，CoffeeStore对象和 SimpleCoffeeFactory工厂对象的耦合，工厂对象和商品对象的耦合。 

  后期如果再加新品种的咖啡，我们势必要需求修改SimpleCoffeeFactory的代码，违反了开闭原 则。工厂类的客户端可能有很多，比如创建美团外卖等，这样只需要修改工厂类的代码，省去其他的修 改操作。

  **优点：**封装了创建对象的过程，可以通过参数直接获取对象。把对象的创建和业务逻辑层分开，这样以后就避免了修改客户代码，如果要实现新产品直接修改工厂类，而不需要在原代码中修改，这样就降低了客户代码修改的可能性，更加容易扩展。 

  **缺点：** 增加新产品时还是需要修改工厂类的代码，违背了“开闭原则”。

#### 静态工厂

  在开发中也有一部分人将工厂类中的创建对象的功能定义为静态的，这个就是静态工厂模式，它也不是 23种设计模式中的。代码如下：

```java
public class SimpleCoffeeFactory {
	public static Coffee createCoffee(String type) {
		Coffee coffee = null;
		if("americano".equals(type)) {
			coffee = new AmericanoCoffee();
		} else if("latte".equals(type)) {
			coffee = new LatteCoffee();
		}
			return coffe;
		}
}
```

### 工厂方法模式

  假设咖啡可以有不同地区的咖啡，使用简单工厂模式，创建不同的简单工厂类，比如BJCoffeeSimpleFactory、 LDCoffeeSimpleFactory 等等.从当前这个案例来说，也是可以的，但是考虑到项目的规模，以及软件的可维护性、可扩展性并不是特别好，针对上例中的缺点，使用工厂方法模式就可以完美的解决，完全遵循开闭原则。所以使用工厂方法模式比较好。

#### 简介

  定义一个用于创建对象的接口，让子类决定实例化哪个产品类对象。工厂方法使一个产品类的实例化延迟到其工厂的子类（将实际创建对象的工作推迟到子类中）。

#### 结构

* 抽象工厂（Abstract Factory）：提供了创建产品的接口，调用者通过它访问具体工厂的工厂 方法来创建产品。 
* 具体工厂（ConcreteFactory）：主要是实现抽象工厂中的抽象方法，完成具体产品的创建。 
* 抽象产品（Product）：定义了产品的规范，描述了产品的主要特性和功能。 
* 具体产品（ConcreteProduct）：实现了抽象产品角色所定义的接口，由具体工厂来创建，它同 具体工厂之间一一对应。

#### 例子

  抽象工厂：

```java
public interface CoffeeFactory {
	Coffee createCoffee();
}
```

  具体工厂：

```java
public class LatteCoffeeFactory implements CoffeeFactory {
	public Coffee createCoffee() {
		return new LatteCoffee();
	}
}

public class AmericanCoffeeFactory implements CoffeeFactory {
  public Coffee createCoffee() {
  	return new AmericanCoffee();
  }
}

```

  咖啡店类：

```java
public class CoffeeStore {
  private CoffeeFactory factory;
  public CoffeeStore(CoffeeFactory factory) {
  	this.factory = factory;
	}
  
	public Coffee orderCoffee(String type) {
  	Coffee coffee = factory.createCoffee();
    coffee.addMilk();
    coffee.addsugar();
    return coffee;
  }
}
```

  从以上的编写的代码可以看到，要增加产品类时也要相应地增加工厂类，不需要修改工厂类的代码了， 这样就解决了简单工厂模式的缺点。 

  工厂方法模式是简单工厂模式的进一步抽象。由于使用了多态性，工厂方法模式保持了简单工厂模式的优点，而且克服了它的缺点。

  **优点：** 用户只需要知道具体工厂的名称就可得到所要的产品，无须知道产品的具体创建过程； 在系统增加新的产品时只需要添加具体产品类和对应的具体工厂类，无须对原工厂进行任何修改， 满足开闭原则； 

  **缺点：** 每增加一个产品就要增加一个具体产品类和一个对应的具体工厂类，这增加了系统的复杂度。

### 抽象工厂模式

#### 简介

  前面介绍的工厂方法模式中考虑的是一类产品的生产，如畜牧场只养动物、电视机厂只生产电视机、传 智播客只培养计算机软件专业的学生等。 

  这些工厂只生产同种类产品，同种类产品称为同等级产品，也就是说：工厂方法模式只考虑生产同等级 的产品，但是在现实生活中许多工厂是综合型的工厂，能生产多等级（种类） 的产品，如电器厂既生 产电视机又生产洗衣机或空调，大学既有软件专业又有生物专业等。 

  抽象工厂模式将考虑多等级产品的生产，将同一个具体工厂所生产的位于不同等级的一组 产品称为一个产品族，下图所示横轴是产品等级，也就是同一类产品；纵轴是产品族，也就是同一品牌 的产品，同一品牌的产品产自同一个工厂。

   抽象工厂模式是一种为访问类提供一个创建一组相关或相互依赖对象的接口，且访问类无须指定所要产品的具体类就 能得到同族的不同等级的产品的模式结构。

#### 结构

* 抽象工厂（Abstract Factory）：提供了创建产品的接口，它包含多个创建产品的方法，可以 创建多个不同等级的产品。 
* 具体工厂（Concrete Factory）：主要是实现抽象工厂中的多个抽象方法，完成具体产品的创建。 
* 抽象产品（Product）：定义了产品的规范，描述了产品的主要特性和功能，抽象工厂模式有多 个抽象产品。 
* 具体产品（ConcreteProduct）：实现了抽象产品角色所定义的接口，由具体工厂来创建，它 同具体工厂之间是多对一的关系。

#### 例子

  现咖啡店业务发生改变，不仅要生产咖啡还要生产甜点，如提拉米苏、抹茶慕斯等，要是按照工厂方法 模式，需要定义提拉米苏类、抹茶慕斯类、提拉米苏工厂、抹茶慕斯工厂、甜点工厂类，很容易发生类 爆炸情况。其中拿铁咖啡、美式咖啡是一个产品等级，都是咖啡；提拉米苏、抹茶慕斯也是一个产品等 级；拿铁咖啡和提拉米苏是同一产品族（也就是都属于意大利风味），美式咖啡和抹茶慕斯是同一产品 族（也就是都属于美式风味）。所以这个案例可以使用抽象工厂模式实现。

  抽象工厂：

```java
public interface DessertFactory {
  Coffee createCoffee();
  Dessert createDessert();
}
```

  具体工厂：

```java
//美式甜点工厂
public class AmericanDessertFactory implements DessertFactory {
  public Coffee createCoffee() {
    return new AmericanCoffee();
  }
  
  public Dessert createDessert() {
    return new MatchaMousse();
  }
}

//意大利风味甜点工厂
public class ItalyDessertFactory implements DessertFactory {
  public Coffee createCoffee() {
  	return new LatteCoffee();
  }
  
  public Dessert createDessert() {
 	 	return new Tiramisu();
  }
}
```

如果要加同一个产品族的话，只需要再加一个对应的工厂类即可，不需要修改其他的类

  **优点：** 当一个产品族中的多个对象被设计成一起工作时，它能保证客户端始终只使用同一个产品族中的对象。 

  **缺点：** 当产品族中需要增加一个新的产品时，所有的工厂类都需要进行修改，不能使用不同的产品族中的对象。

#### 使用场景

* 当需要创建的对象是一系列相互关联或相互依赖的产品族时，如电器工厂中的电视机、洗衣机、空 调等。 
* 系统中有多个产品族，但每次只使用其中的某一族产品。如有人只喜欢穿某一个品牌的衣服和鞋。 
* 系统中提供了产品的类库，且所有产品的接口相同，客户端不依赖产品实例的创建细节和内部结 构。

  输入法换皮肤，一整套一起换。生成不同操作系统的程序。

### 工厂模式总结

* 工厂模式的意义 将实例化对象的代码提取出来，放到一个类中统一管理和维护，达到和主项目的依赖关系的解耦。从而提高项目的扩展和维护性。
* 三种工厂模式 (简单工厂模式、工厂方法模式、抽象工厂模式) 
* 设计模式的依赖抽象原则

  创建对象实例时，不要直接 new 类, 而是把这个new 类的动作放在一个工厂的方法中，并返回。有的书上说，变量不要直接持有具体类的引用。不要让类继承具体类，而是继承抽象类或者是实现interface(接口) ，不要覆盖基类中已经实现的方法。

### 原型模式

#### 简介

  用一个已经创建的实例作为原型，通过复制该原型对象来创建一个和原型对象相同的新对象。原型模式是一种创建型设计模式，允许一个对象再创建另外一个可定制的对象， 无需知道如何创建的细节 

  作原理是:通过将一个原型对象传给那个要发动创建的对象，这个要发动创建 的对象通过请求原型对象拷贝它们自己来实施创建，即 对象.clone()

#### 结构

  原型模式包含如下角色： 

* 抽象原型类：规定了具体原型对象必须实现的的 clone() 方法。
* 具体原型类：实现抽象原型类的 clone() 方法，它是可被复制的对象。 
* 访问类：使用具体原型类中的 clone() 方法来复制新的对象。

#### 例子

  原型模式的克隆分为浅克隆和深克隆。

> > 浅克隆：创建一个新对象，新对象的属性和原来对象完全相同，对于非基本类型属性，仍指向原 有属性所指向的对象的内存地址。 深克隆：创建一个新对象，属性中引用的其他对象也会被克隆，不再指向原有对象地址。

  Java中的Object类中提供了 clone() 方法来实现浅克隆。 Cloneable 接口是上面的类图中的抽 象原型类，而实现了Cloneable接口的子实现类就是具体的原型类。代码如下：

```java
public class Realizetype implements Cloneable {
  public Realizetype() {
  	System.out.println("具体的原型对象创建完成！");
  }
  
  @Override
  protected Realizetype clone() throws CloneNotSupportedException {
    System.out.println("具体原型复制成功！");
    return (Realizetype) super.clone();
  }
}

```

  PrototypeTest（测试访问类）：

```java
public class PrototypeTest {
  public static void main(String[] args) throws CloneNotSupportedException {
    Realizetype r1 = new Realizetype();
    Realizetype r2 = r1.clone();
    System.out.println("对象r1和r2是同一个对象？" + (r1 == r2));
  }
}
```

#### JavaScript原型模式

  从设计模式的角度讲，原型模式是用于创建对象的一种模式，如果我们想要创建一个对象， 一种方法是先指定它的类型，然后通过类来创建这个对象。原型模式选择了另外一种方式，我们 不再关心对象的具体类型，而是找到一个对象，然后通过克隆来创建一个一模一样的对象。 

  既然原型模式是通过克隆来创建对象的，那么很自然地会想到，如果需要一个跟某个对象一 模一样的对象，就可以使用原型模式。

  原型模式的实现关键，是语言本身是否提供了clone方法。ECMAScript 5提供了Object.create 方法，可以用来克隆对象。代码如下：

```javascript
var Plane = function(){ 
 this.blood = 100; 
 this.attackLevel = 1; 
 this.defenseLevel = 1; 
}; 

var plane = new Plane(); 

plane.blood = 500; 
plane.attackLevel = 10; 
plane.defenseLevel = 7; 

var clonePlane = Object.create( plane ); 

console.log( clonePlane ); 
```

```javascript
// 在不支持 Object.create 方法的浏览器中，则可以使用以下代码：
Object.create = Object.create || function( obj ){ 
 var F = function(){}; 
 F.prototype = obj; 
 return new F(); 
}
```

  `Object.create()`方法如何使用？

  `Object.create()`方法接收两个参数，`proto`和`propertiesObject（可选）`。`Object.create()`方法首先会创建一个新的空对象，将第一个参数作为空对象的原型对象（`{}.__proto__ = proto`），第二个参数不为undefined时，传入一个对象，其身上的可枚举属性将为空对象添加指定的属性值和对应的属性描述符，这些属性修饰符与[`Object.defineProperties()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties) 的第二个参数一致。

  原型模式提供了另外一种创建对象的方式，通过克隆对象，我们就不用再关心对象的具体类 型名字。这就像一个仙女要送给三岁小女孩生日礼物，虽然小女孩可能还不知道飞机或者船怎么 说，但她可以指着商店橱柜里的飞机模型说“我要这个”。 当然在 JavaScript 这种类型模糊的语言中，创建对象非常容易，也不存在类型耦合的问题。 从设计模式的角度来讲，原型模式的意义并不算大 。但 JavaScript 本身是一门基于原型的面向对 象语言，它的对象系统就是使用原型模式来搭建的，在这里称之为原型编程范型也许更合适。 

  事实上，JavaScript 中的根对象是 Object.prototype 对象。Object.prototype 对象是一个空的 对象。我们在 JavaScript 遇到的每个对象，实际上都是从 Object.prototype 对象克隆而来的， Object.prototype 对象就是它们的原型。

```javascript
function Person( name ){ 
 this.name = name; 
}; 

Person.prototype.getName = function(){ 
 return this.name; 
}; 

var a = new Person( 'sven' ) 
console.log( a.name ); // 输出：sven 
console.log( a.getName() ); // 输出：sven 
console.log( Object.getPrototypeOf( a ) === Person.prototype ); // true
```

  在这里 Person 并不是类，而是函数构造器，JavaScript 的函数既可以作为普通函数被调用， 也可以作为构造器被调用。当使用 new 运算符来调用函数时，此时的函数就是一个构造器。 用 new 运算符来创建对象的过程，实际上也只是先克隆 `Object.prototype` 对象，再进行一些其他额 外操作的过程。

#### 浅拷贝和深拷贝

  对于数据类型是基本数据类型的成员变量，浅拷贝会直接进行值传递，也就是将 该属性值复制一份给新的对象。

  对于数据类型是引用数据类型的成员变量，比如说成员变量是某个数组、某个类 的对象等，那么浅拷贝会进行引用传递，也就是只是将该成员变量的引用值（内 存地址）复制一份给新的对象。因为实际上两个对象的该成员变量都指向同一个 实例。在这种情况下，在一个对象中修改该成员变量会影响到另一个对象的该成 员变量值 

  浅拷贝是使用默认的 clone()方法来实现

  复制对象的所有基本数据类型的成员变量值

  为所有引用数据类型的成员变量申请存储空间，并复制每个引用数据类型成员变 量所引用的对象，直到该对象可达的所有对象。也就是说，对象进行深拷贝要对 整个对象进行拷贝 

  深拷贝实现方式1：重写clone方法来实现深拷贝 

  深拷贝实现方式2：通过对象序列化实现深拷贝(推荐)

#### 注意事项

* 创建新的对象比较复杂时，可以利用原型模式简化对象的创建过程，同时也能够提 高效率
* 不用重新初始化对象，而是动态地获得对象运行时的状态
* 如果原始对象发生变化(增加或者减少属性)，其它克隆对象的也会发生相应的变化， 无需修改代码
* 在实现深克隆的时候可能需要比较复杂的代码
* 缺点：需要为每一个类配备一个克隆方法，这对全新的类来说不是很难，但对已有 的类进行改造时，需要修改其源代码，违背了ocp原则。

### 建造者模式

#### 简介

  **建造者模式（Builder Pattern） 又叫生成器模式**，是一种对象构建模式。它可以将复杂对象的建造过程抽象出来（抽象类别），使这个抽象过程的不同实现方法可以构造出不同表现（属性）的对象（将一个复杂对象的构建与表示分离，使得同样的构建过程可以创建不同的表示。将一个复杂对象的构建与表示分离，使得同样的构建过程可以创建不同的表示。）。

* 分离了部件的构造(由Builder来负责)和装配(由Director负责)。 从而可以构造出复杂的对 象。这个模式适用于：某个对象的构建过程复杂的情况。 
* 由于实现了构建和装配的解耦。不同的构建器，相同的装配，也可以做出不同的对象；相同的构建 器，不同的装配顺序也可以做出不同的对象。也就是实现了构建算法、装配算法的解耦，实现了更 好的复用。
* 建造者模式可以将部件和其组装过程分开，一步一步创建一个复杂的对象。用户只需要指定复杂对 象的类型就可以得到该对象，而无须知道其内部的具体构造细节。

#### 结构

  建造者（Builder）模式包含如下角色： 

* 抽象建造者类（Builder）：这个接口规定要实现复杂对象的那些部分的创建，并不涉及具体的部件对象的创建。 
* 具体建造者类（ConcreteBuilder）：实现 Builder 接口，完成复杂产品的各个部件的具体创建方法。在构造过程完成后，提供产品的实例。 
* 产品类（Product）：要创建的复杂对象（具体产品）。 
* 指挥者类（Director）：调用具体建造者来创建复杂对象的各个部分，在指导者中不涉及具体产品的信息，只负责保证对象各部分完整创建或按某种顺序创建。

![image-20221019175319726](D:/typora复制的图片/image-20221019175319726.png)

#### 例子

  生产自行车是一个复杂的过程，它包含了车架，车座等组件的生产。而车架又有碳纤维，铝合金等材质 的，车座有橡胶，真皮等材质。对于自行车的生产就可以使用建造者模式。 

  这里Bike是产品，包含车架，车座等组件；Builder是抽象建造者，MobikeBuilder和 OfoBuilder是具体的建造者；Director是指挥者。

```java
//自行车类
public class Bike {
  private String frame;
  private String seat;
  
  public String getFrame() {
  	return frame;
  }
  
  public void setFrame(String frame) {
  	this.frame = frame;
  }
  
  public String getSeat() {
  	return seat;
  }
  
  public void setSeat(String seat) {
  	this.seat = seat;
  }
}
```

```java
// 抽象 builder 类
public abstract class Builder {
  protected Bike mBike = new Bike();
  
  public abstract void buildFrame();
  public abstract void buildSeat();
  public abstract Bike createBike();
}
```

```java
//摩拜单车Builder类
public class MobikeBuilder extends Builder {
  
	@Override
  public void buildFrame() {
  	mBike.setFrame("铝合金车架");
  }
  
  @Override
  public void buildSeat() {
  	mBike.setSeat("真皮车座");
  }
  
  @Override
  public Bike createBike() {
  	return mBike;
  }
}
```

```java
//ofo单车Builder类
public class OfoBuilder extends Builder {
  @Override
  public void buildFrame() {
  	mBike.setFrame("碳纤维车架");
  }
  
  @Override
  public void buildSeat() {
  	mBike.setSeat("橡胶车座");
  }
  
  @Override
  public Bike createBike() {
  	return mBike;
  }
}
```

```java
//指挥者类
public class Director {
  private Builder mBuilder;
  
  public Director(Builder builder) {
  	mBuilder = builder;
  }
  
  public void setBuilder(Builder builder) {
    this.mBuilder = builder;
  }
  
  public Bike construct() {
  	mBuilder.buildFrame();
  	mBuilder.buildSeat();
  	return mBuilder.createBike();
  }
}
```

```java
//测试类
public class Client {
  public static void main(String[] args) {
    showBike(new OfoBuilder());
    showBike(new MobikeBuilder());
  }
  
  private static void showBike(Builder builder) {
  	Director director = new Director(builder);
  	Bike bike = director.construct();
  	System.out.println(bike.getFrame());
    System.out.println(bike.getSeat());
  }
}
```

**注意**

  上面示例是 Builder模式的常规用法，指挥者类 Director 在建造者模式中具有很重要的作用，它 用于指导具体构建者如何构建产品，控制调用先后次序，并向调用者返回完整的产品类，但是有些情况 下需要简化系统结构，可以把指挥者类和抽象建造者进行结合。

```java
// 抽象 builder 类
public abstract class Builder {
  protected Bike mBike = new Bike();
  
  public abstract void buildFrame();
  public abstract void buildSeat();
  public abstract Bike createBike();
  
  public Bike construct() {
    this.buildFrame();
    this.BuildSeat();
    return this.createBike();
  }
}
```

  这样做确实简化了系统结构，但同时也加重了抽象建造者类的职责，也不是太符合单一职责原则，如果 construct() 过于复杂，建议还是封装到 Director 中。

**优点**

* 建造者模式的封装性很好。使用建造者模式可以有效的封装变化，在使用建造者模式的场景中，一 般产品类和建造者类是比较稳定的，因此，将主要的业务逻辑封装在指挥者类中对整体而言可以取得比较好的稳定性。 
* 在建造者模式中，客户端不必知道产品内部组成的细节，将产品本身与产品的创建过程解耦，使得相同的创建过程可以创建不同的产品对象。 
* 可以更加精细地控制产品的创建过程 。将复杂产品的创建步骤分解在不同的方法中，使得创建过 程更加清晰，也更方便使用程序来控制创建过程。 
* 建造者模式很容易进行扩展。如果有新的需求，通过实现一个新的建造者类就可以完成，基本上不用修改之前已经测试通过的代码，因此也就不会对原有功能引入风险。符合开闭原则。

**缺点**

  造者模式所创建的产品一般具有较多的共同点，其组成部分相似，如果产品之间的差异性很大，则不适 合使用建造者模式，因此其使用范围受到一定的限制。

#### 使用场景

  建造者（Builder）模式创建的是复杂对象，其产品的各个部分经常面临着剧烈的变化，但将它们组合 在一起的算法却相对稳定，所以它通常在以下场合使用。

* 创建的对象较复杂，由多个部件构成，各部件面临着复杂的变化，但构件间的建造顺序是稳定的。
* 建复杂对象的算法独立于该对象的组成部分以及它们的装配方式，即产品的构建过程和最终的表 示是独立的。

#### 模式扩展

  建造者模式除了上面的用途外，在开发中还有一个常用的使用方式，就是当一个类构造器需要传入很多 参数时，如果创建这个类的实例，代码可读性会非常差，而且很容易引入错误，此时就可以利用建造者 模式进行重构。

```java
public class Phone {
  private String cpu;
  private String screen;
  private String memory;
  private String mainboard;
  
  public Phone(String cpu, String screen, String memory, String mainboard) {
    this.cpu = cpu;
    this.screen = screen;
    this.memory = memory;
    this.mainboard = mainboard;
  }
  
  public String getCpu() {
  	return cpu;
  }
  
  public void setCpu(String cpu) {
  	this.cpu = cpu;
  }
  
  public String getScreen() {
  	return screen;
  }
  
  public void setScreen(String screen) {
   this.screen = screen;
  }
  
  public String getMemory() {
   return memory;
  }
  
  public void setMemory(String memory) {
   this.memory = memory;
  }
  
  public String getMainboard() {
   return mainboard;
  }
  
  public void setMainboard(String mainboard) {
    this.mainboard = mainboard;
  }
  
  @Override
  public String toString() {
    return "Phone{" +
    "cpu='" + cpu + '\'' +
    ", screen='" + screen + '\'' +
    ", memory='" + memory + '\'' +
    ", mainboard='" + mainboard + '\'' +
    '}';
  }
}

public class Client {
  public static void main(String[] args) {
  //构建Phone对象
  Phone phone = new Phone("intel","三星屏幕","金士顿","华硕");
  System.out.println(phone);
  }
}
```

  上面在客户端代码中构建Phone对象，传递了四个参数，如果参数更多呢？代码的可读性及使用的成本 就是比较高。 重构后代码：

```java
public class Phone {
  private String cpu;
  private String screen;
  private String memory;
  private String mainboard;
  
  private Phone(Builder builder) {
    cpu = builder.cpu;
    screen = builder.screen;
    memory = builder.memory;
    mainboard = builder.mainboard;
}
  
public static final class Builder {
  private String cpu;
  private String screen;
  private String memory;
  private String mainboard;
  
  public Builder() {}
  
  public Builder cpu(String val) {
  	cpu = val;
  	return this;
  }
  
  public Builder screen(String val) {
  	screen = val;
  	return this;
  }
  
  public Builder memory(String val) {
  	memory = val;
  	return this;
  }
  
  public Builder mainboard(String val) {
  	mainboard = val;
  	return this;
  }
  
  public Phone build() {
  	return new Phone(this);}
  }
  
  @Override
  public String toString() {
  	return "Phone{" +
  	"cpu='" + cpu + '\'' +
  	", screen='" + screen + '\'' +
  	", memory='" + memory + '\'' +
  	", mainboard='" + mainboard + '\'' +
  	'}';
  }
}

public class Client {
  public static void main(String[] args) {
  	Phone phone = new Phone.Builder()
                      .cpu("intel")
                      .mainboard("华硕")
                      .memory("金士顿")
                      .screen("三星")
                      .build();
    System.out.println(phone);
  }
}
```

  重构后的代码在使用起来更方便，某种程度上也可以提高开发效率。从软件设计上，对程序员的要求比 较高。

#### 注意事项

1. 客户端(使用程序)不必知道产品内部组成的细节，将产品本身与产品的创建过程解 耦，使得相同的创建过程可以创建不同的产品对象
2. 每一个具体建造者都相对独立，而与其他的具体建造者无关，因此可以很方便地替 换具体建造者或增加新的具体建造者， 用户使用不同的具体建造者即可得到不同 的产品对象
3. 可以更加精细地控制产品的创建过程 。将复杂产品的创建步骤分解在不同的方法 中，使得创建过程更加清晰，也更方便使用程序来控制创建过程
4. 增加新的具体建造者无须修改原有类库的代码，指挥者类针对抽象建造者类编程， 系统扩展方便，符合 “开闭原则”
5. 建造者模式所创建的产品一般具有较多的共同点，其组成部分相似，如果产品之间 的差异性很大，则不适合使用建造者模式，因此其使用范围受到一定的限制。
6.  如果产品的内部变化复杂，可能会导致需要定义很多具体建造者类来实现这种变化， 导致系统变得很庞大，因此在这种情况下，要考虑是否选择建造者模式.

### 创建者模式对比

#### 工厂方法模式VS建造者模式

  工厂方法模式注重的是整体对象的创建方式；而建造者模式注重的是部件构建的过程，意在通过一步一 步地精确构造创建出一个复杂的对象。 我们举个简单例子来说明两者的差异，如要制造一个超人，如果使用工厂方法模式，直接产生出来的就 是一个力大无穷、能够飞翔、内裤外穿的超人；而如果使用建造者模式，则需要组装手、头、脚、躯干 等部分，然后再把内裤外穿，于是一个超人就诞生了。

#### 抽象工厂模式VS建造者模式

  抽象工厂模式实现对产品家族的创建，一个产品家族是这样的一系列产品：具有不同分类维度的产品组合，采用抽象工厂模式则是不需要关心构建过程，只关心什么产品由什么工厂生产即可。 建造者模式则是要求按照指定的蓝图建造产品，它的主要目的是通过组装零配件而产生一个新产品。

  如果将抽象工厂模式看成汽车配件生产工厂，生产一个产品族的产品，那么建造者模式就是一个汽车组 装工厂，通过对部件的组装可以返回一辆完整的汽车。

### 适配器模式

#### 简介

  将一个类（对象）的接口（方法或属性）转换成客户希望的另外一个接口，使得原本由于接口不兼容而不能一起工作的那些类能一起工作。

  适配器模式分为类适配器模式、对象适配器模式和接口适配器。

  适配器模式的作用是解决两个软件实体间的接口不兼容的问题。使用适配器模式之后，原本 由于接口不兼容而不能工作的两个软件实体可以一起工作。 

  适配器的别名是包装器（wrapper），这是一个相对简单的模式。在程序开发中有许多这样的场景：当我们试图调用模块或者对象的某个接口时，却发现这个接口的格式并不符合目前的需求。 这时候有两种解决办法，第一种是修改原来的接口实现，但如果原来的模块很复杂，或者我们拿 到的模块是一段别人编写的经过压缩的代码，修改原接口就显得不太现实了。第二种办法是创建 一个适配器，将原接口转换为客户希望的另一个接口，客户只需要和适配器打交道。

#### 结构

  适配器模式（Adapter）包含以下主要角色： 

* 目标（Target）接口：当前系统业务所期待的接口，它可以是抽象类或接口。
* 适配者（Adaptee）类：它是被访问和适配的现存组件库中的组件接口。 
* 适配器（Adapter）类：它是一个转换器，通过继承或引用适配者的对象，把适配者接口转换成 目标接口，让客户按目标接口的格式访问适配者。

#### 类适配器

  实现方式：定义一个适配器类来实现当前系统的业务接口，同时又继承现有组件库中已经存在的组件。

**例子**

  现有一台电脑只能读取SD卡，而要读取TF卡中的内容的话就需要使用到适配器模式。创建一个读卡 器，将TF卡中的内容读取出来。

```java
//SD卡的接口
public interface SDCard {
  //读取SD卡方法
  String readSD();
  //写入SD卡功能
  void writeSD(String msg);
}

//SD卡实现类
public class SDCardImpl implements SDCard {
  public String readSD() {
    String msg = "sd card read a msg :hello word SD";
    return msg;
	}
  public void writeSD(String msg) {
  	System.out.println("sd card write msg : " + msg);
  }
}

//电脑类
public class Computer {
  public String readSD(SDCard sdCard) {
  	if(sdCard == null) {
  		throw new NullPointerException("sd card null");
		}
    return sdCard.readSD();
  }
}

//TF卡接口
public interface TFCard {
  //读取TF卡方法
  String readTF();
  //写入TF卡功能
  void writeTF(String msg);
}

//TF卡实现类
public class TFCardImpl implements TFCard {
  public String readTF() {
    String msg ="tf card read msg : hello word tf card";
    return msg;
  }
  public void writeTF(String msg) {
  	System.out.println("tf card write a msg : " + msg);
  }
}

//定义适配器类（SD兼容TF）
public class SDAdapterTF extends TFCardImpl implements SDCard {
  public String readSD() {
    System.out.println("adapter read tf card ");
    return readTF();
  }
  public void writeSD(String msg) {
    System.out.println("adapter write tf card");
    writeTF(msg);
  }
}

//测试类
public class Client {
  public static void main(String[] args) {
    
    Computer computer = new Computer();
    SDCard sdCard = new SDCardImpl();

    System.out.println(computer.readSD(sdCard));

      System.out.println("------------");

    SDAdapterTF adapter = new SDAdapterTF();
    System.out.println(computer.readSD(adapter));
    
  }
}
```

  类适配器模式违背了合成复用原则。类适配器是客户类有一个接口规范的情况下可用，反之不可用。Java是单继承机制，所以类适配器需要继承适配者类这一点算是一个缺点, 因为这要求目标必须是接口，有一定局限性。适配者类的方法在Adapter中都会暴露出来，也增加了使用的成本。由于适配器类继承了适配者类，所以它可以根据需求重写适配者类的方法，使得Adapter的灵 活性增强了。

#### 对象适配器模式

  实现方式：对象适配器模式可釆用将现有组件库中已经实现的组件引入适配器类中，该类同时实现当前系统的业务接口。

  基本思路和类的适配器模式相同，只是将Adapter类作修改，不是继承Adaptee类，而 是持有Adaptee类的实例，以解决兼容性的问题。 即：持有 Adaptee类，实现 Target类接口， 完成Adaptee->Target的适配 

  根据“合成复用原则”，在系统中尽量使用关联关系来替代继承关系。对象适配器模式是适配器模式常用的一种。

**例子**

  使用对象适配器模式将读卡器的案例进行改写。

```java
//创建适配器对象（SD兼容TF）
public class SDAdapterTF implements SDCard {
  private TFCard tfCard;
  
  public SDAdapterTF(TFCard tfCard) {
  	this.tfCard = tfCard;
  }
  
  public String readSD() {
  	System.out.println("adapter read tf card ");
  	return tfCard.readTF();
  }
  
  public void writeSD(String msg) {
  	System.out.println("adapter write tf card");
  	tfCard.writeTF(msg);
  }
}
```

```java
//测试类
public class Client {
  public static void main(String[] args) {
    
    Computer computer = new Computer();
    SDCard sdCard = new SDCardImpl();

    System.out.println(computer.readSD(sdCard));

    System.out.println("------------");

    TFCard tfCard = new TFCardImpl();
    SDAdapterTF adapter = new SDAdapterTF(tfCard);

    System.out.println(computer.readSD(adapter));
    
  }
}

```

  对象适配器和类适配器其实算是同一种思想，只不过实现方式不同。 根据合成复用原则，使用组合替代继承， 所以它解决了类适配器必须继承Adaptee类的局限性问题，也不再要求target目标必须是接口。

  使用成本更低，更灵活

#### 接口适配器

  一些书籍称为：适配器模式(Default Adapter Pattern)或缺省适配器模式。当不需要全部实现接口提供的方法时，可先设计一个抽象类实现接口，并为该接口中每个方法提供一个默认实现（空方法），那么该抽象类的子类可有选择地覆 盖父类的某些方法来实现需求。适用于一个接口不想使用其所有的方法的情况。

#### 使用场景

  以前开发的系统存在满足新系统功能需求的类，但其接口同新系统的接口不一致。 使用第三方提供的组件，但组件接口定义和自己要求的接口定义不同。

#### 注意事项

  类适配器：以类给到，在Adapter里，就是将Adaptee当做类，继承。

  对象适配器：以对象给到，在Adapter里，将Adaptee作为一个对象，持有。

  接口适配器：以接口给到，在Adapter里，将Adaptee作为一个接口，实现

  Adapter模式最大的作用还是将原本不兼容的接口融合在一起工作。 实际开发中，实现起来不拘泥于我们讲解的三种经典形式。

### 桥接模式

#### 简介

  将抽象与实现分离，使它们可以独立变化。它是用组合关系代替继承关系来实现，从而降低了抽象和实 现这两个可变维度的耦合度。

  在系统沿着多个维度变化的同时，又不增加其复杂度并已达到解耦。

  将抽象与实现分离，使它们可以独立变化。它是用组合关系代替继承关系来实现，从而降低了抽象和实现这两个可变维度的耦合度。

  我们可以发现有很多的类，假如我们再增加一个形状或再增加一种颜色，就需要创建更多的类。 试想，在一个有多种可能会变化的维度的系统中，用继承方式会造成类爆炸，扩展起来不灵活。每次在 一个维度上新增一个具体实现都要增加多个子类。为了更加灵活的设计系统，我们此时可以考虑使用桥接模式。

  Bridge模式基于类的最小设计原则，通过使用封装、聚合及继承等行为让不同的类承担不同的职责。它的主要特点是把抽象(Abstraction)与行为实现 (Implementation)分离开来，从而可以保持各部分的独立性以及应对他们的功能扩展

#### 结构

  桥接（Bridge）模式包含以下主要角色：

* 抽象化（Abstraction）角色 ：定义抽象类，并包含一个对实现化对象的引用。 
* 扩展抽象化（Refined Abstraction）角色 ：是抽象化角色的子类，实现父类中的业务方法， 并通过组合关系调用实现化角色中的业务方法。 
* 实现化（Implementor）角色 ：定义实现化角色的接口，供扩展抽象化角色调用。 
* 具体实现化（Concrete Implementor）角色 ：给出实现化角色接口的具体实现。

#### 例子

  需要开发一个跨平台视频播放器，可以在不同操作系统平台（如Windows、Mac、Linux等）上播放多种格式的视频文件，常见的视频格式包括RMVB、AVI、WMV等。该播放器包含了两个维度，适合使用桥 接模式。

```java
//视频文件
public interface VideoFile {
	void decode(String fileName);
}
```

```java
//avi文件
public class AVIFile implements VideoFile {
  public void decode(String fileName) {
  	System.out.println("avi视频文件："+ fileName);
  }
}
```

```java
//rmvb文件
public class REVBBFile implements VideoFile {
  public void decode(String fileName) {
  	System.out.println("rmvb文件：" + fileName);
  }
}
```

```java
//操作系统版本
public abstract class OperatingSystemVersion {
  protected VideoFile videoFile;
  
  public OperatingSystemVersion(VideoFile videoFile) {
  	this.videoFile = videoFile;
  }
  
  public abstract void play(String fileName);
}
```

```java
//Windows版本
public class Windows extends OperatingSystem {
  public Windows(VideoFile videoFile) {
  	super(videoFile);
  }
  public void play(String fileName) {
  	videoFile.decode(fileName);
  }
}
```

```java
//mac版本
public class Mac extends OperatingSystemVersion {
  public Mac(VideoFile videoFile) {
  	super(videoFile);
  }
  public void play(String fileName) {
  	videoFile.decode(fileName);
  }
}
```

```java
//测试类
public class Client {
  public static void main(String[] args) {
    OperatingSystem os = new Windows(new AVIFile());
    os.play("战狼3");
  }
}
```

  桥接模式提高了系统的可扩充性，在两个变化维度中任意扩展一个维度，都不需要修改原有系统。 如：如果现在还有一种视频文件类型wmv，我们只需要再定义一个类实现VideoFile接口即可， 其他类不需要发生变化。 实现细节对客户透明。

#### 使用场景

* 当一个类存在两个独立变化的维度，且这两个维度都需要进行扩展时。

* 当一个系统不希望使用继承或因为多层次继承导致系统类的个数急剧增加时。 （类爆炸）

* 当一个系统需要在构件的抽象化角色和具体化角色之间增加更多的灵活性时。避免在两个层次之间 建立静态的继承联系，通过桥接模式可以使它们在抽象层建立一个关联关系。

* -JDBC驱动程序 

  银行转账系统 转账分类: 网上转账，柜台转账，AMT转账 

  转账用户类型：普通用户，银卡用户，金卡用户..

   -消息管理 

  消息类型：即时消息，延时消息 

  消息分类：手机短信，邮件消息，QQ消息..

#### 注意事项

  实现了抽象和实现部分的分离，从而极大的提供了系统的灵活性，让抽象部分和实 现部分独立开来，这有助于系统进行分层设计，从而产生更好的结构化系统。 

  对于系统的高层部分，只需要知道抽象部分和实现部分的接口就可以了，其它的部 分由具体业务来完成。

  桥接模式替代多层继承方案，可以减少子类的个数，降低系统的管理和维护成本。

  桥接模式的引入增加了系统的理解和设计难度，由于聚合关联关系建立在抽象层， 要求开发者针对抽象进行设计和编程。

  桥接模式要求正确识别出系统中两个独立变化的维度，因此其使用范围有一定的局限性，即需要有这样的应用场景。

### 装饰者模式

#### 简介

  指在不改变现有对象结构的情况下，动态地给该对象增加一些职责（即增加其额外功能）的模式，在对象功能扩展方面，它比继承更有弹性，装饰者模式也体现了开闭原则(ocp)。

#### 结构

  装饰（Decorator）模式中的角色： 

* 抽象构件（Component）角色 ：定义一个抽象接口以规范准备接收附加责任的对象。 
* 具体构件（Concrete Component）角色 ：实现抽象构件，通过装饰角色为其添加一些职责。 
* 抽象装饰（Decorator）角色 ： 继承或实现抽象构件，并包含具体构件的实例，可以通过其子 类扩展具体构件的功能。 
* 具体装饰（ConcreteDecorator）角色 ：实现抽象装饰的相关方法，并给具体构件对象添加附 加的责任。

#### 例子

  快餐店有炒面、炒饭这些快餐，可以额外附加鸡蛋、火腿、培根这些配菜，当然加配菜需要额外加钱， 每个配菜的价钱通常不太一样，那么计算总价就会显得比较麻烦。

```java
//快餐接口
public abstract class FastFood {
  private float price;
  private String desc;
  
  public FastFood(float price, String desc) {
  	this.price = price;
  	this.desc = desc;
  }
  
  public void setPrice(float price) {
  	this.price = price;
  }
  public float getPrice() {
  	return price;
  }
  public String getDesc() {
  	return desc;
  }
  public void setDesc(String desc) {
  	this.desc = desc;
  }
  
  public abstract float cost(); //获取价格
}

//炒饭
public class FriedRice extends FastFood {
  public FriedRice() {
  	super(10, "炒饭");
  }
  public float cost() {
  	return getPrice();
  }
}
//炒面
public class FriedNoodles extends FastFood {
  public FriedNoodles() {
    super(12, "炒面");
  }
  
  public float cost() {
  	return getPrice();
  }
}

//配料类
public abstract class Garnish extends FastFood {
  private FastFood fastFood;
  
  public FastFood getFastFood() {
  	return fastFood;
  }
  
  public void setFastFood(FastFood fastFood) {
  	this.fastFood = fastFood;
  }
  
  public Garnish(FastFood fastFood, float price, String desc) {
    super(price,desc);
    this.fastFood = fastFood;
  }
}

//鸡蛋配料
public class Egg extends Garnish {
  public Egg(FastFood fastFood) {
  	super(fastFood,1,"鸡蛋");
  }
  
  public float cost() {
  	return getPrice() + getFastFood().getPrice();
  }
  
  @Override
  public String getDesc() {
  	return super.getDesc() + getFastFood().getDesc();
  }
}

//培根配料
public class Bacon extends Garnish {
  public Bacon(FastFood fastFood) {
  	super(fastFood,2,"培根");
  }
  
  @Override
  public float cost() {
  	return getPrice() + getFastFood().getPrice();
  }
  
  @Override
  public String getDesc() {
  	return super.getDesc() + getFastFood().getDesc();
  }
}

//测试类
public class Client {
  public static void main(String[] args) {
    //点一份炒饭
    FastFood food = new FriedRice();
    //花费的价格
    System.out.println(food.getDesc() + " " + food.cost() + "元");
    System.out.println("========");
    //点一份加鸡蛋的炒饭
    FastFood food1 = new FriedRice();
    food1 = new Egg(food1);
    //花费的价格
    System.out.println(food1.getDesc() + " " + food1.cost() + "元");
    System.out.println("========");
    //点一份加培根的炒面
    FastFood food2 = new FriedNoodles();
    food2 = new Bacon(food2);
    //花费的价格
    System.out.println(food2.getDesc() + " " + food2.cost() + "元");
  }
}
```

**好处：**

  饰者模式可以带来比继承更加灵活性的扩展功能，使用更加方便，可以通过组合不同的装饰者对象 来获取具有不同行为状态的多样化的结果。装饰者模式比继承更具良好的扩展性，完美的遵循开闭原则，继承是静态的附加责任，装饰者则是动态的附加责任。 装饰类和被装饰类可以独立发展，不会相互耦合，装饰模式是继承的一个替代模式，装饰模式可以 动态扩展一个实现类的功能。

#### 使用场景

* 当不能采用继承的方式对系统进行扩充或者采用继承不利于系统扩展和维护时。 

  不能采用继承的情况主要有两类： 

  * 第一类是系统中存在大量独立的扩展，为支持每一种组合将产生大量的子类，使得子类数目呈爆炸性增长； 
  * 第二类是因为类定义不能继承（如final类） 在不影响其他对象的情况下，以动态、透明的方式给单个对象添加职责。 

* 当对象的功能要求可以动态地添加，也可以再动态地撤销时。

### 组合模式

#### 简介

  组合模式（Composite Pattern），又叫部分整体模式，它创建了对象组的树形结构，将对象组合成树状结构以表示“整体-部分”的层次关系。 

  组合模式依据树形结构来组合对象，用来表示部分以及整体层次。 

  这种类型的设计模式属于结构型模式。 组合模式使得用户对单个对象和组合对象的访问具有一致性，即：组合能让客户以一致的方式处理个别对象以及组合对象。

  在树形结构中可以通过调用某个方法来遍历整个树，当我们找到某个叶子节点后，就可以对叶子节 点进行相关的操作。可以将这颗树理解成一个大的容器，容器里面包含很多的成员对象，这些成员对象 即可是容器对象也可以是叶子对象。但是由于容器对象和叶子对象在功能上面的区别，使得我们在使用 的过程中必须要区分容器对象和叶子对象，但是这样就会给客户带来不必要的麻烦，作为客户而已，它 始终希望能够一致的对待容器对象和叶子对象。

#### 结构

  组合模式主要包含三种角色：

* 抽象根节点（Component）：定义系统各层次对象的共有方法和属性，可以预先定义一些默认行 为和属性。 
* 树枝节点（Composite）：定义树枝节点的行为，存储子节点，组合树枝节点和叶子节点形成一 个树形结构。 
* 叶子节点（Leaf）：叶子节点对象，其下再无分支，是系统层次遍历的最小单位。

#### 例子

  文件系统菜单

```java
//菜单组件 不管是菜单还是菜单项，都应该继承该类
public abstract class MenuComponent {
  protected String name;
  protected int level;
  
  //添加菜单
  public void add(MenuComponent menuComponent){
  	throw new UnsupportedOperationException();
  }
  
  //移除菜单
  public void remove(MenuComponent menuComponent){
    throw new UnsupportedOperationException();
  }
  
  //获取指定的子菜单
  public MenuComponent getChild(int i){
  	throw new UnsupportedOperationException();
  }
  
  //获取菜单名称
  public String getName(){
  	return name;
  }
  
  public void print(){
  	throw new UnsupportedOperationException();
  }
}

public class Menu extends MenuComponent {
  private List<MenuComponent> menuComponentList;
  
  public Menu(String name,int level){
    this.level = level;
    this.name = name;
    menuComponentList = new ArrayList<MenuComponent>();
  }
  
  @Override
  public void add(MenuComponent menuComponent) {
  	menuComponentList.add(menuComponent);
  }
  
  @Override
  public void remove(MenuComponent menuComponent) {
  	menuComponentList.remove(menuComponent);
  }
  
  @Override
  public MenuComponent getChild(int i) {
 	 	return menuComponentList.get(i);
  }
  
  @Override
  public void print() {
    for (int i = 1; i < level; i++) {
    	System.out.print("--");
  	}
    
    System.out.println(name);
    for (MenuComponent menuComponent : menuComponentList) {
      menuComponent.print();
    }
  }
}

public class MenuItem extends MenuComponent {
  public MenuItem(String name,int level) {
    this.name = name;
    this.level = level;
  }

  @Override
  public void print() {
    for (int i = 1; i < level; i++) {
    	System.out.print("--");
    }
    System.out.println(name);
  }
}
```

  这里的MenuComponent定义为抽象类，因为有一些共有的属性和行为要在该类中实现，Menu和 MenuItem类就可以只覆盖自己感兴趣的方法，而不用搭理不需要或者不感兴趣的方法，举例来说， Menu类可以包含子菜单，因此需要覆盖add()、remove()、getChild()方法，但是MenuItem就不 应该有这些方法。这里给出的默认实现是抛出异常，你也可以根据自己的需要改写默认实现。

#### 优点

* 组合模式可以清楚地定义分层次的复杂对象，表示对象的全部或部分层次，它让客户端忽略了层次 的差异，方便对整个层次结构进行控制。 
* 客户端可以一致地使用一个组合结构或其中单个对象，不必关心处理的是单个对象还是整个组合结 构，简化了客户端代码。 
* 在组合模式中增加新的树枝节点和叶子节点都很方便，无须对现有类库进行任何修改，符合“开闭 原则”。 
* 组合模式为树形结构的面向对象实现提供了一种灵活的解决方案，通过叶子节点和树枝节点的递归 组合，可以形成复杂的树形结构，但对树形结构的控制却非常简单。

#### 使用场景

  组合模式正是应树形结构而生，所以组合模式的使用场景就是出现树形结构的地方。比如：文件目录显 示，多级目录呈现等树形结构数据的操作。

#### 注意事项

  简化客户端操作。客户端只需要面对一致的对象而不用考虑整体部分或者节点叶子 的问题。

  具有较强的扩展性。当我们要更改组合对象时，我们只需要调整内部的层次关系， 客户端不用做出任何改动. 

  方便创建出复杂的层次结构。客户端不用理会组合里面的组成细节，容易添加节点 或者叶子从而创建出复杂的树形结构

  需要遍历组织机构，或者处理的对象具有树形结构时, 非常适合使用组合模式. 

  要求较高的抽象性，如果节点和叶子有很多差异性的话，比如很多方法和属性都不一样，不适合使用组合模式

### 外观模式

#### 简介

  外观模式（Facade），也叫“过程模式：外观模式为子系统中的一组接口提供一个一致的界面，此模式定义了一个高层接口，这个接口使得这一子系统更加容易使用，外部应用程序不用关心内部子系统的具体的细节，这样会大大降低应用程序的复杂度，提高了程序的可维护性。

  外观（Facade）模式是“迪米特法则”的典型应用

#### 结构

  外观（Facade）模式包含以下主要角色：

* 外观（Facade）角色：为多个子系统对外提供一个共同的接口。
* 子系统（Sub System）角色：实现系统的部分功能，客户可以通过外观角色访问它。

#### 例子

  小明的爷爷已经60岁了，一个人在家生活：每次都需要打开灯、打开电视、打开空调；睡觉时关闭灯、 关闭电视、关闭空调；操作起来都比较麻烦。所以小明给爷爷买了智能音箱，可以通过语音直接控制这 些智能家电的开启和关闭。

```java
//灯类
public class Light {
  public void on() {
  	System.out.println("打开了灯....");
  }
  public void off() {
  	System.out.println("关闭了灯....");
  }
}
	
//电视类
public class TV {
  public void on() {
  	System.out.println("打开了电视....");
  }
  public void off() {
  	System.out.println("关闭了电视....");
  }
}

//控制类
public class AirCondition {
  public void on() {
  	System.out.println("打开了空调....");
  }
  public void off() {
  	System.out.println("关闭了空调....");
  }
}

//智能音箱
public class SmartAppliancesFacade {
  private Light light;
  private TV tv;
  private AirCondition airCondition;
  
  public SmartAppliancesFacade() {
    light = new Light();
    tv = new TV();
    airCondition = new AirCondition();
  }
  
  public void say(String message) {
    if(message.contains("打开")) {
    	on();
    } else if(message.contains("关闭")) {
    	off();
    } else {
    	System.out.println("我还听不懂你说的！！！");
    }
	}
  
  //起床后一键开电器
  private void on() {
    System.out.println("起床了");
    light.on();
    tv.on();
    airCondition.on();
  }
  
  //睡觉一键关电器
  private void off() {
    System.out.println("睡觉了");
    light.off();
    tv.off();
    airCondition.off();
  }
}

//测试类
public class Client {
  public static void main(String[] args) {
    //创建外观对象
    SmartAppliancesFacade facade = new SmartAppliancesFacade();
    //客户端直接与外观对象进行交互
    facade.say("打开家电");
    facade.say("关闭家电");
  }
}
```

**好处**

  降低了子系统与客户端之间的耦合度，使得子系统的变化不会影响调用它的客户类。 对客户屏蔽了子系统组件，减少了客户处理的对象数目，并使得子系统使用起来更加容易。

**缺点**

  不符合开闭原则，修改很麻烦

#### 使用场景

  对分层结构系统构建时，使用外观模式定义子系统中每层的入口点可以简化子系统之间的依赖关系。 

  当一个复杂系统的子系统很多时，外观模式可以为系统设计一个简单的接口供外界访问。 

  当客户端与多个子系统之间存在很大的联系时，引入外观模式可将它们分离，从而提高子系统的独 立性和可移植性。

#### 注意事项

* 外观模式对外屏蔽了子系统的细节，因此外观模式降低了客户端对子系统使用的复杂性 
* 外观模式对客户端与子系统的耦合关系，让子系统内部的模块更易维护和扩展
* 通过合理的使用外观模式，可以帮我们更好的划分访问的层次
* 当系统需要进行分层设计时，可以考虑使用Facade模式
* 在维护一个遗留的大型系统时，可能这个系统已经变得非常难以维护和扩展，此时 可以考虑为新系统开发一个Facade类，来提供遗留系统的比较清晰简单的接口， 让新系统与Facade类交互，提高复用性
* 不能过多的或者不合理的使用外观模式，使用外观模式好，还是直接调用模块好。 要以让系统有层次，利于维护为目的。

### 享元模式

#### 简介

  享元模式（Flyweight Pattern） 也叫蝇量模式: 运 用共享技术有效地支持大量细粒度的对象，常用于系统底层开发，解决系统的性能问题。像数据库连接池，里面都是创建好的连接对象，在这些连接对象中有我们需要的则直接拿来用，避免重新创建，如果没有我们需要的，则创建一个，享元模式能够解决重复对象的内存浪费的问题， 当系统中有大量相似对象，需要缓冲池时。不需总是创建新对象，可以从缓冲池里拿。这样可以 降低系统内存，同时提高效率， 享元模式经典的应用场景就是池技术了，String常 量池、数据库连接池、缓冲池等等都是享元模式的应用，享元模式是池技术的重要实现方式。

  **通过共享已经存在的对象来大幅度减少需要创建 的对象数量、避免大量相似对象的开销，从而提高系统资源的利用率。**

#### 结构

  享元（Flyweight ）模式中存在以下两种状态： 

1. 内部状态，即不会随着环境的改变而改变的可共享部分。 
2. 外部状态，指随环境改变而改变的不可以共享的部分。享元模式的实现要领就是区分应用中的这两 种状态，并将外部状态外部化。 

  享元模式的主要有以下角色： 

* 抽象享元角色（Flyweight）：通常是一个接口或抽象类，在抽象享元类中声明了具体享元类公 共的方法，这些方法可以向外界提供享元对象的内部数据（内部状态），同时也可以通过这些方法 来设置外部数据（外部状态）。 
* 具体享元（Concrete Flyweight）角色 ：它实现了抽象享元类，称为享元对象；在具体享元 类中为内部状态提供了存储空间。通常我们可以结合单例模式来设计具体享元类，为每一个具体享 元类提供唯一的享元对象。
* 非享元（Unsharable Flyweight)角色 ：并不是所有的抽象享元类的子类都需要被共享，不 能被共享的子类可设计为非共享具体享元类；当需要一个非共享具体享元类的对象时可以直接通过 实例化创建。 
* 享元工厂（Flyweight Factory）角色 ：负责创建和管理享元角色。当客户对象请求一个享元 对象时，享元工厂检査系统中是否存在符合要求的享元对象，如果存在则提供给客户；如果不存在 的话，则创建一个新的享元对象。

#### 内部状态和外部状态

  比如围棋、五子棋、跳棋，它们都有大量的棋子对象，围棋和五子棋只有黑白两色，跳棋颜色多一 点，所以棋子颜色就是棋子的内部状态；而各个棋子之间的差别就是位置的不同，当我们落子后， 落子颜色是定的，但位置是变化的，所以棋子坐标就是棋子的外部状态。

  享元模式提出了两个要求：细粒度和共享对象。这里就涉及到内部状态和外部状态 了，即将对象的信息分为两个部分：内部状态和外部状态 

  内部状态指对象共享出来的信息，存储在享元对象内部且不会随环境的改变而改变 

  外部状态指对象得以依赖的一个标记，是随环境改变而改变的、不可共享的状态。

  举个例子：围棋理论上有361个空位可以放棋子，每盘棋都有可能有两三百个棋子对 象产生，因为内存空间有限，一台服务器很难支持更多的玩家玩围棋游戏，如果用 享元模式来处理棋子，那么棋子对象就可以减少到只有两个实例，这样就很好的解 决了对象的开销问题

#### 例子

  如果在俄罗斯方块这个游戏中，每个不同的方块 都是一个实例对象，这些对象就要占用很多的内存空间，下面利用享元模式进行实现。

  俄罗斯方块有不同的形状，我们可以对这些形状向上抽取出AbstractBox，用来定义共性的属性和行为。

```java
public abstract class AbstractBox {
  public abstract String getShape();
  
  public void display(String color) {
  	System.out.println("方块形状：" + this.getShape() + " 颜色：" + color);
  }
}
```

  接下来就是定义不同的形状了，IBox类、LBox类、OBox类等。

```java
public class IBox extends AbstractBox {
  @Override
  public String getShape() {
  return "I";
  }
}

public class LBox extends AbstractBox {
  @Override
  public String getShape() {
  return "L";
  }
}

public class OBox extends AbstractBox {
  @Override
  public String getShape() {
    return "O";
  }
}
```

  提供了一个工厂类（BoxFactory），用来管理享元对象（也就是AbstractBox子类对象），该工厂 类对象只需要一个，所以可以使用单例模式。并给工厂类提供一个获取形状的方法。

```java
public class BoxFactory {
  private static HashMap<String, AbstractBox> map;
  
  private BoxFactory() {
    map = new HashMap<String, AbstractBox>();
    AbstractBox iBox = new IBox();
    AbstractBox lBox = new LBox();
    AbstractBox oBox = new OBox();
    map.put("I", iBox);
    map.put("L", lBox);
    map.put("O", oBox);
  }
  
  public static final BoxFactory getInstance() {
  	return SingletonHolder.INSTANCE;
  }
  
  private static class SingletonHolder {
  	private static final BoxFactory INSTANCE = new BoxFactory();
  }
  
  public AbstractBox getBox(String key) {
  	return map.get(key);
  }
}
```

#### 优缺点

**优点**

  极大减少内存中相似或相同对象数量，节约系统资源，提供系统性能 享元模式中的外部状态相对独立，且不影响内部状态。

**缺点**

  为了使对象可以共享，需要将享元对象的部分状态外部化，分离内部状态和外部状态，使程序逻辑复杂

#### 使用场景

* 一个系统有大量相同或者相似的对象，造成内存的大量耗费。 
* 对象的大部分状态都可以外部化，可以将这些外部状态传入对象中。 
* 在使用享元模式时需要维护一个存储享元对象的享元池，而这需要耗费一定的系统资源，因此，应 当在需要多次重复使用享元对象时才值得使用享元模式。

#### 注意事项

* 在享元模式这样理解，“享”就表示共享，“元”表示对象
* 系统中有大量对象，这些对象消耗大量内存，并且对象的状态大部分可以外部化时， 我们就可以考虑选用享元模式
* 用唯一标识码判断，如果在内存中有，则返回这个唯一标识码所标识的对象，用 HashMap/HashTable存储 
* 享元模式大大减少了对象的创建，降低了程序内存的占用，提高效率 
* 享元模式提高了系统的复杂度。需要分离出内部状态和外部状态，而外部状态具有 固化特性，不应该随着内部状态的改变而改变，这是我们使用享元模式需要注意的 地方.
* 使用享元模式时，注意划分内部状态和外部状态，并且需要有一个工厂类加以控制。 
* 享元模式经典的应用场景是需要缓冲池的场景，比如 String常量池、数据库连接池

### 代理模式

#### 简介

  代理模式：为一个对象提供一个替身，以控制对这个对象的访问。即通过代理 对象访问目标对象.这样做的好处是:可以在目标对象实现的基础上,增强额外的 功能操作,即扩展目标对象的功能。

  代理按照代理类生成时机不同又分为静态代理和动态代理。静态代理代理类在编译期就生 成，而动态代理代理类则是在Java运行时动态生成。动态代理又有JDK代理和CGLib代理两种。

  动态代理 (JDK代理、接口代理)，Cglib代理 (可以在内存动态的创建对象，而不需要实现接口， 他是属于动态代理的范畴) 

  被代理的对象可以是远程对象、创建开销大的对象或需要安全控制的对象

#### 结构

  代理（Proxy）模式分为三种角色： 

* 抽象主题（Subject）类： 通过接口或抽象类声明真实主题和代理对象实现的业务方法。 
* 真实主题（Real Subject）类： 实现了抽象主题中的具体业务，是代理对象所代表的真实对 象，是最终要引用的对象。 
* 代理（Proxy）类 ： 提供了与真实主题相同的接口，其内部含有对真实主题的引用，它可以访 问、控制或扩展真实主题的功能。

#### 静态代理

  静态代理在使用时,需要定义接口或者父类,被代理对象(即目标对象)与代理对象一 起实现相同的接口或者是继承相同父类

  如果要买火车票的话，需要去火车站买票，坐车到火车站，排队等一系列的操作，显然比较麻烦。而火 车站在多个地方都有代售点，我们去代售点买票就方便很多了。这个例子其实就是典型的代理模式，火 车站是目标对象，代售点是代理对象。

```java
//卖票接口
public interface SellTickets {
	void sell();
}

//火车站 火车站具有卖票功能，所以需要实现SellTickets接口
public class TrainStation implements SellTickets {
  public void sell() {
  	System.out.println("火车站卖票");
  }
}

//代售点
public class ProxyPoint implements SellTickets {
  private TrainStation station = new TrainStation();
  
  public void sell() {
    System.out.println("代理点收取一些服务费用");
    station.sell();
  }
}

//测试类
public class Client {
  public static void main(String[] args) {
    ProxyPoint pp = new ProxyPoint();
    pp.sell();
  }
}
```

  优点：在不修改目标对象的功能前提下, 能通过代理对象对目标功能扩展 

  缺点：因为代理对象需要与目标对象实现一样的接口,所以会有很多代理类 

  一旦接口增加方法,目标对象与代理对象都要维护

#### 动态代理

  代理对象,不需要实现接口，但是目标对象要实现接口，否则不能用动态代理，代理对象的生成，是利用JDK的API，动态的在内存中构建代理对象，代理对象的生成，是利用JDK的API，动态的在内存中构建代理对象。JavaScript中使用的是Proxy类，java的代理类所在包:java.lang.reflect.Proxy。

```java
//卖票接口
public interface SellTickets {
	void sell();
}

//火车站 火车站具有卖票功能，所以需要实现SellTickets接口
public class TrainStation implements SellTickets {
  public void sell() {
  	System.out.println("火车站卖票");
  }
}

//代理工厂，用来创建代理对象
public class ProxyFactory {
  private TrainStation station = new TrainStation();
  
  public SellTickets getProxyObject() {
  //使用Proxy获取代理对象
  /*
    newProxyInstance()方法参数说明：
    ClassLoader loader ： 类加载器，用于加载代理类，使用真实对象的类加载器即可
    Class<?>[] interfaces ： 真实对象所实现的接口，代理模式真实对象和代理对象实现相同的接口
    InvocationHandler h ： 代理对象的调用处理程序
  */
    SellTickets sellTickets = (SellTickets)Proxy.newProxyInstance(
      station.getClass().getClassLoader(),
    	station.getClass().getInterfaces(),
    	new InvocationHandler() {
  /*
    InvocationHandler中invoke方法参数说明：
    proxy ： 代理对象
    method ： 对应于在代理对象上调用的接口方法的 Method 实例
    args ： 代理对象调用接口方法时传递的实际参数
  */
      public Object invoke(Object proxy, Method method,Object[] args) throws Throwable {
        System.out.println("代理点收取一些服务费用(JDK动态代理方式)");
        //执行真实对象
        Object result = method.invoke(station, args);
        return result;
      }
    	});
  	return sellTickets;
  }
}
//测试类
public class Client {
  public static void main(String[] args) {
  	//获取代理对象
    ProxyFactory factory = new ProxyFactory();
    SellTickets proxyObject = factory.getProxyObject();
    proxyObject.sell();
  }
}
```

#### Cglib代理

   静态代理和JDK代理模式都要求目标对象是实现一个接口,但是有时候目标对象只 是一个单独的对象,并没有实现任何的接口,这个时候可使用目标对象子类来实现 代理-这就是Cglib代理

  Cglib代理也叫作子类代理,它是在内存中构建一个子类对象从而实现对目标对象功 能扩展, 有些书也将Cglib代理归属到动态代理。 

  Cglib是一个强大的高性能的代码生成包,它可以在运行期扩展java类与实现java接 口.它广泛的被许多AOP的框架使用,例如Spring AOP，实现方法拦截

  在AOP编程中如何选择代理模式： 1. 目标对象需要实现接口，用JDK代理 2. 目标对象不需要实现接口，用Cglib代理Cglib包的底层是通过使用字节码处理框架ASM来转换字节码并生成新的类。

  **Cglib代理模式实现步骤**

  需要引入cglib的jar文件，在内存中动态构建子类，注意代理的类不能为final，否则报错 `java.lang.IllegalArgumentException: `，目标对象的方法如果为final/static,那么就不会被拦截,即不会执行目标对象额外的 业务方法。

  CGLIB是第三方提供的包，所以需要引入jar包的坐标：

```java
<dependency>
  <groupId>cglib</groupId>
  	<artifactId>cglib</artifactId>
  <version>2.2.2</version>
</dependency>
```

```java
//火车站
public class TrainStation {
  public void sell() {
  	System.out.println("火车站卖票");
  }
}

//代理工厂
public class ProxyFactory implements MethodInterceptor {
  private TrainStation target = new TrainStation();
  
  public TrainStation getProxyObject() {
  //创建Enhancer对象，类似于JDK动态代理的Proxy类，下一步就是设置几个参数
    Enhancer enhancer =new Enhancer();
    //设置父类的字节码对象
    enhancer.setSuperclass(target.getClass());
    //设置回调函数
    enhancer.setCallback(this);
    //创建代理对象
    TrainStation obj = (TrainStation) enhancer.create();
    return obj;
  }
  /*
  intercept方法参数说明：
  o ： 代理对象
  method ： 真实对象中的方法的Method实例
  args ： 实际参数
  methodProxy ：代理对象中的方法的method实例
  */
	public TrainStation intercept(Object o, Method method, Object[] args,MethodProxy methodProxy) throws Throwable {
		System.out.println("代理点收取一些服务费用(CGLIB动态代理方式)");
		TrainStation result = (TrainStation) methodProxy.invokeSuper(o,args);
		return result;
	}
}

//测试类
public class Client {
  public static void main(String[] args) {
    //创建代理工厂对象
    ProxyFactory factory = new ProxyFactory();
    //获取代理对象
    TrainStation proxyObject = factory.getProxyObject();
    proxyObject.sell();
  }
}
```

#### 三种代理的对比

* jdk代理和CGLIB代理 

  使用CGLib实现动态代理，CGLib底层采用ASM字节码生成框架，使用字节码技术生成代理类，在 JDK1.6之前比使用Java反射效率要高。唯一需要注意的是，CGLib不能对声明为final的类或者 方法进行代理，因为CGLib原理是动态生成被代理类的子类。 在JDK1.6、JDK1.7、JDK1.8逐步对JDK动态代理优化之后，在调用次数较少的情况下，JDK代 理效率高于CGLib代理效率，只有当进行大量调用的时候，JDK1.6和JDK1.7比CGLib代理效率 低一点，但是到JDK1.8的时候，JDK代理效率高于CGLib代理。所以如果有接口使用JDK动态代 理，如果没有接口使用CGLIB代理。

* 动态代理和静态代理 

  动态代理与静态代理相比较，最大的好处是接口中声明的所有方法都被转移到调用处理器一个集中 的方法中处理（InvocationHandler.invoke）。这样，在接口方法数量比较多的时候，我们 可以进行灵活处理，而不需要像静态代理那样每一个方法进行中转。 如果接口增加一个方法，静态代理模式除了所有实现类需要实现这个方法外，所有代理类也需要实 现此方法。增加了代码维护的复杂度。而动态代理不会出现该问题

#### 优缺点

  **优点：**

* 代理模式在客户端与目标对象之间起到一个中介作用和保护目标对象的作用
* 代理对象可以扩展目标对象的功能；
* 代理模式能将客户端与目标对象分离，在一定程度上降低了系统的耦合度；

  **缺点：**

* 增加了系统的复杂度；

#### 代理模式(Proxy)的变体

**防火墙代理**

  内网通过代理穿透防火墙，实现对公网的访问。

  本地服务通过网络请求远程服务。为了实现本地到远程的通信，我们需要实现网络通信，处理其中 可能的异常。为良好的代码设计和可维护性，我们将网络通信部分隐藏起来，只暴露给本地服务一 个接口，通过该接口即可访问远程服务提供的功能，而不必过多关心通信部分的细节。

**缓存代理**

  比如：当请求图片文件等资源时，先到缓存代理取，如果取到资源则ok,如果取不到资源， 再到公网或者数据库取，然后缓存。

**远程代理**

   远程对象的本地代表，通过它可以把远程对象当本地对象来调用。远程代理通过网络和 真正的远程对象沟通信息。

  当你将浏览器配置成使用代理功能时，防火墙就将你的浏览器的请求转给互联网；当互联网返回响 应时，代理服务器再把它转给你的浏览器。

**同步代理**

  主要使用在多线程编程中，完成多线程间同步工作

**保护（Protect or Access）代理**

  控制对一个对象的访问，如果需要，可以给不同的用户提供不同级别的使用权限。

### 模板方法模式

#### 简介

  模板方法模式（Template Method Pattern），又叫模板模式(Template Pattern)，在一个抽象类公开定义了执行它的方法的模板。它的子类可以按需要重写方法实现，但调用将以抽象类中定义的方式进行。简单说，模板方法模式 定义一个操作中的算法的骨架，而将一些步骤延迟到子 类中，使得子类可以不改变一个算法的结构，就可以重定义该算法的某些特定步骤。这种类型的设计模式属于行为型模式。

  例如，去银行办理业务一般要经过以下4个流程：取号、排队、办理具体业务、对银行工作人员进行评 分等，其中取号、排队和对银行工作人员进行评分的业务对每个客户是一样的，可以在父类中实现，但 是办理具体业务却因人而异，它可能是存款、取款或者转账等，可以延迟到子类中实现。

#### 结构

  模板方法（Template Method）模式包含以下主要角色： 

* 抽象类（Abstract Class）：负责给出一个算法的轮廓和骨架。它由一个模板方法和若干个基 本方法构成。 
  * 模板方法：定义了算法的骨架，按某种顺序调用其包含的基本方法。 
  * 基本方法：是实现算法各个步骤的方法，是模板方法的组成部分。基本方法又可以分为三 种： 
    * 抽象方法(Abstract Method) ：一个抽象方法由抽象类声明、由其具体子类实现。 
    * 具体方法(Concrete Method) ：一个具体方法由一个抽象类或具体类声明并实现， 其子类可以进行覆盖也可以直接继承。 
    * 钩子方法(Hook Method) ：在抽象类中已经实现，包括用于判断的逻辑方法和需要 子类重写的空方法两种。 一般钩子方法是用于判断的逻辑方法，这类方法名一般为isXxx，返回值类型为 boolean类型。 
* 具体子类（Concrete Class）：实现抽象类中所定义的抽象方法和钩子方法，它们是一个顶级 逻辑的组成步骤。

  模板方法模式的钩子方法，在模板方法模式的父类中，我们可以定义一个方法，它默认不做任何事，子类可以 视情况要不要覆盖它，该方法称为“钩子”。

#### 例子

  炒菜的步骤是固定的，分为倒油、热油、倒蔬菜、倒调料品、翻炒等步骤。现通过模板方法模式来用代 码模拟。

```java
public abstract class AbstractClass {
  public final void cookProcess() {
    //第一步：倒油
    this.pourOil();
    //第二步：热油
    this.heatOil();
    //第三步：倒蔬菜
    this.pourVegetable();
    //第四步：倒调味料
    this.pourSauce();
    //第五步：翻炒
    this.fry();
  }
  
  //第二步：热油是一样的，所以直接实现
  public void heatOil() {
   System.out.println("热油");
  }
  
  //第三步：倒蔬菜是不一样的（一个下包菜，一个是下菜心）
  public abstract void pourVegetable();
  
  //第四步：倒调味料是不一样
  public abstract void pourSauce();
  
  //第五步：翻炒是一样的，所以直接实现
  public void fry(){
   System.out.println("炒啊炒啊炒到熟啊");
  }
}

public class ConcreteClass_BaoCai extends AbstractClass {
  @Override
  public void pourVegetable() {
  	System.out.println("下锅的蔬菜是包菜");
  }
  
  @Override
  public void pourSauce() {
  	System.out.println("下锅的酱料是辣椒");
  }
}

public class ConcreteClass_CaiXin extends AbstractClass {
  @Override
  public void pourVegetable() {
  	System.out.println("下锅的蔬菜是菜心");
  }
  
  @Override
  public void pourSauce() {
  	System.out.println("下锅的酱料是蒜蓉");
  }
}

public class Client {
  public static void main(String[] args) {
    //炒手撕包菜
    ConcreteClass_BaoCai baoCai = new ConcreteClass_BaoCai();
    baoCai.cookProcess();
    
    //炒蒜蓉菜心
    ConcreteClass_CaiXin caiXin = new ConcreteClass_CaiXin();
    caiXin.cookProcess();
  }
}
```

> 注意：为防止恶意操作，一般模板方法都加上 final 关键词。

#### 优缺点

  **优点：**

* 提高代码复用性

  将相同部分的代码放在抽象的父类中，而将不同的代码放入不同的子类中。

* 实现了反向控制

  通过一个父类调用其子类的操作，通过对子类的具体实现扩展不同的行为，实现了反向控制 ，并 符合“开闭原则”。

  **缺点：**

* 对每个不同的实现都需要定义一个子类，这会导致类的个数增加，系统更加庞大，设计也更加抽象。 
* 父类中的抽象方法由子类实现，子类执行的结果会影响父类的结果，这导致一种反向的控制结构， 它提高了代码阅读的难度。

#### 使用场景

  算法的整体步骤很固定，但其中个别部分易变时，这时候可以使用模板方法模式，将容易变的部分抽象出来，供子类实现。 需要通过子类来决定父类算法中某个步骤是否执行，实现子类对父类的反向控制。

#### 注意事项

  基本思想是：算法只存在于一个地方，也就是在父类中，容易修改。需要修改算 法时，只要修改父类的模板方法或者已经实现的某些步骤，子类就会继承这些修改 

  实现了最大化代码复用。父类的模板方法和已实现的某些步骤会被子类继承而直接 使用。 

  既统一了算法，也提供了很大的灵活性。父类的模板方法确保了算法的结构保持不 变，同时由子类提供部分步骤的实现。 

  该模式的不足之处：每一个不同的实现都需要一个子类实现，导致类的个数增加， 使得系统更加庞大

  一般模板方法都加上final关键字， 防止子类重写模板方法. 

  模板方法模式使用场景：当要完成在某个过程，该过程要执行一系列步骤 ，这一 系列的步骤基本相同，但其个别步骤在实现时 可能不同，通常考虑用模板方法模 式来处理。

### 命令模式

#### 简介

  命令模式（Command Pattern）：在软件设计中，我们经常需要向某些对象发送请求，但是并不知道请求的接收者是谁，也不知道被请求的操作是哪个， 我们只需在程序运行时指定具体的请求接收者即可，此时，可以 用命令模式来进行设计。

  命名模式使得请求发送者与请求接收者消除彼此之间的耦合，让 对象之间的调用关系更加灵活，实现解耦。  在命名模式中，会将一个请求封装为一个对象，以便使用不同参 数来表示不同的请求(即命名)，同时命令模式也支持可撤销的操作。

  通俗易懂的理解：将军发布命令，士兵去执行。其中有几个角色： 将军（命令发布者）、士兵（命令的具体执行者）、命令(连接将 军和士兵)。 Invoker是调用者（将军），Receiver是被调用者（士兵）， MyCommand是命令，实现了Command接口，持有接收对象。

  简单理解为将一个请求封装为一个对象，使发出请求的责任和执行请求的责任分割开。这样两者之间通过命令对象 进行沟通，这样方便将命令对象进行存储、传递、调用、增加与管理。

#### 结构

  命令模式包含以下主要角色：

* 抽象命令类（Command）角色： 定义命令的接口，声明执行的方法。 
* 具体命令（Concrete Command）角色：具体的命令，
* 实现命令接口；通常会持有接收者，并调 用接收者的功能来完成命令要执行的操作。 
* 实现者/接收者（Receiver）角色： 接收者，真正执行命令的对象。任何类都可能成为一个接收 者，只要它能够实现命令要求实现的相应功能。 
* 调用者/请求者（Invoker）角色： 要求命令对象执行请求，通常会持有命令对象，可以持有很 多的命令对象。这个是客户端真正触发命令并要求命令执行相应操作的地方，也就是说相当于使用 命令对象的入口。

#### 例子

  将上面的案例用代码实现，那我们就需要分析命令模式的角色在该案例中由谁来充当。 服务员： 就是调用者角色，由她来发起命令。 资深大厨： 就是接收者角色，真正命令执行的对象。 订单： 命令中包含订单。

```java
public interface Command {
	void execute();//只需要定义一个统一的执行方法
}

public class OrderCommand implements Command {
  //持有接受者对象
  private SeniorChef receiver;
  private Order order;
  public OrderCommand(SeniorChef receiver, Order order){
    this.receiver = receiver;
    this.order = order;
  }
  public void execute() {
    System.out.println(order.getDiningTable() + "桌的订单：");
    Set<String> keys = order.getFoodDic().keySet();
    
    for (String key : keys) {
    	receiver.makeFood(order.getFoodDic().get(key),key);
    }
    
    try {
    	Thread.sleep(100);//停顿一下 模拟做饭的过程
    } catch (InterruptedException e) {
    	e.printStackTrace();
    }
    
    System.out.println(order.getDiningTable() + "桌的饭弄好了");
  }
}

public class Order {
// 餐桌号码
  private int diningTable;
  // 用来存储餐名并记录份数
  private Map<String, Integer> foodDic = new HashMap<String, Integer>();
  public int getDiningTable() {
    return diningTable;
	}
  
  public void setDiningTable(int diningTable) {
  	this.diningTable = diningTable;
  }
  public Map<String, Integer> getFoodDic() {
  	return foodDic;
  }
  public void setFoodDic(String name, int num) {
  	foodDic.put(name,num);
  }
}

  // 资深大厨类 是命令的Receiver
public class SeniorChef {
  public void makeFood(int num,String foodName) {
  	System.out.println(num + "份" + foodName);
  }
}
public class Waitor {
  private ArrayList<Command> commands;//可以持有很多的命令对象
  public Waitor() {
  	commands = new ArrayList();
  }
  public void setCommand(Command cmd){
 		 commands.add(cmd);
  }
  // 发出命令 喊 订单来了，厨师开始执行
  public void orderUp() {
    System.out.println("美女服务员：叮咚，大厨，新订单来了.......");
    for (int i = 0; i < commands.size(); i++) {
    	Command cmd = commands.get(i);
      if (cmd != null) {
        cmd.execute();
      }
    }
  }
}

public class Client {
  public static void main(String[] args) {
    //创建2个order
    Order order1 = new Order();
    order1.setDiningTable(1);
    order1.getFoodDic().put("西红柿鸡蛋面",1);
    order1.getFoodDic().put("小杯可乐",2);
    
    Order order2 = new Order();
    order2.setDiningTable(3);
    order2.getFoodDic().put("尖椒肉丝盖饭",1);
    order2.getFoodDic().put("小杯雪碧",1);
    
    //创建接收者
    SeniorChef receiver=new SeniorChef();
    
    //将订单和接收者封装成命令对象
    OrderCommand cmd1 = new OrderCommand(receiver, order1);
    OrderCommand cmd2 = new OrderCommand(receiver, order2);
    
    //创建调用者 waitor
    Waitor invoker = new Waitor();
    invoker.setCommand(cmd1);
    invoker.setCommand(cmd2);
    //将订单带到柜台 并向厨师喊 订单来了
    invoker.orderUp();
   }
}

```

#### 优缺点

  **优点：**

* 降低系统的耦合度。命令模式能将调用操作的对象与实现该操作的对象解耦。 
* 增加或删除命令非常方便。采用命令模式增加与删除命令不会影响其他类，它满足“开闭原则”， 对扩展比较灵活。 
* 可以实现宏命令。命令模式可以与组合模式结合，将多个命令装配成一个组合命令，即宏命令。 
* 方便实现 Undo 和 Redo 操作。命令模式可以与后面介绍的备忘录模式结合，实现命令的撤销 与恢复。

  **缺点：**

* 使用命令模式可能会导致某些系统有过多的具体命令类。 
* 系统结构更加复杂。

#### 使用场景

* 系统需要将请求调用者和请求接收者解耦，使得调用者和接收者不直接交互。 
* 系统需要在不同的时间指定请求、将请求排队和执行请求。 
* 系统需要支持命令的撤销(Undo)操作和恢复(Redo)操作。

#### 注意事项

  将发起请求的对象与执行请求的对象解耦。发起请求的对象是调用者，调用者只要 调用命令对象的execute()方法就可以让接收者工作，而不必知道具体的接收者对 象是谁、是如何实现的，命令对象会负责让接收者执行请求的动作，也就是说：” 请求发起者”和“请求执行者”之间的解耦是通过命令对象实现的，命令对象起到 了纽带桥梁的作用。 

  容易设计一个命令队列。只要把命令对象放到列队，就可以多线程的执行命令

  容易实现对请求的撤销和重做

  命令模式不足：可能导致某些系统有过多的具体命令类，增加了系统的复杂度，这 点在在使用的时候要注意 

  空命令也是一种设计模式，它为我们省去了判空的操作。在上面的实例中，如果没 有用空命令，我们每按下一个按键都要判空，这给我们编码带来一定的麻烦。

  命令模式经典的应用场景：界面的一个按钮都是一条命令、模拟CMD（DOS命令） 订单的撤销/恢复、触发-反馈机制

### 访问者模式

#### 简介

  访问者模式（Visitor Pattern），封装一些作用于某种数据结构的各元素的操作， 它可以在不改变数据结构的前提下定义作用于这些元素的新的操作。

  主要将数据结构与数据操作分离，解决数据结构和操作耦合性问题 

  访问者模式的基本工作原理是：在被访问的类里面加一个对外提供接待访问者 的接口 

  访问者模式主要应用场景是：需要对一个对象结构中的对象进行很多不同操作 (这些操作彼此没有关联)，同时需要避免让这些操作"污染"这些对象的类，可以 选用访问者模式解决。

#### 结构

  访问者模式包含以下主要角色:

* 抽象访问者（Visitor）角色：定义了对每一个元素 （Element） 访问的行为，它的参数就是可 以访问的元素，它的方法个数理论上来讲与元素类个数（Element的实现类个数）是一样的，从 这点不难看出，访问者模式要求元素类的个数不能改变。 
* 具体访问者（ConcreteVisitor）角色：给出对每一个元素类访问时所产生的具体行为。 
* 抽象元素（Element）角色：定义了一个接受访问者的方法（ accept ），其意义是指，每一个元 素都要可以被访问者访问。 
* 具体元素（ConcreteElement）角色： 提供接受访问方法的具体实现，而这个具体的实现，通常情况下是使用访问者提供的访问该元素类的方法。 
* 对象结构（Object Structure）角色：定义当中所提到的对象结构，对象结构是一个抽象表述，具体点可以理解为一个具有容器性质或者复合对象特性的类，它会含有一组元素 （ Element ），并且可以迭代这些元素，供访问者访问。

#### 例子

  现在养宠物的人特别多，我们就以这个为例，当然宠物还分为狗，猫等，要给宠物喂食的话，主人可以喂，其他人也可以喂食。 

  访问者角色：给宠物喂食的人 具体访问者角色：主人、其他人 抽象元素角色：动物抽象类 具体元素角色：宠物狗、宠物猫 结构对象角色：主人家。

```java
public interface Person {
  void feed(Cat cat);
  void feed(Dog dog);
}
```

  创建不同的具体访问者角色（主人和其他人），都需要实现 Person 接口

```java
public class Owner implements Person {
  @Override
  public void feed(Cat cat) {
  	System.out.println("主人喂食猫");
  }
  @Override
  public void feed(Dog dog) {
  	System.out.println("主人喂食狗");
  }
}

public class Someone implements Person {
  @Override
  public void feed(Cat cat) {
    System.out.println("其他人喂食猫");
	}
  
  @Override
  public void feed(Dog dog) {
  	System.out.println("其他人喂食狗");
  }
}
```

  定义抽象节点 -- 宠物

```java
public interface Animal {
	void accept(Person person);
}
```

  定义实现 Animal 接口的 具体节点（元素）

```java
public class Dog implements Animal {
  @Override
  public void accept(Person person) {
    person.feed(this);
    System.out.println("好好吃，汪汪汪！！！");
  }
}

public class Cat implements Animal {
  @Override
  public void accept(Person person) {
    person.feed(this);
    System.out.println("好好吃，喵喵喵！！！");
  }
}
```

  定义对象结构，此案例中就是主人的家

```java
public class Home {
  private List<Animal> nodeList = new ArrayList<Animal>();
  public void action(Person person) {
    for (Animal node : nodeList) {
      node.accept(person);
    }
  }
  
  //添加操作
  public void add(Animal animal) {
   	nodeList.add(animal);
   }
}
```

  测试类：

```java
public class Client {
  public static void main(String[] args) {
    Home home = new Home();
    home.add(new Dog());
    home.add(new Cat());
    Owner owner = new Owner();
    home.action(owner);
    Someone someone = new Someone();
    home.action(someone);
  }
}
```

#### 优缺点

  **优点：**

* 扩展性好

  在不修改对象结构中的元素的情况下，为对象结构中的元素添加新的功能。 

* 复用性好 

  通过访问者来定义整个对象结构通用的功能，从而提高复用程度。 

* 分离无关行为 

  通过访问者来分离无关的行为，把相关的行为封装在一起，构成一个访问者，这样每一个访问者的 功能都比较单一。

  **缺点：**

* 对象结构变化很困难

  在访问者模式中，每增加一个新的元素类，都要在每一个具体访问者类中增加相应的具体操作，

* 违背了“开闭原则”。 

  违反了依赖倒置原则 访问者模式依赖了具体类，而没有依赖抽象类。

#### 使用场景

* 对象结构相对稳定，但其操作算法经常变化的程序。 
* 对象结构中的对象需要提供多种不同且不相关的操作，而且要避免让这些操作的变化影响对象的结 构。

#### 注意事项

  访问者模式符合单一职责原则、让程序具有优秀的扩展性、灵活性非常高，访问者模式可以对功能进行统一，可以做报表、UI、拦截器与过滤器，适用于数据 结构相对稳定的系统。

  具体元素对访问者公布细节，也就是说访问者关注了其他类的内部细节，这是迪米 特法则所不建议的, 这样造成了具体元素变更比较困难 ，违背了依赖倒转原则。访问者依赖的是具体元素，而不是抽象元素 ，因此，如果一个系统有比较稳定的数据结构，又有经常变化的功能需求，那么访问 者模式就是比较合适的。

#### 扩展

  访问者模式用到了一种双分派的技术。

  变量被声明时的类型叫做变量的静态类型，有些人又把静态类型叫做明显类型；而变量所引用的对象的 真实类型又叫做变量的实际类型。比如 Map map = new HashMap() ，map变量的静态类型是 Map ，实际类型是 HashMap 。根据对象的类型而对方法进行的选择，就是分派(Dispatch)，分派 (Dispatch)又分为两种，即静态分派和动态分派。 

  **静态分派(Static Dispatch)** 发生在编译时期，分派根据静态类型信息发生。静态分派对于我们来 说并不陌生，方法重载就是静态分派。 

  **动态分派(Dynamic Dispatch)** 发生在运行时期，动态分派动态地置换掉某个方法。Java通过方法 的重写支持动态分派。

**动态分派：**

  通过方法的重写支持动态分派。

```java
public class Animal {
  public void execute() {
  	System.out.println("Animal");
  }
}

public class Dog extends Animal {
  @Override
  public void execute() {
  	System.out.println("dog");
  }
}

public class Cat extends Animal {
  @Override
  public void execute() {
  	System.out.println("cat");
  }
}

public class Client {
  public static void main(String[] args) {
    Animal a = new Dog();
    a.execute();
    Animal a1 = new Cat();
    a1.execute();
  }
}
```

  上面代码的结果大家应该直接可以说出来，这不就是多态吗！运行执行的是子类中的方法。 Java编译器在编译时期并不总是知道哪些代码会被执行，因为编译器仅仅知道对象的静态类型，而不 知道对象的真实类型；而方法的调用则是根据对象的真实类型，而不是静态类型。

**静态分派：**

  通过方法重载支持静态分派。

```java
public class Animal {
}

public class Dog extends Animal {
}
public class Cat extends Animal {
}

public class Execute {
  public void execute(Animal a) {
  	System.out.println("Animal");
  }
  
  public void execute(Dog d) {
  	System.out.println("dog");
  }
  
  public void execute(Cat c) {
  	System.out.println("cat");
  }
}

public class Client {
  public static void main(String[] args) {
    Animal a = new Animal();
    Animal a1 = new Dog();
    Animal a2 = new Cat();
    Execute exe = new Execute();
    exe.execute(a);
    exe.execute(a1);
    exe.execute(a2);
  }
}
```

  重载方法的分派是根据静态类型进行的，这个分派过程在编译时期就完成了。

**双分派：**

  所谓双分派技术就是在选择一个方法的时候，不仅仅要根据消息接收者（receiver）的运行时区别， 还要根据参数的运行时区别。

```java
public class Animal {
  public void accept(Execute exe) {
  	exe.execute(this);
  }
}

public class Dog extends Animal {
  public void accept(Execute exe) {
  	exe.execute(this);
  }
}

public class Cat extends Animal {
  public void accept(Execute exe) {
  	exe.execute(this);
  }
}

public class Execute {
  public void execute(Animal a) {
  	System.out.println("animal");
  }
  public void execute(Dog d) {
  	System.out.println("dog");
  }
  public void execute(Cat c) {
  	System.out.println("cat");
  }
}

public class Client {
  public static void main(String[] args) {
    Animal a = new Animal();
    Animal d = new Dog();
    Animal c = new Cat();
    Execute exe = new Execute();
    a.accept(exe);
    d.accept(exe);
    c.accept(exe);
  }
}
```

  在上面代码中，客户端将Execute对象做为参数传递给Animal类型的变量调用的方法，这里完成第一 次分派，这里是方法重写，所以是动态分派，也就是执行实际类型中的方法，同时也 将自己this作为参 数传递进去，这里就完成了第二次分派 ，这里的Execute类中有多个重载的方法，而传递进行的是this， 就是具体的实际类型的对象。 说到这里，我们已经明白双分派是怎么回事了，但是它有什么效果呢？就是可以实现方法的动态绑定， 我们可以对上面的程序进行修改。

  双分派实现动态绑定的本质，就是在重载方法委派的前面加上了继承体系中覆盖的环节，由于覆盖是动 态的，所以重载就是动态的了。

### 迭代器模式

#### 简介

  迭代器模式（Iterator Pattern）是常用的设计模式，属于行为型模式，如果我们的集合元素是用不同的方式实现的，有数组，还有java的集合类， 或者还有其他方式，当客户端要遍历这些集合元素的时候就要使用多种遍历 方式，而且还会暴露元素的内部结构，可以考虑使用迭代器模式解决，迭代器模式，提供一种遍历集合元素的统一接口，用一致的方法遍历集合元素， 不需要知道集合对象的底层表示，即：不暴露其内部的结构。

#### 结构

  迭代器模式主要包含以下角色：

* 抽象聚合（Aggregate）角色：定义存储、添加、删除聚合元素以及创建迭代器对象的接口。
* 具体聚合（ConcreteAggregate）角色：实现抽象聚合类，返回一个具体迭代器的实例。 
* 抽象迭代器（Iterator）角色：定义访问和遍历聚合元素的接口，通常包含 hasNext()、 next() 等方法。 
* 具体迭代器（Concretelterator）角色：实现抽象迭代器接口中所定义的方法，完成对聚合对 象的遍历，记录遍历的当前位置。

#### 例子

  定义迭代器接口，声明hasNext、next方法。

```java
public interface StudentIterator {
  boolean hasNext();
  Student next();
}
```

  定义具体的迭代器类，重写所有的抽象方法

```java
public class StudentIteratorImpl implements StudentIterator {
  private List<Student> list;
  private int position = 0;
  
  public StudentIteratorImpl(List<Student> list) {
    this.list = list;
}
  @Override
  public boolean hasNext() {
  	return position < list.size();
  }
  
  @Override
  public Student next() {
    Student currentStudent = list.get(position);
    position ++;
    return currentStudent;
  }
}
```

  定义抽象容器类，包含添加元素，删除元素，获取迭代器对象的方法。

```java
public interface StudentAggregate {
  void addStudent(Student student);
  void removeStudent(Student student);
  StudentIterator getStudentIterator();
}
```

  定义具体的容器类，重写所有的方法

```java
public class StudentAggregateImpl implements StudentAggregate {
  private List<Student> list = new ArrayList<Student>(); // 学生列表
  @Override
  public void addStudent(Student student) {
  	this.list.add(student);
  }
  @Override
  public void removeStudent(Student student) {
  	this.list.remove(student);
  }
  @Override
  public StudentIterator getStudentIterator() {
  	return new StudentIteratorImpl(list);
  }
}
```

#### 优缺点

  **优点：**

* 它支持以不同的方式遍历一个聚合对象，在同一个聚合对象上可以定义多种遍历方式。在迭代器模 式中只需要用一个不同的迭代器来替换原有迭代器即可改变遍历算法，我们也可以自己定义迭代器的子类以支持新的遍历方式。
* 迭代器简化了聚合类。由于引入了迭代器，在原有的聚合对象中不需要再自行提供数据遍历等方 法，这样可以简化聚合类的设计。
* 在迭代器模式中，由于引入了抽象层，增加新的聚合类和迭代器类都很方便，无须修改原有代码， 满足 “开闭原则” 的要求。

**缺点：**

* 增加了类的个数，这在一定程度上增加了系统的复杂性。

#### 使用场景

* 当需要为聚合对象提供多种遍历方式时。 
* 当需要为遍历不同的聚合结构提供一个统一的接口时。 
* 当访问一个聚合对象的内容而无须暴露其内部细节的表示时。

#### 注意事项

  提供一个统一的方法遍历对象，客户不用再考虑聚合的类型，使用一种方法就可以 遍历对象了。 隐藏了聚合的内部结构，客户端要遍历聚合的时候只能取到迭代器，而不会知道聚 合的具体组成。 

  提供了一种设计思想，就是一个类应该只有一个引起变化的原因（叫做单一责任 原则）。在聚合类中，我们把迭代器分开，就是要把管理对象集合和遍历对象集 合的责任分开，这样一来集合改变的话，只影响到聚合对象。而如果遍历方式改变 的话，只影响到了迭代器。 当要展示一组相似对象，或者遍历一组相同对象时使用, 适合使用迭代器模式  每个聚合对象都要一个迭代器，会生成多个迭代器不好管理。

### 观察者模式

#### 简介

  观察者模式：对象之间多对一依赖的一种设计方案，被依赖的对象为Subject， 依赖的对象为Observer，Subject通知Observer变化。

  又被称为发布-订阅（Publish/Subscribe）模式，它定义了一种一对多的依赖关系，让多个观察者 对象同时监听某一个主题对象。这个主题对象在状态变化时，会通知所有的观察者对象，使他们能够自 动更新自己。

#### 结构

  在观察者模式中有如下角色：

* Subject：抽象主题（抽象被观察者），抽象主题角色把所有观察者对象保存在一个集合里，每 个主题都可以有任意数量的观察者，抽象主题提供一个接口，可以增加和删除观察者对象。
* ConcreteSubject：具体主题（具体被观察者），该角色将有关状态存入具体观察者对象，在具 体主题的内部状态发生改变时，给所有注册过的观察者发送通知。 
* Observer：抽象观察者，是观察者的抽象类，它定义了一个更新接口，使得在得到主题更改通知 时更新自己。 
* ConcrereObserver：具体观察者，实现抽象观察者定义的更新接口，以便在得到主题更改通知 时更新自身的状态。

#### 例子

  在使用微信公众号时，大家都会有这样的体验，当你关注的公众号中有新内容更新的话，它就会推送给 关注公众号的微信用户端。我们使用观察者模式来模拟这样的场景，微信用户就是观察者，微信公众号 是被观察者，有多个的微信用户关注了程序猿这个公众号。

  定义抽象观察者类，里面定义一个更新的方法

```java
public interface Observer {
	void update(String message);
}
```

  定义具体观察者类，微信用户是观察者，里面实现了更新的方法

```java
public class WeixinUser implements Observer {
  // 微信用户名
  private String name;
  public WeixinUser(String name) {
    this.name = name;
  }
  
  @Override
  public void update(String message) {
  	System.out.println(name + "-" + message);
  }
}
```

  定义抽象主题类，提供了attach、detach、notify三个方法

```java
public interface Subject {
  //增加订阅者
  public void attach(Observer observer);
  //删除订阅者
  public void detach(Observer observer);
  //通知订阅者更新消息
  public void notify(String message);
}
```

  微信公众号是具体主题（具体被观察者），里面存储了订阅该公众号的微信用户，并实现了抽象主题中 的方法

```java
public class SubscriptionSubject implements Subject {
  //储存订阅公众号的微信用户
  private List<Observer> weixinUserlist = new ArrayList<Observer>();
  @Override
  public void attach(Observer observer) {
  	weixinUserlist.add(observer);
  }
  
  @Override
  public void detach(Observer observer) {
  	weixinUserlist.remove(observer);
  }
  
  @Override
  public void notify(String message) {
    for (Observer observer : weixinUserlist) {
    	observer.update(message);
    }
  }
}
```

  客户端程序

```java
public class Client {
  public static void main(String[] args) {
    SubscriptionSubject mSubscriptionSubject=new SubscriptionSubject();
    //创建微信用户
    WeixinUser user1=new WeixinUser("孙悟空");
    WeixinUser user2=new WeixinUser("猪悟能");
    WeixinUser user3=new WeixinUser("沙悟净");
    //订阅公众号
    mSubscriptionSubject.attach(user1);
    mSubscriptionSubject.attach(user2);
    mSubscriptionSubject.attach(user3);
    //公众号更新发出消息给订阅的微信用户
    mSubscriptionSubject.notify("传智黑马的专栏更新了");
  }
}
```

#### 优缺点

  **优点：**

  降低了目标与观察者之间的耦合关系，两者之间是抽象耦合关系。 被观察者发送通知，所有注册的观察者都会收到信息【可以实现广播机制】。

  **缺点：**

  如果观察者非常多的话，那么所有的观察者收到被观察者发送的通知会耗时 如果被观察者有循环依赖的话，那么被观察者发送通知会使观察者循环调用，会导致系统崩溃

#### 使用场景

  对象间存在一对多关系，一个对象的状态发生改变会影响其他对象。 当一个抽象模型有两个方面，其中一个方面依赖于另一方面时。

### 中介者模式

#### 简介

  一般来说，同事类之间的关系是比较复杂的，多个同事类之间互相关联时，他们之间的关系会呈现为复 杂的网状结构，这是一种过度耦合的架构，即不利于类的复用，也不稳定。例如在下左图中，有六个同 事类对象，假如对象1发生变化，那么将会有4个对象受到影响。如果对象2发生变化，那么将会有5个 对象受到影响。也就是说，同事类之间直接关联的设计是不好的。 如果引入中介者模式，那么同事类之间的关系将变为星型结构，从下右图中可以看到，任何一个类的变 动，只会影响的类本身，以及中介者，这样就减小了系统的耦合。一个好的设计，必定不会把所有的对 象关系处理逻辑封装在本类中，而是使用一个专门的类来管理那些不属于自己的行为。

  中介者模式（Mediator Pattern），又叫调停模式，用一个中介对象来封装一系列的对象交互。 中介者使各个对象不需要显式地相互引用，从而使其耦合松散，而且可以独立地改变它们之间的交互， 中介者模式属于行为型模式，使代码易于维护， 比如MVC模式，C（Controller控制器）是M（Model模型）和V（View视图）的中 介者，在前后端交互时起到了中间人的作。

#### 结构

  中介者模式包含以下主要角色：

* 抽象中介者（Mediator）角色：它是中介者的接口，提供了同事对象注册与转发同事对象信息的 抽象方法。 
* 具体中介者（ConcreteMediator）角色：实现中介者接口，定义一个 List 来管理同事对 象，协调各个同事角色之间的交互关系，因此它依赖于同事角色。
* 抽象同事类（Colleague）角色：定义同事类的接口，保存中介者对象，提供同事对象交互的抽 象方法，实现所有相互影响的同事类的公共功能。 
* 具体同事类（Concrete Colleague）角色：是抽象同事类的实现者，当需要与其他同事对象交 互时，由中介者对象负责后续的交互。

#### 例子

  现在租房基本都是通过房屋中介，房主将房屋托管给房屋中介，而租房者从房屋中介获取房屋信息。房 屋中介充当租房者与房屋所有者之间的中介者。

```java
//抽象中介者
public abstract class Mediator {
	//申明一个联络方法
	public abstract void constact(String message,Person person);
}

//抽象同事类
public abstract class Person {
  protected String name;
  protected Mediator mediator;
  
  public Person(String name,Mediator mediator){
    this.name = name;
    this.mediator = mediator;
  }
}

//具体同事类 房屋拥有者
public class HouseOwner extends Person {
  public HouseOwner(String name, Mediator mediator) {
  	super(name, mediator);
  }
  //与中介者联系
  public void constact(String message){
  	mediator.constact(message, this);
  }
  //获取信息
  public void getMessage(String message){
  	System.out.println("房主" + name +"获取到的信息：" + message);
  }
}

//具体同事类 承租人
public class Tenant extends Person {
  public Tenant(String name, Mediator mediator) {
  	super(name, mediator);
  }
  //与中介者联系
  public void constact(String message){
  	mediator.constact(message, this);
  }
  //获取信息
  public void getMessage(String message){
  	System.out.println("租房者" + name +"获取到的信息：" + message);
  }
}
//中介机构
public class MediatorStructure extends Mediator {
  //首先中介结构必须知道所有房主和租房者的信息
  private HouseOwner houseOwner;
  private Tenant tenant;
  public HouseOwner getHouseOwner() {
  	return houseOwner;
  }
  public void setHouseOwner(HouseOwner houseOwner) {
  	this.houseOwner = houseOwner;
  }
  public Tenant getTenant() {
  	return tenant;
  }
  public void setTenant(Tenant tenant) {
  	this.tenant = tenant;
  }
  public void constact(String message, Person person) {
    if (person == houseOwner) { //如果是房主，则租房者获得信息
   		tenant.getMessage(message);
    } else { //反正则是房主获得信息
    	houseOwner.getMessage(message);
    }
  }
}
//测试类
public class Client {
  public static void main(String[] args) {
    //一个房主、一个租房者、一个中介机构
    MediatorStructure mediator = new MediatorStructure();
    //房主和租房者只需要知道中介机构即可
    HouseOwner houseOwner = new HouseOwner("张三", mediator);
    Tenant tenant = new Tenant("李四", mediator);
    //中介结构要知道房主和租房者
    mediator.setHouseOwner(houseOwner);
    mediator.setTenant(tenant);
    tenant.constact("需要租三室的房子");
    houseOwner.constact("我这有三室的房子，你需要租吗？");
  }
}
```

#### 优缺点

  **优点：**

* 松散耦合 

  中介者模式通过把多个同事对象之间的交互封装到中介者对象里面，从而使得同事对象之间松散耦 合，基本上可以做到互补依赖。这样一来，同事对象就可以独立地变化和复用，而不再像以前那样 “牵一处而动全身”了。 

* 集中控制交互 

  多个同事对象的交互，被封装在中介者对象里面集中管理，使得这些交互行为发生变化的时候，只 需要修改中介者对象就可以了，当然如果是已经做好的系统，那么就扩展中介者对象，而各个同事 类不需要做修改。 

* 一对多关联转变为一对一的关联 

  没有使用中介者模式的时候，同事对象之间的关系通常是一对多的，引入中介者对象以后，中介者 对象和同事对象的关系通常变成双向的一对一，这会让对象的关系更容易理解和实现。

  **缺点：**

  当同事类太多时，中介者的职责将很大，它会变得复杂而庞大，以至于系统难以维护。

#### 使用场景

  系统中对象之间存在复杂的引用关系，系统结构混乱且难以理解。 当想创建一个运行于多个类之间的对象，又不想生成新的子类时。

#### 注意事项

  多个类相互耦合，会形成网状结构, 使用中介者模式将网状结构分离为星型结构， 进行解耦，减少类间依赖，降低了耦合，符合迪米特原则，中介者承担了较多的责任，一旦中介者出现了问题，整个系统就会受到影响，如果设计不当，中介者对象本身变得过于复杂，这点在实际使用时，要特别注意。

### 备忘录模式

#### 简介

  备忘录模式（Memento Pattern）又叫快照模式，在不破坏封装性的前提下，捕获一个对象的内部状态，并在该对象之外保存这个状态。这样以后就可将该对象恢复到原先保存的状态。

  可以这里理解备忘录模式：现实生活中的备忘录是用来记录某些要去做的事情， 或者是记录已经达成的共同意见的事情，以防忘记了。而在软件层面，备忘录 模式有着相同的含义，备忘录对象主要用来记录一个对象的某种状态，或者某 些数据，当要做回退时，可以从备忘录对象里获取原来的数据进行恢复操作。

  备忘录模式属于行为型模式

#### 结构

  备忘录模式的主要角色如下：

* 发起人（Originator）角色：记录当前时刻的内部状态信息，提供创建备忘录和恢复备忘录数据 的功能，实现其他业务功能，它可以访问备忘录里的所有信息。 
* 备忘录（Memento）角色：负责存储发起人的内部状态，在需要的时候提供这些内部状态给发起 人。 
* 管理者（Caretaker）角色：对备忘录进行管理，提供保存与获取备忘录的功能，但其不能对备 忘录的内容进行访问与修改。

> > 备忘录有两个等效的接口： 
> >
> > * 窄接口：管理者(Caretaker)对象（和其他发起人对象之外的任何对象）看到的是备忘录 的窄接口(narror Interface)，这个窄接口只允许他把备忘录对象传给其他的对象。 
> > * 宽接口：与管理者看到的窄接口相反，发起人对象可以看到一个宽接口(wide Interface)，这个宽接口允许它读取所有的数据，以便根据这些数据恢复这个发起人对象 的内部状态。

#### 例子

  游戏中的某个场景，一游戏角色有生命力、攻击力、防御力等数据，在打Boss前和后一定会不一样 的，我们允许玩家如果感觉与Boss决斗的效果不理想可以让游戏恢复到决斗之前的状态。

  要实现上述案例，有两种方式： “白箱”备忘录模式 “黑箱”备忘录模式。

##### “白箱”备忘录模式

  备忘录角色对任何对象都提供一个接口，即宽接口，备忘录角色的内部所存储的状态就对所有对象公开。

```java
//游戏角色类
public class GameRole {
  private int vit; //生命力
  private int atk; //攻击力
  private int def; //防御力
  //初始化状态
  public void initState() {
    this.vit = 100;
    this.atk = 100;
    this.def = 100;
  }
  //战斗
  public void fight() {
    this.vit = 0;
    this.atk = 0;
    this.def = 0;
  }
  //保存角色状态
  public RoleStateMemento saveState() {
  	return new RoleStateMemento(vit, atk, def);
  }
  //回复角色状态
  public void recoverState(RoleStateMemento roleStateMemento) {
    this.vit = roleStateMemento.getVit();
    this.atk = roleStateMemento.getAtk();
    this.def = roleStateMemento.getDef();
  }
  public void stateDisplay() {
    System.out.println("角色生命力：" + vit);
    System.out.println("角色攻击力：" + atk);
    System.out.println("角色防御力：" + def);
  }
  public int getVit() {
  	return vit;
  }
  public void setVit(int vit) {
  	this.vit = vit;
  }
  public int getAtk() {
  	return atk;
  }
  public void setAtk(int atk) {
  	this.atk = atk;
  }
  public int getDef() {
  	return def;
  }
  public void setDef(int def) {
  	this.def = def;
  }
}

//游戏状态存储类(备忘录类)
public class RoleStateMemento {
  private int vit;
  private int atk;
  private int def;
  
  public RoleStateMemento(int vit, int atk, int def) {
    this.vit = vit;
    this.atk = atk;
    this.def = def;
  }
  public int getVit() {
  	return vit;
  }
  public void setVit(int vit) {
  	this.vit = vit;
  }
  public int getAtk() {
  	return atk;
  }
  public void setAtk(int atk) {
  	this.atk = atk;
  }
  public int getDef() {
  	return def;
  }
  public void setDef(int def) {	
    this.def = def;
	}
}

//角色状态管理者类
public class RoleStateCaretaker {
  private RoleStateMemento roleStateMemento;
  public RoleStateMemento getRoleStateMemento() {
  	return roleStateMemento;
  }
  public void setRoleStateMemento(RoleStateMemento roleStateMemento) {
  	this.roleStateMemento = roleStateMemento;
  }
}

//测试类
public class Client {
  public static void main(String[] args) {
    System.out.println("------------大战Boss前------------");
    //大战Boss前
    GameRole gameRole = new GameRole();
    gameRole.initState();
    gameRole.stateDisplay();
    //保存进度
    RoleStateCaretaker roleStateCaretaker = new RoleStateCaretaker();
    roleStateCaretaker.setRoleStateMemento(gameRole.saveState());
    System.out.println("------------大战Boss后------------");
    //大战Boss时，损耗严重
    gameRole.fight();
    gameRole.stateDisplay();
    System.out.println("------------恢复之前状态------------");
    //恢复之前状态
    gameRole.recoverState(roleStateCaretaker.getRoleStateMemento());
    gameRole.stateDisplay();
  }
}
```

  分析：白箱备忘录模式是破坏封装性的。但是通过程序员自律，同样可以在一定程度上实现模式 的大部分用意。

##### “黑箱”备忘录模式

  备忘录角色对发起人对象提供一个宽接口，而为其他对象提供一个窄接口。在Java语言中，实现双重 接口的办法就是将备忘录类设计成发起人类的内部成员类。 将 RoleStateMemento 设为 GameRole 的内部类，从而将 RoleStateMemento 对象封装在 GameRole 里面；在外面提供一个标识接口 Memento 给 RoleStateCaretaker 及其他对象使用。 这样 GameRole 类看到的是 RoleStateMemento 所有的接口，而 RoleStateCaretaker 及其他对 象看到的仅仅是标识接口 Memento 所暴露出来的接口，从而维护了封装型。

  窄接口 Memento ，这是一个标识接口，因此没有定义出任何的方法

```java
public interface Memento {
}
```

  定义发起人类 GameRole ，并在内部定义备忘录内部类 RoleStateMemento （该内部类设置为私有 的）。

```java
/游戏角色类
public class GameRole {
  private int vit; //生命力
  private int atk; //攻击力
  private int def; //防御力
  //初始化状态
  public void initState() {
    this.vit = 100;
    this.atk = 100;
    this.def = 100;
  }
  //战斗
  public void fight() {
    this.vit = 0;
    this.atk = 0;
    this.def = 0;
  }
  //保存角色状态
  public Memento saveState() {
  	return new RoleStateMemento(vit, atk, def);
  }
  //回复角色状态
  public void recoverState(Memento memento) {
    RoleStateMemento roleStateMemento = (RoleStateMemento) memento;
    this.vit = roleStateMemento.getVit();
    this.atk = roleStateMemento.getAtk();
    this.def = roleStateMemento.getDef();
  }
  public void stateDisplay() {
    System.out.println("角色生命力：" + vit);
    System.out.println("角色攻击力：" + atk);
    System.out.println("角色防御力：" + def);
  }
  public int getVit() {
  	return vit;
  }
  public void setVit(int vit) {
  	this.vit = vit;
  }
  public int getAtk() {
  	return atk;
  }
  public void setAtk(int atk) {
  	this.atk = atk;
  }
  public int getDef() {
  	return def;
  }
  public void setDef(int def) {
  	this.def = def;
  }
  
  private class RoleStateMemento implements Memento {
    private int vit;
    private int atk;
    private int def;
    
  public RoleStateMemento(int vit, int atk, int def) {
    this.vit = vit;
    this.atk = atk;
    this.def = def;
  }
  public int getVit() {
  	return vit;
  }
  public void setVit(int vit) {
  	this.vit = vit;
  }
  public int getAtk() {
  	return atk;
  }
  public void setAtk(int atk) {
  	this.atk = atk;
  }
  public void stateDisplay() {
    System.out.println("角色生命力：" + vit);
    System.out.println("角色攻击力：" + atk);
    System.out.println("角色防御力：" + def);
  }
  public int getVit() {
  	return vit;
  }
  public void setVit(int vit) {
  	this.vit = vit;
  }
  public int getAtk() {
  	return atk;
  }
  public void setAtk(int atk) {
  	this.atk = atk;
  }
  public int getDef() {
  	return def;
  }
  public void setDef(int def) {
  	this.def = def;
  }
  private class RoleStateMemento implements Memento {
    private int vit;
    private int atk;
    private int def;
    
    public RoleStateMemento(int vit, int atk, int def) {
      this.vit = vit;
      this.atk = atk;
      this.def = def;
    }
    public int getVit() {
    	return vit;
    }
    public void setVit(int vit) {
    	this.vit = vit;
    }
    public int getAtk() {
    	return atk;
    }
    public void setAtk(int atk) {
    	this.atk = atk;
    }
    public int getDef() {
      return def;
    }
    public void setDef(int def) {
      this.def = def;
    }
  }
}
```

  负责人角色类 RoleStateCaretaker 能够得到的备忘录对象是以 Memento 为接口的，由于这个接 口仅仅是一个标识接口，因此负责人角色不可能改变这个备忘录对象的内容。

```java
//角色状态管理者类
public class RoleStateCaretaker {
  private Memento memento;
  public Memento getMemento() {
  	return memento;
  }
  public void setMemento(Memento memento) {
  	this.memento = memento;
  }
}
```

  客户端测试类

```java
public class Client {
  public static void main(String[] args) {
    
    System.out.println("------------大战Boss前------------");
    
    //大战Boss前
    GameRole gameRole = new GameRole();
    gameRole.initState();
    gameRole.stateDisplay();
    
    //保存进度
    RoleStateCaretaker roleStateCaretaker = new RoleStateCaretaker();
    roleStateCaretaker.setMemento(gameRole.saveState());
    System.out.println("------------大战Boss后------------");
    
    //大战Boss时，损耗严重
    gameRole.fight();
    gameRole.stateDisplay();
    System.out.println("------------恢复之前状态------------");
    
    //恢复之前状态
    gameRole.recoverState(roleStateCaretaker.getMemento());
    gameRole.stateDisplay();
  }
}
```

#### 优缺点

  **优点：**

* 提供了一种可以恢复状态的机制。当用户需要时能够比较方便地将数据恢复到某个历史的状态。 
* 实现了内部状态的封装。除了创建它的发起人之外，其他对象都不能够访问这些状态信息。 
* 简化了发起人类。发起人不需要管理和保存其内部状态的各个备份，所有状态信息都保存在备忘录 中，并由管理者进行管理，这符合单一职责原则。

  **缺点：**

* 资源消耗大。如果要保存的内部状态信息过多或者特别频繁，将会占用比较大的内存资源。

#### 使用场景

  需要保存与恢复数据的场景，如玩游戏时的中间结果的存档功能。 需要提供一个可回滚操作的场景，如 Word、记事本、Photoshop，idea等软件在编辑时按 Ctrl+Z 组合键，还有数据库中事务操作。

#### 注意事项

  给用户提供了一种可以恢复状态的机制，可以使用户能够比较方便地回到某个历史 的状态，实现了信息的封装，使得用户不需要关心状态的保存细节，如果类的成员变量过多，势必会占用比较大的资源，而且每一次保存都会消耗一定 的内存, 这个需要注意 ，适用的应用场景：1、后悔药。 2、打游戏时的存档。 3、Windows 里的 ctri + z。 4、IE 中的后退。 4、数据库的事务管理，为了节约内存，备忘录模式可以和原型模式配合使用。

### 解释器模式

#### 简介

  在编译原理中，一个算术表达式通过词法分析器形成词法单元，而后这些词法 单元再通过语法分析器构建语法分析树，最终形成一颗抽象的语法分析树。这 里的词法分析器和语法分析器都可以看做是解释器，在编译原理中，一个算术表达式通过词法分析器形成词法单元，而后这些词法 单元再通过语法分析器构建语法分析树，最终形成一颗抽象的语法分析树。这 里的词法分析器和语法分析器都可以看做是解释器。

  解释器就是要解析出来语句的含义。

**但是如何描述规则呢？** 文法（语法）规则： 文法是用于描述语言的语法结构的形式规则。

```
expression ::= value | plus | minus
plus ::= expression ‘+’ expression
minus ::= expression ‘-’ expression
value ::= integer
```

> > 注意： 这里的符号“::=”表示“定义为”的意思，竖线 | 表示或，左右的其中一个，引号内为字 符本身，引号外为语法。

  上面规则描述为 ： 

  表达式可以是一个值，也可以是plus或者minus运算，而plus和minus又是由表达式结合运算符构 成，值的类型为整型数。

**抽象语法树：** 在计算机科学中，抽象语法树（AbstractSyntaxTree，AST），或简称语法树（Syntax tree）， 是源代码语法结构的一种抽象表示。它以树状的形式表现编程语言的语法结构，树上的每个节点都表示 源代码中的一种结构。

#### 结构

  解释器模式包含以下主要角色。

* 抽象表达式（Abstract Expression）角色：定义解释器的接口，约定解释器的解释操作，主要包含解释方法 interpret()。 
* 终结符表达式（Terminal Expression）角色：是抽象表达式的子类，用来实现文法中与终结符相关的操作，文法中的每一个终结符都有一个具体终结表达式与之相对应。 
* 非终结符表达式（Nonterminal Expression）角色：也是抽象表达式的子类，用来实现文法 中与非终结符相关的操作，文法中的
* 每条规则都对应于一个非终结符表达式
* 环境（Context）角色：通常包含各个解释器需要的数据或是公共的功能，一般用来传递被所有 解释器共享的数据，后面的解释器可以从这里获取这些值。 
* 客户端（Client）：主要任务是将需要分析的句子或表达式转换成使用解释器对象描述的抽象语 法树，然后调用解释器的解释方法，当然也可以通过环境角色间接访问解释器的解释方法。

#### 例子

  设计实现加减法的软件。

```java
//抽象角色AbstractExpression
public abstract class AbstractExpression {
	public abstract int interpret(Context context);
}

//终结符表达式角色
public class Value extends AbstractExpression {
  private int value;
  public Value(int value) {
  	this.value = value;
  }
  @Override
  public int interpret(Context context) {
  	return value;
  }
  @Override
  public String toString() {
  	return new Integer(value).toString();
  }
}

//非终结符表达式角色 加法表达式
public class Plus extends AbstractExpression {
  private AbstractExpression left;
  private AbstractExpression right;
  public Plus(AbstractExpression left, AbstractExpression right) {
    this.left = left;
    this.right = right;
  }
  @Override
  public int interpret(Context context) {
  	return left.interpret(context) + right.interpret(context);
  }
  @Override
  public String toString() {
  	return "(" + left.toString() + " + " + right.toString() + ")";
  }
}

///非终结符表达式角色 减法表达式
public class Minus extends AbstractExpression {
  private AbstractExpression left;
  private AbstractExpression right;
  public Minus(AbstractExpression left, AbstractExpression right) {
    this.left = left;
    this.right = right;
  }
  @Override
  public int interpret(Context context) {
  	return left.interpret(context) - right.interpret(context);
  }
  @Override
  public String toString() {
  	return "(" + left.toString() + " - " + right.toString() + ")";
  }
}
//终结符表达式角色 变量表达式
public class Variable extends AbstractExpression {
  private String name;
  public Variable(String name) {
  	this.name = name;
  }
  @Override
  public int interpret(Context ctx) {
  	return ctx.getValue(this);
  }
  @Override
  public String toString() {
  	return name;
  }
}
//测试类
public class Client {
  public static void main(String[] args) {
    Context context = new Context();
    Variable a = new Variable("a");
    Variable b = new Variable("b");
    Variable c = new Variable("c");
    Variable d = new Variable("d");
    Variable e = new Variable("e");
    //Value v = new Value(1);
    context.assign(a, 1);
    context.assign(b, 2);
    context.assign(c, 3);
    context.assign(d, 4);
    context.assign(e, 5);
    AbstractExpression expression = new Minus(new Plus(new Plus(new
    Plus(a, b), c), d), e);
    System.out.println(expression + "= " +
    expression.interpret(context));
  }
}
```

#### 优缺点

  **优点：**

* 易于改变和扩展文法。 由于在解释器模式中使用类来表示语言的文法规则，因此可以通过继承等机制来改变或扩展文法。 每一条文法规则都可以表示为一个类，因此可以方便地实现一个简单的语言。 
* 实现文法较为容易。 在抽象语法树中每一个表达式节点类的实现方式都是相似的，这些类的代码编写都不会特别复杂。 
* 增加新的解释表达式较为方便。 如果用户需要增加新的解释表达式只需要对应增加一个新的终结符表达式或非终结符表达式类，原 有表达式类代码无须修改，符合 "开闭原则"。

  **缺点：**

* 对于复杂文法难以维护。 在解释器模式中，每一条规则至少需要定义一个类，因此如果一个语言包含太多文法规则，类的个 数将会急剧增加，导致系统难以管理和维护。 
* 执行效率较低。 由于在解释器模式中使用了大量的循环和递归调用，因此在解释较为复杂的句子时其速度很慢，而 且代码的调试过程也比较麻烦。

#### 使用场景

  当语言的文法较为简单，且执行效率不是关键问题时。 当问题重复出现，且可以用一种简单的语言来进行表达时。 当一个语言需要解释执行，并且语言中的句子可以表示为一个抽象语法树的时候。

#### 注意事项

  当有一个语言需要解释执行，可将该语言中的句子表示为一个抽象语法树，就可以 考虑使用解释器模式，让程序具有良好的扩展性 ，应用场景：编译器、运算表达式计算、正则表达式、机器人等 ，使用解释器可能带来的问题：解释器模式会引起类膨胀、解释器模式采用递归调用 方法，将会导致调试非常复杂、效率可能降低。

### 状态模式

#### 简介

  状态模式（State Pattern）：它主要用来解决对象在多种状态转换时，需要对外 输出不同的行为的问题。状态和行为是一一对应的，状态之间可以相互转换，当一个对象的内在状态改变时，允许改变其行为，这个对象看起来像是改变了 其类。

#### 结构

  状态模式包含以下主要角色。

* 环境（Context）角色：也称为上下文，它定义了客户程序需要的接口，维护一个当前状态，并 将与状态相关的操作委托给当前状态对象来处理。 
* 抽象状态（State）角色：定义一个接口，用以封装环境对象中的特定状态所对应的行为。 
* 具体状态（Concrete State）角色：实现抽象状态所对应的行为。

#### 例子

  电梯案例

```java
//抽象状态类
public abstract class LiftState {
  //定义一个环境角色，也就是封装状态的变化引起的功能变化
  protected Context context;
  public void setContext(Context context) {
  	this.context = context;
  }
  //电梯开门动作
  public abstract void open();
  //电梯关门动作
  public abstract void close();
  //电梯运行动作
  public abstract void run();
  //电梯停止动作
  public abstract void stop();
}

//开启状态
public class OpenningState extends LiftState {
  //开启当然可以关闭了，我就想测试一下电梯门开关功能
  @Override
  public void open() {
  	System.out.println("电梯门开启...");
  }
  @Override
  public void close() {
  	//状态修改
  	super.context.setLiftState(Context.closeingState);
    //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
    super.context.getLiftState().close();
  }
  //电梯门不能开着就跑，这里什么也不做
  @Override
  public void run() {
  	//do nothing
  }
  //开门状态已经是停止的了
  @Override
  public void stop() {
  	//do nothing
  }
}

//运行状态
public class RunningState extends LiftState {
  //运行的时候开电梯门？你疯了！电梯不会给你开的
  @Override
  public void open() {
  	//do nothing
  }
  //电梯门关闭？这是肯定了
  @Override
  public void close() {//虽然可以关门，但这个动作不归我执行
  	//do nothing
  }
  //这是在运行状态下要实现的方法
  @Override
  public void run() {
  	System.out.println("电梯正在运行...");
  }
  //这个事绝对是合理的，光运行不停止还有谁敢做这个电梯？！估计只有上帝了
  @Override
  public void stop() {
    super.context.setLiftState(Context.stoppingState);
    super.context.stop();
  }
}

//停止状态
public class StoppingState extends LiftState {
  //停止状态，开门，那是要的！
  @Override
  public void open() {
    //状态修改
    super.context.setLiftState(Context.openningState);
    //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
    super.context.getLiftState().open();
  }
  @Override
  public void close() {//虽然可以关门，但这个动作不归我执行
    //状态修改
    super.context.setLiftState(Context.closeingState);
    //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
    super.context.getLiftState().close();
  }
  //停止状态再跑起来，正常的很
  @Override
  public void run() {
    //状态修改
    super.context.setLiftState(Context.runningState);
    //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
    super.context.getLiftState().run();
  }
  //停止状态是怎么发生的呢？当然是停止方法执行了
  @Override
  public void stop() {
  	System.out.println("电梯停止了...");
  }
}

//关闭状态
public class ClosingState extends LiftState {
  @Override
  //电梯门关闭，这是关闭状态要实现的动作
  public void close() {
  	System.out.println("电梯门关闭...");
  }
  //电梯门关了再打开，逗你玩呢，那这个允许呀
  @Override
  public void open() {
    super.context.setLiftState(Context.openningState);
  	super.context.open();
  }
  //电梯门关了就跑，这是再正常不过了
  @Override
  public void run() {
    super.context.setLiftState(Context.runningState);
    super.context.run();
  }
  //电梯门关着，我就不按楼层
  @Override
  public void stop() {
    super.context.setLiftState(Context.stoppingState);
    super.context.stop();
  }
}

//环境角色
public class Context {
	//定义出所有的电梯状态
  public final static OpenningState openningState = new OpenningState();//开门状态，这时候电梯只能关闭
  public final static ClosingState closeingState = new ClosingState();//关闭状态，这时候电梯可以运行、停止和开门
  public final static RunningState runningState = new RunningState();//运行状态，这时候电梯只能停止
  public final static StoppingState stoppingState = new StoppingState();//停止状态，这时候电梯可以开门、运行
  //定义一个当前电梯状态
  private LiftState liftState;
  public LiftState getLiftState() {
  	return this.liftState;
  }
  public void setLiftState(LiftState liftState) {
  //当前环境改变
  	this.liftState = liftState;
    //把当前的环境通知到各个实现类中
    this.liftState.setContext(this);
  }
  public void open() {
  	this.liftState.open();
  }
  public void close() {
  	this.liftState.close();
  }
  public void run() {
  	this.liftState.run();
  }
  public void stop() {
  	this.liftState.stop();
  }
}

//测试类
public class Client {
  public static void main(String[] args) {
    Context context = new Context();
    context.setLiftState(new ClosingState());
    context.open();
    context.close();
    context.run();
    context.stop();
  }
}
```

#### 优缺点

  **优点：**

* 将所有与某个状态有关的行为放到一个类中，并且可以方便地增加新的状态，只需要改变对象状态 即可改变对象的行为。 
* 允许状态转换逻辑与状态对象合成一体，而不是某一个巨大的条件语句块。

  **缺点：**

* 状态模式的使用必然会增加系统类和对象的个数。 
* 状态模式的结构与实现都较为复杂，如果使用不当将导致程序结构和代码的混乱。 
* 状态模式对"开闭原则"的支持并不太好。

#### 使用场景

  当一个对象的行为取决于它的状态，并且它必须在运行时根据状态改变它的行为时，就可以考虑使 用状态模式。 一个操作中含有庞大的分支结构，并且这些分支决定于对象的状态时。

#### 注意事项

  代码有很强的可读性。状态模式将每个状态的行为封装到对应的一个类中，方便维护。将容易产生问题的if-else语句删除了，如果把每个状态的行为都放到一 个类中，每次调用方法时都要判断当前是什么状态，不但会产出很多if-else语句， 而且容易出错，符合“开闭原则”。容易增删状态，会产生很多类。每个状态都要一个对应的类，当状态过多时会产生很多类，加大维 护难度 ，应用场景：当一个事件或者对象有很多种状态，状态之间会相互转换，对不同的状 态要求有不同的行为的时候，可以考虑使用状态模式。

### 策略模式

#### 简介

  策略模式（Strategy Pattern）中，定义算法族，分别封装起来，让他们之间可以 互相替换，此模式让算法的变化独立于使用算法的客户，这算法体现了几个设计原则，第一、把变化的代码从不变的代码中分离出来； 第二、针对接口编程而不是具体类（定义了策略接口）；第三、多用组合/聚合， 少用继承（客户通过组合方式使用策略）。

#### 结构

  策略模式的主要角色如下： 

* 抽象策略（Strategy）类：这是一个抽象角色，通常由一个接口或抽象类实现。此角色给出所有 的具体策略类所需的接口。
* 具体策略（Concrete Strategy）类：实现了抽象策略定义的接口，提供具体的算法实现或行为。 
* 环境（Context）类：持有一个策略类的引用，最终给客户端调用。

#### 例子

  一家百货公司在定年度的促销活动。针对不同的节日（春节、中秋节、圣诞节）推出不同的促销活动， 由促销员将促销活动展示给客户。

  定义百货公司所有促销活动的共同接口

```java
public interface Strategy {
	void show();
}
```

  定义具体策略角色（Concrete Strategy）：每个节日具体的促销活动。

```java
//为春节准备的促销活动A
public class StrategyA implements Strategy {
  public void show() {
  	System.out.println("买一送一");
  }
}

//为中秋准备的促销活动B
public class StrategyB implements Strategy {
  public void show() {
  	System.out.println("满200元减50元");
  }
}

//为圣诞准备的促销活动C
public class StrategyC implements Strategy {
  public void show() {
  	System.out.println("满1000元加一元换购任意200元以下商品");
  }
}
```

  定义环境角色（Context）：用于连接上下文，即把促销活动推销给客户，这里可以理解为销售员

```java
public class SalesMan {
  //持有抽象策略角色的引用
  private Strategy strategy;
  public SalesMan(Strategy strategy) {
  	this.strategy = strategy;
  }
  //向客户展示促销活动
  public void salesManShow(){
  	strategy.show();
  }
}
```

#### 优缺点

  **优点**

* 策略类之间可以自由切换 由于策略类都实现同一个接口，所以使它们之间可以自由切换。 
* 易于扩展 增加一个新的策略只需要添加一个具体的策略类即可，基本不需要改变原有的代码，符合“开闭原 则“ 
* 避免使用多重条件选择语句（if else），充分体现面向对象设计思想。

  **缺点：**

* 客户端必须知道所有的策略类，并自行决定使用哪一个策略类。
* 策略模式将造成产生很多策略类，可以通过使用享元模式在一定程度上减少对象的数量。

#### 使用场景

* 一个系统需要动态地在几种算法中选择一种时，可将每个算法封装到策略类中。 
* 一个类定义了多种行为，并且这些行为在这个类的操作中以多个条件语句的形式出现，可将每个条 件分支移入它们各自的策略类中以代替这些条件语句。 
* 系统中各算法彼此完全独立，且要求对客户隐藏具体算法的实现细节时。 
* 系统要求使用算法的客户不应该知道其操作的数据时，可使用策略模式来隐藏与算法相关的数据结 构。 
* 多个类只区别在表现行为不同，可以使用策略模式，在运行时动态选择具体要执行的行为。

#### 注意事项

  策略模式的关键是：分析项目中变化部分与不变部分，策略模式的核心思想是：多用组合/聚合 少用继承；用行为类组合，而不是行为的 继承。更有弹性，体现了“对修改关闭，对扩展开放”原则，客户端增加行为不用修改原有代码，只 要添加一种策略（或者行为）即可，避免了使用多重转移语句（if..else if..else）， 提供了可以替换继承关系的办法： 策略模式将算法封装在独立的Strategy类中使得 你可以独立于其Context改变它，使它易于切换、易于理解、易于扩展 ，需要注意的是：每添加一个策略就要增加一个类，当策略过多是会导致类数目庞大。

### 职责链模式

#### 简介

  职责链模式（Chain of Responsibility Pattern）,  又叫 责任链模式，为请求创建了一个接收者 对象的链(简单示意图)。这种模式对请求的 发送者和接收者进行解耦。 职责链模式通常每个接收者都包含对另一个接 收者的引用。如果一个对象不能处理该请求， 那么它会把相同的请求传给下一个接收者，依此类推。 这种类型的设计模式属于行为型模式。

#### 结构

  职责链模式主要包含以下角色: 

* 抽象处理者（Handler）角色：定义一个处理请求的接口，包含抽象处理方法和一个后继连接。 
* 具体处理者（Concrete Handler）角色：实现抽象处理者的处理方法，判断能否处理本次请 求，如果可以处理请求则处理，否则将该请求转给它的后继者。 
* 客户类（Client）角色：创建处理链，并向链头的具体处理者对象提交请求，它不关心处理细节 和请求的传递过程。

#### 例子

  现需要开发一个请假流程控制系统。请假一天以下的假只需要小组长同意即可；请假1天到3天的假还需 要部门经理同意；请求3天到7天还需要总经理同意才行。

```java
//请假条
public class LeaveRequest {
  private String name;//姓名
  private int num;//请假天数
  private String content;//请假内容
  public LeaveRequest(String name, int num, String content) {
    this.name = name;
    this.num = num;
    this.content = content;
  }
  public String getName() {
  	return name;
  }
  public int getNum() {
  	return num;
  }
  public String getContent() {
  	return content;
  }
}

//处理者抽象类
public abstract class Handler {
  protected final static int NUM_ONE = 1;
  protected final static int NUM_THREE = 3;
  protected final static int NUM_SEVEN = 7;
  //该领导处理的请假天数区间
  private int numStart;	
  private int numEnd;
  //领导上面还有领导
  private Handler nextHandler;
  //设置请假天数范围 上不封顶
  public Handler(int numStart) {
  	this.numStart = numStart;
  }
  //设置请假天数范围
  public Handler(int numStart, int numEnd) {
    this.numStart = numStart;
    this.numEnd = numEnd;
  }
  //设置上级领导
  public void setNextHandler(Handler nextHandler){
  	this.nextHandler = nextHandler;
  }
  //提交请假条
  public final void submit(LeaveRequest leave){
    if(0 == this.numStart){
      return;
    }
    //如果请假天数达到该领导者的处理要求
    if(leave.getNum() >= this.numStart){
      this.handleLeave(leave);
    	//如果还有上级 并且请假天数超过了当前领导的处理范围
      if(null != this.nextHandler && leave.getNum() > numEnd){
        this.nextHandler.submit(leave);//继续提交
      } else {
        System.out.println("流程结束");
      }
  	}
  }
  //各级领导处理请假条方法
  protected abstract void handleLeave(LeaveRequest leave);
}
//小组长
public class GroupLeader extends Handler {
  public GroupLeader() {
  //小组长处理1-3天的请假
  super(Handler.NUM_ONE, Handler.NUM_THREE);
  }
  @Override
  protected void handleLeave(LeaveRequest leave) {
    System.out.println(leave.getName() + "请假" + leave.getNum() +
    "天," + leave.getContent() + "。");
    System.out.println("小组长审批：同意。");
  }
}
//部门经理
public class Manager extends Handler {
  public Manager() {
    //部门经理处理3-7天的请假
    super(Handler.NUM_THREE, Handler.NUM_SEVEN);
  }
  @Override
  protected void handleLeave(LeaveRequest leave) {
    System.out.println(leave.getName() + "请假" + leave.getNum() +
    "天," + leave.getContent() + "。");
    System.out.println("部门经理审批：同意。");
  }
}
//总经理
public class GeneralManager extends Handler {
  public GeneralManager() {
    //部门经理处理7天以上的请假
    super(Handler.NUM_SEVEN);
  }
	@Override
  protected void handleLeave(LeaveRequest leave) {
    System.out.println(leave.getName() + "请假" + leave.getNum() +
    "天," + leave.getContent() + "。");
    System.out.println("总经理审批：同意。");
  }
}
//测试类
public class Client {
  public static void main(String[] args) {
    //请假条来一张
    LeaveRequest leave = new LeaveRequest("小花",5,"身体不适");
    //各位领导
    GroupLeader groupLeader = new GroupLeader();
    Manager manager = new Manager();
    GeneralManager generalManager = new GeneralManager();
    groupLeader.setNextHandler(manager);//小组长的领导是部门经理
    manager.setNextHandler(generalManager);//部门经理的领导是总经理
    //之所以在这里设置上级领导，是因为可以根据实际需求来更改设置，如果实战中上级领
    导人都是固定的，则可以移到领导实现类中。
    //提交申请
    groupLeader.submit(leave);
  }
}
```

#### 优缺点

  **优点：**

* 降低了对象之间的耦合度 

  该模式降低了请求发送者和接收者的耦合度。 

* 增强了系统的可扩展性 

  可以根据需要增加新的请求处理类，满足开闭原则。 

* 增强了给对象指派职责的灵活性 

  当工作流程发生变化，可以动态地改变链内的成员或者修改它们的次序，也可动态地新增或者删除 责任。 

* 责任链简化了对象之间的连接 

  一个对象只需保持一个指向其后继者的引用，不需保持其他所有处理者的引用，这避免了使用众多 的 if 或者 if···else 语句。 

* 责任分担

  每个类只需要处理自己该处理的工作，不能处理的传递给下一个对象完成，明确各类的责任范围， 符合类的单一职责原则。

  **缺点：**

* 不能保证每个请求一定被处理。由于一个请求没有明确的接收者，所以不能保证它一定会被处理， 该请求可能一直传到链的末端都得不到处理。
* 对比较长的职责链，请求的处理可能涉及多个处理对象，系统性能将受到一定影响。 
* 职责链建立的合理性要靠客户端来保证，增加了客户端的复杂性，可能会由于职责链的错误设置而 导致系统出错，如可能会造成循环调用。

#### 注意事项

   将请求和处理分开，实现解耦，提高系统的灵活性，简化了对象，使对象不需要知道链的结构，性能会受到影响，特别是在链比较长的时候，因此需控制链中最大节点数量，一般 通过在Handler中设置一个最大节点数量，在setNext()方法中判断是否已经超过阀值， 超过则不允许该链建立，避免出现超长链无意识地破坏系统性能，调试不方便。采用了类似递归的方式，调试时逻辑可能比较复杂，最佳应用场景：有多个对象可以处理同一个请求时，比如：多级请求、请假/加薪 等审批流程、Java Web中Tomcat对Encoding的处理、拦截器。



# JavaScript设计模式

### 单例模式















  



  









