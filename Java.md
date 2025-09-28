# Java

##### 1. 关键字

定义数据类型关键字

class、interface、enum、byte、short、int、long、float、double、char、boolean、void

定义流程

if、else、switch、case、default、while、do、for、break、continue、return

定义访问权限

private、protected、public

定义类、函数、变量修饰符的关键字

abstract、final、static、synchronized

定义类与类之间的关系

extends、implements

定义实例、引用实例、判断实例

new、this、super、instanceof

处理异常关键字

try、catch、finally、throw、throws

用于包的关键字

package、import

其他修饰符

native、strictfp、transient、volatile、assert

数据类型值的关键字

true、false、null



##### 2. 标识符

​	java对各种变量、方法、类命名时所使用的的字符序列（就是起名字）。



​	**命名规范**

包名: 多个单词组成，都为小写。xxxyyyzzz

类名、接口名: 多单词组成，所有单词首字母大写。XxxYyyZzz

变量名、方法名：多单词组成，第一个单词首字母小写，其余单词首字母大写。xxxYyyZzz

常量名：多单词组成，所有字母大写，并以_连接。 XXX_YYY_ZZZ



### 	1. 基本数据类型

#### 	1.1 变量

​		是指内存中一个存储区域，该区域的数据可以在同一类型中变换。在java中，变量是最基本的存储单元，包含变量类型、变量名、存储值。在js中的变量没有变量类型。

> 定义变量格式： 数据类型  变量名 = 变量值



#### 	1.2 整数数据类型

​	java的整数类型的数据有固定表述范围和长度，不受具有OS的影响，以保证java程序的可移植性。

##### 	1.1 byte

​	byte，占用空间1字节(1字节=8bit位)，范围 -128 ~ 127

##### 	1.2 short

​	short，占用空间2字节，范围 -2^15^ ~ 2^15^-1

##### 	1.3 int

​	int，占用空间4字节，范围 -2^31^ ~ 2^31^-1(大约21亿左右)，一般开发中经常使用int

##### 	1.4 long

​	long，占用空间8字节，范围 -2^63^ ~ 2^63^-1，使用long时，需要小写 “l” 或大写 “L”结尾。

​	**所有类型数据超过其范围，编译就不通过。**



#### 	1.3 浮点型数据类型

​	java浮点型数据具有固定的表述范围和长度，不受具体操作系统的影响。

​	浮点型数据有两种表达方式

	1. 十进制：如：1.1、5.12、.512(可以省略0)、512.512
	2. 科学记数法：如：1.1e1、5.12e2

##### 	1.1 float

​	float(单精度)，占用空间4字节，范围 -3.403E38 ~ 3.403E38，可以精确到尾数7位有效数，声明float的数据需要在后尾添加 小写“f” 或 大写 “F”

##### 	1.2 double

​	double(双精度)，占用空间8字节，范围 -1.798E308 ~ 1.798E308，精度是float两倍，一般开发使用double。

​	**java浮点型数据一般是double类型，所有声明float类型的需要在后尾添加 小写“f” 或 大写 “F”，“e” 或 “E” 代表科学记数法中的 * 10 (1.798E308 表示 1.798 * 10^308^) **



#### 	1.4 字符类型

​	java字符类型的数据使用的是Unicode编码，一个字符可以储存1个字母、1个汉字、或其他书面语的一个字符。

​	转义字符：

 	1. \b 退格符。2. \n 换行符。 3. \r 回车符。 4. \t制表符(按下tab)。 5. \\"双引号。 6. \\' 单引号。 7. \\\ 反斜线 

​	字符集：

​	通过\\uxxxx；进行转义，xxxx表示一个十六进制的整数。

##### 	1.1 char

​	char，占位空间2字节。

> char c1 = ‘a’ 或 char a2 = ‘张’

​	使用char只能赋值一个字符，超过一个字符编译会不通过。

> char c3 = ‘ab’ (报错，编译不通过)



#### 	1.5 Boolean类型

​	通过true或false表示判断。

​	

### 	2. 基本数据类型之间运算

#### 	1. 自动类型转换提升

​	当使用byte声明一个数与int声明的一个数相加时，至少需要int来接收

```java
class Number {
  public static void main(String[] args) {
    byte b1 = 11;
    int i1 = 12;
    // byte b2 = b1 + i1; 这里使用byte接收，编译会不通过
    int i2 = b1 + i1;
  }
}
```

​	可以使用float接收，float接收时会自动补小数点。如上方代码 i2输出23，如果是float则是23.0。

​	当容量小的数据类型与容量大的数据类型做运算时，接收的运算结果的数据类型为容量大的，或更大。但byte、char、short之间（包括byte与byte、short与short、char与char之间）做运算时，都使用int或比int大数据类型的接收。

> byte 、char、short --> int ---> long --> float --> double

#### 	2. 强制类型转换

	1. 需要强转符： **(转换的数据类型)**
	2. 可以会导致精度丢失

```java
class MyNumber {
  public static void main(String[] args) {
    int i1 = 122;
    // short s1 = i1; 编译不通过
    short s1 = (short)i1;
  }
}
```



#### 	3. 编码情况

​	整型常量默认是int型，所有long 定义的变量后的值不加“L”，默认是int型转换为long。但这个值超过int型最大取值范围，会编译不通过，所有一般都加“L“

​	浮点型常量默认是double型，所有float需要加“F”



### 	3. 引用数据类型

#### 	1. String

​	通过String关键字声明，赋值时使用双引号赋值。

```java
class myString {
  public static void main(String[] args) {
    String s1 = "hello java";
    System.out.println(s1);
  }
}
```



### 	4. 运算符

#### 	1. 算数运算符

| 运算符 |         运算         |    范例    |   结果   |
| :----: | :------------------: | :--------: | :------: |
|   +    |         正号         |     +3     |    3     |
|   -    |         负号         |  b=4；-b   |    -4    |
|   +    |          加          |   1 + 2    |    3     |
|   -    |          减          |   1 - 2    |    -1    |
|   *    |          乘          |   5 * 6    |    30    |
|   /    |          除          |   30 / 5   |    6     |
|   %    |         取模         |   7 % 5    |    2     |
|  a++   | 自增，先取值，后自增 | a=2；b=a++ | a=3；b=2 |
|  ++a   | 自增，先自增，后取值 | a=2；b=++a | a=3；b=3 |
|  a--   | 自减，先取值，后自减 | a=2；b=a-- | a=1；b=2 |
|  --a   | 自减，先自减，后取值 | a=2；b=--a | a=1；b=1 |

​		如果整数运算出现小数，则会将小数取整，后面的小数都不要。

```java
class computeNum {
  public static void main(String[] args) {
    int num1 = 12;
    int num2 = 5;
    double result = num1 / num2;// 结果为2.0
  }
}
```

​		上述代码，num1与num2是int类型的值，进行除法运算时，其结果会是int类型的数据，再赋值给result，并强制转换，结果是2.0。

​		如何保留小数？在进行运算时，将num1或num2转换为float型数据或double型数据。

​		取余数的结果的正负与被取余的正负有关。

```java
class computeNum {
  public static void main (String[] args) {
    int m1 = 12;
    int n1 = -5;
    
    int m2 = -12;
    int n2 = -5;
    
    int m3 = -12;
    int n3 = 5;
    
    System.out.println(m1 % n1); // 2
    System.out.println(m2 % n2); // -2
    System.out.println(m3 % n3); // -2
  }
}
```

​	

#### 	2. 赋值运算符

| 符号 |  运算  |   结果    |
| :--: | :----: | :-------: |
|  =   | a = b  |   a = b   |
|  +=  | a += b | a = a+ b  |
|  -=  | a -= b | a = a - b |
|  *=  | a *= b | a = a * b |
|  /=  | a /= b | a = a / b |
|  %=  | a %= b | a = a % b |

​		虽然 a += 2可以看成是a = a + 2；但还是有区别的。

​		如果 short a = 10；a = a + 2；报错，因为2是int类型的。但a += 2就可以运算。



#### 	3. 比较运算符

|   运算符   |          运算          |           范例            | 结果  |
| :--------: | :--------------------: | :-----------------------: | :---: |
|     ==     |          相等          |          4 == 3           | false |
|     !=     |         不相等         |          4 != 3           | true  |
|     <      |          小于          |           4 < 3           | false |
|     >      |          大于          |           4 > 3           | true  |
|     <=     |        小于等于        |          4 <= 3           | false |
|     >=     |        大于等于        |          4 >= 3           | true  |
| instanceof | 检查是否是某个类的实例 | “Hello” instanceof String | true  |



#### 	4. 逻辑运算符

​		& 与，&& 短路与，| 或，|| 短路或，！非，^ 逻辑异或

|   a   |   b   | a & b | a && b | a \| b | a \|\| b |  !a   | a ^ b |
| :---: | :---: | :---: | :----: | :----: | :------: | :---: | :---: |
| true  | true  | true  |  true  |  true  |   true   | false | false |
| true  | false | false | false  |  true  |   true   | false | true  |
| false | true  | false | false  |  true  |   true   | true  | true  |
| false | false | false | false  | false  |  false   | true  | false |

​		当a = false时，&&后面的代码不执行；当 a = true时， || 后面的代码不执行。

​		^ 逻辑异或符，当 a 与 b 一个为true， 一个为false时，结果为true。



#### 	5. 位运算符

| 运算符 |    运算    |              示例               |
| :----: | :--------: | :-----------------------------: |
|   <<   |    左移    | 3 << 2 = 12    3 \* 2 \* 2 = 12 |
|   >>   |    右移    |     3 >> 1 = 1   3 / 2 = 1      |
|  >>>   | 无符号右移 |     3 >>> 1 = 1   3 / 2 = 1     |
|   &    |   与运算   |            6 & 3 = 2            |
|   \|   |   或运算   |           6 \| 3 = 7            |
|   ^    |  异或运算  |            6 ^ 3 = 5            |
|   ~    |  取反运算  |             ~6 = -7             |

​		位运算符通过2进制进行运算。当 &、|、剩余其他的运算符左右两边都是相同类型的数据才会编译成功，如果一个是true、一个是10，则报错。

​		3 << 2；3 转换为2进制为11；>> 2是将 11 向左移动两位，也就是1100；1100再转换为10进制，值为12。

更简单的算法，向左移动几位，就乘2的几次方。如 5 << 3 => 5 * 2 ^3^ ； 5 << 5 => 5 * 2^5^。在一定范围内都是向左移动n位，乘以2的n次方。运算高效。

​		同理在一定范围内，右移n位，则除以2的n次方。最高位用原来的补。

​		>>>无符号右移，由于右移最高位空出，无论最高位之前是0，还是1，都用0补。

​		& ，通过2进制比较，当都为&两边都为1时，则返回1，否则返回0。如 6 & 3,6转换为2进制110，3转换为2进制11。110与011进行比较，生成010，转换为十进制为2。

​		|，与&相同，只有两边都为0时，才返回0，否则返回1。如 6 | 3，也就拿110与011进行比较，生成111，转换为十进制7。

​		^，只有两边的值都不同时才返回1，否则返回0，如6 ^ 3，拿110与011对比，生成101，转换为十进制为5。

​		~，通过2进制的补码进行取反。



#### 				6. 三元运算符

​		判断 ？表达式1 ：表达式2；

​		当判断内容为true时，执行表达式1，否则执行表达式2。



### 	5. 分支语句

#### 		1. if

​		用于控制分支流程，当条件表达式为true时，执行代码块。

```java
/* 
	if(条件表达式) {
		代码块
	}
*/
int num = 1;
if (num == 1) {
  System.out.println("if语句被执行");
}
```

​		当代码块只有一条语句时，{}可以省略。

#### 		2. if-else

​		用于控制分支流程，实现二选一的情况。当条件表达式为true时，执行代码块1，为false时，执行代码块2。

```java
/*
	if(条件表达式) {
		代码块1
	} else {
		代码块2
	}
*/
	class IfTest {
		public static void main(String[] args) {
      int num = 1;
      if (num == 1) {
        System.out.println("代码块1被执行");
      } else {
        System.out.println("代码块2被执行");
      }
    }
  }
```

​		如果代码块只有一条语句，可以不加{}。

#### 		3. if-else if-else

​		用于控制分支流程，实现多选一的情况。当条件表达式1为true时，执行代码块1，当条件表达式2为true时，执行代码块2， 什么条件表达式都不为true时，则执行else中的代码块。

```java
/*
	if(条件表达式1) {
		代码块1;
	} else if (条件表示2) {
		代码块2;
		...
	} else if (条件表达式n) {
		代码块n;
	} else {
		else中代码块;
	}
*/
class IfTest {
  public static void main(String[] args) {
    int num = 1;
    if (num == 0) {
      System.out.println("代码块1被执行");
    } else if (num == 1) {
      System.out.println("代码块1被执行");
    } else {
      System.out.println("else代码块被执行");
    }
  }
}

```

​		如果代码块只有一条语句，可以不加{}。

#### 		4.  switch-case

​		用于条件分支语句，当传入的值满足条件时执行代码块。当都不满足时，执行默认代码块。传入的值只能是byte、short、char、int、枚举类型的值、String。

```java
/*
	switch(传入的值) {
		case 条件1:
			代码块1;
			break;
		case 条件2:
			代码块2;
			break;
		default:
			默认代码块;
			break；
	}
*/
class SwitchcaseTset {
    public static void main(String[] args) {
      int num = 1;
      	switch(num) {
        case 1:
         	System.out.println("代码块1被执行");
          break;
        case 2:
          System.out.println("代码块2被执行");
          break;
        default:
          System.out.println("默认代码块被执行");
      }
    }
}
```

​		break是一个关键字，可以加，可以不加。不加break关键字时，只要某个代码块执行时，后续的代码块也会被执行，直到遇到break或整个代码执行结束。

```java
class SwitchcaseTset {
    public static void main(String[] args) {
      int num = 1;
      	switch(num) {
        case 1:
         	System.out.println("代码块1被执行");
        case 2:
          System.out.println("代码块2被执行");
        case 3:
          System.out.println("代码块3被执行");
          break;
        default:
          System.out.println("默认代码块被执行");
      }
    }
}
```

​		控制台输出  "代码块1被执行" 、"代码块2被执行"、"代码块3被执行"



### 	6. 循环语句

#### 		1. for 循环

​		循环执行一定量的代码块，循环语句一定得用结束条件，否则就是死循环。循环语句一般包含4个初始值、条件判断、迭代语句、代码块。

```java
/*
	for(初始值;条件判断;迭代语句) {
		代码块
	}
*/

class ForTest {
	public static void main(String[] args) {
    for(int num = 1; num <= 10; num++) {
      System.out.println(num);
    }
  }
}
```

​		执行顺序  初始值-->条件判断-->代码块-->迭代语句-->条件判断-->代码块-->迭代语句-->条件判断(不满足)-->结束。

#### 		2. while

​		用于循环执行代码。

```java
/*
	初始值;
	while(条件判断) {
		代码块;
		迭代语句;
	}
*/
class WhileTest {
	public static void main(String[] args) {
    int i = 0;
    while(i <= 10) {
      System.out.println(i);
      i++;
    }
  }
}
```

​		执行顺序  初始值-->条件判断-->代码块-->迭代语句-->条件判断-->代码块-->迭代语句-->条件判断(不满足)-->结束。

#### 		3. do-while

​		用于循环执行代码，与while的区别是do-while不管如何都会默认执行一次。

```java
/*
	初始值;
	do {
    代码块;
		迭代语句;
	}
	while(条件判断);
*/
class DoWhileTest {
	public static void main(String[] args) {
    int i = 0;
   	do {
      System.out.println(i);
      i++;
		} while (i <= 10);
  }
}
```

​		执行顺序：初始值-->代码块-->迭代语句-->条件判断-->代码块-->迭代语句-->条件判断(不满足)-->结束。执行结果与while没有区别，只是执行顺序的区别(也就是不管怎么样都会执行一次)。

#### 		4. 嵌套循环

​		简单说就是在循环语句中在嵌套循环语句。可以实现多层嵌套，不仅只有for循环。

```java
/*
	for (初始值; 条件判断; 迭代语句) {
		for (初始值; 条件判断; 迭代语句){
			代码;
		}
	}
*/
class NestTset {
  public static void main(String[] args) {
    for(int i = 0; i <= 4; i++) {
      for(int j = 0;  j <= 4; j++) {
        System.out.print('*');
      }
      System.out.println();
    }
  }
}
```

#### 		5. break、continue

​		两个都是关键字，break用于跳过整个循环，continue用于跳过单次循环。break、continue在嵌套循环中只会跳过使用到break、continue的循环语句。

#### 		6. 循环标签

```java
class NestTset {
  public static void main(String[] args) {
    top:for(int i = 0; i <= 4; i++) {
      for(int j = 0;  j <= 4; j++) {
        System.out.print('*');
        if (i == 2) {
          break top;
        }
      }
      System.out.println();
    }
  }
}
```

​		当使用循环标签时，可以使用break跳过标签所指定的循环体。



### 7. 数组





### 8. 类与对象

#### 1. 类的基本成员

##### 1.1 属性、方法

​		属性：对应类中的成员变量、方法：对应类中的方法。

​		属性其他称呼：成员变量、field、域、字段。

​		方法其他称呼：成员方法、函数。

##### 1.2 类的使用

  1.   创建类、设计类的成员

  2.   创建类的实例

  3.   通过“对象.属性” 和 “对象.方法” 调用对象的结构

       

       创建类的实例，通过new方法创建。

```java
class Person {}

class PersonTest {
  public static void main(String[] args) {
    Person p = new Person()
  }
}
```

​		上面代码创建了Person的实例。



#### 2. 内存解析

##### 1. 栈(stack)

​		指虚拟机栈，用于存放局部变量

##### 2. 堆(heap)

​		存放对象实例

##### 3. 方法区(Method Area)

​		用于存放类信息、常量、静态变量、即时编译器编译后的代码等数据



#### 3. 类中变量与局部变量

##### 1.相同点

	1. 定义变量格式：数据类型 变量名 = 变量值。
	2. 先声明、后使用。
	3. 都有对应的作用域。

##### 2.不同点

 	1. 属性定义在类的一对{}中，局部变量声明在方法内、方法形参、代码块内、构造器形构造器内部变量。
 	2. 属性拥有权限修饰符：private(私有)、缺省、protected(保护)、public(公共)。
 	3. 属性初始化值与相同类型数组初始化值相同，0、0.0、‘\u0000’、false、null。局部变量没有默认初始化值，一定要显示赋值。
 	4. 内存加载位置不同，属性加载到堆空间、局部变量加载到栈空间



#### 4. 类中方法的创建

##### 1. 创建方法

​		创建方法时，可以接受参数，但必须指定类型，可以返回值，但必须指定返回值类型。

```java
class Person {
  public void eat() {}
  public void sleep(int hour) {}
  public String getName() {  return "xxxx" }
  public String getNation(String nation) { return "xxxxx" }
}
```

​		参数可以传递多个不同类型参数。

​		方法的权限修饰符：private、缺省、protected、public

##### 2. return关键字

返回数据或结束当前方法



#### 5. 方法重载

##### 1.定义

​		在同一个类中允许存在一个以上的同名方法，只要它们的参数个数或参数类型不同。

```java
class Person {
  public void eat() {}
  public void eat(String name) {}
  public void eat(String name, int hour) {}
  // 下面代码与上面的都不算是重载
  public String eat(String name) {}
  public String eat(String n) {}
}
```

​		如上面代码，同名但参数的个数、参数的类型不同都是可以的。

##### 2. 可变个数形参

​		允许定义可以和多个实参相匹配的形参。通过...变量名使用。

```java
class Person {
  public void eat(String ...names) {}
}
```

​		调用该方法时，不管参数个数是多少个都可以调用该方法，参数个数0 ~ 无穷。如果有显示定义参数个数为一个时，会先调用该方法，可变形参的方法就不会被调用。

```java
class Person {
  // 当参数为一个时，优先考虑第一个
  public void eat(String name) {}
  public void eat(String ...names) {}
}
```

​		可变形参个数的变量相当于一个数组，下面两个方法不能同时存在。

```java
class Person {
  public void eat(String[] names) {}
  public void eat(String ...names) {}
}
```

​		可变个数形参的个数最多只能声明一个，且只能放置在末尾。



#### 6. 方法参数值传递

​		形参传递的是基本数据类型时，传递的是值，如果是引用数据类型时，传递的是地址值。



#### 7. 封装性

​		将类的属性进行私有化（private），同时提供公共的方法来进行获取和设置。

​		java四种权限从小到大排：private、缺省、protected、public。

##### 1. 4种修饰符

|  修饰符   | 类内部 | 同一个包 | 不同包的子类 | 同一个工程 |
| :-------: | :----: | :------: | :----------: | :--------: |
|  private  |  yes   |          |              |            |
|   缺省    |  yes   |   yes    |              |            |
| protected |  yes   |   yes    |     yes      |            |
|  public   |  yes   |   yes    |     yes      |    yes     |

​		对于class类，只能用默认(缺省) 或 public来修饰。



#### 8. 构造器

##### 1. 构造器(构造方法、constructor)使用

```java
class PersonTest {
  public static void main (String[] agrs) {
    Person p = new Person()
  }
}

class Person {
  
}
```

​		通过new + 构造器使用，用来创建对象。

​		如果没有显示定义构造器，系统默认添加构造器。

```java
class Person {
  String name;
  int age;
  // 构造器
  public Person () {
    
  }
}
```

##### 2. 多个构造器

​		java的类可以定义多个构造器，以形参不同来区分。

```java
class Person {
  String name;
  int age;
  // 构造器
  public Person () {
    
  }
  // 不同构造器
  public Person (String n) {
    name = n;
  }
  public Person (int i) {
    age = i;
  }
}

class PersonTest {
  public static void main (String[] agrs) {
    // 使用两种不同构造器
    Person p = new Person("Tom");
    Person p1 = new Person(18);
  }
}
```

​		有点像方法的重载，可见构造器作用一是创建对象，而是给属性附初始值。

​		当我们显示定义构造器时，系统默认空参的构造器不再默认添加。



#### 9. this关键字







