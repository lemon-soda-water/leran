# Dart和Flutter

## Dart

### 简介

  Dart 是一种针对客户端优化的语言，可在任何平台上开发快速的应用程序。其目标是为多平台开发提供最高效的编程语言，并为应用程序框架搭配了 [灵活的运行时执行平台](https://dart.cn/overview#platform)。

  通常来说，编程语言会包含一些 **技术壁垒**，即语言在设计中的抉择决定了其功能和优势。 Dart 的语言设计针对客户端开发，它优先考虑多平台 (Web，移动端和桌面端) 上的开发 (亚秒级的状态热重载) 和高质量生产环境体验。

   Dart 也是 [Flutter](https://flutter.cn/) 的基础。 Dart 作为 Flutter 应用程序的编程语言，为驱动应用运行提供了环境，同时 Dart 还支持许多核心的开发任务，例如格式化，分析和代码测试。

   Dart 语言是类型安全的；它使用静态类型检查来确保变量的值 **始终** 与变量的静态类型相匹配。这也叫健全类型。尽管类型是强制性的，但由于 Dart 支持类型推断，类型注释仍是可选的。 Dart 的类型系统也很灵活，允许结合使用 dynamic 类型与运行时检查，在测试开发期间，或是遇到需要特别指定为动态类型的代码时，这项特性很有帮助。

   Dart 内置了 [健全的空值安全](https://dart.cn/null-safety)，这意味着只有你声明值可以为空的情况下，值才可以为空；当 Dart 确定变量不可为空时，该变量 **永远** 不可为空。凭借健全的空值安全，Dart 可以通过静态代码分析在运行时保护你免受空值异常的影响。如果你在调试器中审查正在运行的代码，你会看到不可为空性仍在运行时被保留，所以是完全的空安全。

  以下代码示例展示了 Dart 语言的一些特性，包括库、异步调用、可空和不可空的类型、箭头语法、生成器、流 (stream) 和 getter。

```dart
import 'dart:math' show Random;

void main() async {
  print('Compute π using the Monte Carlo method.');
  await for (final estimate in computePi().take(100)) {
    print('π ≅ $estimate');
  }
}

/// Generates a stream of increasingly accurate estimates of π.
Stream<double> computePi({int batch = 100000}) async* {
  var total = 0; // Inferred to be of type int
  var count = 0;
  while (true) {
    final points = generateRandom().take(batch);
    final inside = points.where((p) => p.isInsideUnitCircle);

    total += batch;
    count += inside.length;
    final ratio = count / total;

    // Area of a circle is A = π⋅r², therefore π = A/r².
    // So, when given random points with x ∈ <0,1>,
    // y ∈ <0,1>, the ratio of those inside a unit circle
    // should approach π / 4. Therefore, the value of π
    // should be:
    yield ratio * 4;
  }
}

Iterable<Point> generateRandom([int? seed]) sync* {
  final random = Random(seed);
  while (true) {
    yield Point(random.nextDouble(), random.nextDouble());
  }
}

class Point {
  final double x;
  final double y;

  const Point(this.x, this.y);

  bool get isInsideUnitCircle => x * x + y * y <= 1;
}
```

### 变量

  Dart语言和JavaScript语言有很多相似的地方，在声明变量上，Dart语言使用var关键字声明变量

```dart
var name = 'Bob';
```

  变量会保存引用。`name` 变量包含一个值为 "Bob" 的 `String` 对象的引用。

  变量 `name` 的类型被推断为 `String`，但你可以通过指定类型来更改它。

  每个应用都有一个顶层的 `main()` 函数来作为运行入口，定义在`main()`函数中的变量可以直接修改，定义在全局的变量不能在全局作用域中被修改

  如：

```dart
var name = 'Bob';
// Error
name = 'Tom';
```

  上面修改变量会报错`Variables must be declared using the keywords 'const', 'final', 'var' or a type name.`（必须使用关键字 "const"、"final"、"var "或类型名称来声明变量。）。当添加var关键字时，又会报错，name变量已经被定义过了。

  想要修改name变量就不能在全局作用域中修改

```dart
// main.dart
var name = 'Bob';

void main() {
  name = 'Tom';
  print(name);
}
```

  运行`dart main.dart`命令会打印`Tom`。运行dart文件时，dart语言会找到这个文件的`mian()`函数，并直接运行。

#### var

  Dart语言使用var关键字声明变量并赋值

```dart
void main() {
  var name = 'Bob';
  print(name);
}
```

  变量会保存引用。`name` 变量包含一个值为 "Bob" 的 `String` 对象的引用。

  使用var关键字声明的变量，Dart语言会自动推断出该变量的类型，该变量只能被相同类型的值赋值。上面的`name` 变量保存String类型的值，那么修改name变量的值时，只能使用String类型的值。

```dart
void main() {
  var name = 'Bob';
  name = 'Tom';
    
  // Error：int 类型的值不能赋值给 String 类型的变量
  name = 18;
  print(name);
}
```

#### Object

  Dart语言还可以使用Object关键字声明变量，这个变量可以被不同类型的值赋值

```dart
void main() {
  Object str = "hello";
  str = 18;

  print(str);
}
```

#### dynamic

   Dart语言还可以使用dynamic关键字声明变量，这个变量可以被不同类型的值赋值

```dart
void main() {
  dynamic str = "hello";
  str = 18;

  print(str);
}
```

#### `dynamic`与`Object`不同

```dart
void main() {
  dynamic hello = "hello";
  Object world = "world";

  print(hello.length);
  // Error
  print(world.length);
}
```

  `Object`声明的变量只能使用`Object`定义的属性和方法。如上面代码中，world变量是字符串，字符串的变量都会有length属性，但是访问world变量的length属性会报错，这是因为world变量使用的是Object关键字声明的变量，Object类型的变量并没有length属性，所以报错。

  `dynamic`声明的变量，Dart语言不会在编译时期对其检查，只会在运行时期进行检查。如：

```dart
// main.dart
void main() {
  dynamic hello = "hello";
    
  print(hello.age);
}
```

  字符串并没有age属性，但是访问hello变量的age属性并不会报错，这是因为 `dynamic`声明的变量，Dart语言不会在编译时期对其检查，只会在运行时期进行检查。

  运行`dart main.dart`命令，上面代码报错`Class 'String' has no instance getter 'age'.`。

  如果你有学过`typescript`，可以理解为 `dynamic`声明的变量等于`let name: any;`。

#### 类型声明变量

  Dart语言中我们还可以使用`Type Variables`的方式声明变量

```dart
void main() {
  String name = 'Tom';
}
```

  使用`Type Variables`的方式声明的变量不能被其他类型更改，如上面代码中，name变量是string类型，但是不能被除了string类型和dynamic类型的变量赋值。

```dart
void main() {
  String name = 'Tom';
  dynamic str;
  int age;
  Object obj;

  name = str;

  // 下面方式 全部报错
  name = age;
  name = obj;
}
```

#### null安全

  Dart 语言要求以健全的空安全方式编写代码。

  空安全能够防止意外访问 `null` 的变量而导致的错误。这样的错误也被称为空解引用错误。访问一个求值为 `null` 的表达式的属性或调用方法时，会发生空解引用错误。但是对于 `toString()` 方法和 `hashCode` 属性，空安全会体现出例外情况。 Dart 编译器可以在空安全的基础上在编译期检测到这些潜在的错误。

  例如，假设你想要查找 `int` 变量 `i` 的绝对值。如果 `i` 是 `null` ，调用 `i.abs()` 会导致空解引用错误。在其他语言中，尝试这样做可能会导致运行时错误，但是 Dart 的编译器禁止这些操作。所以 Dart 应用程序不会引发运行时错误。

  当我们声明变量没有赋值时，默认的值为null。

```dart
void main() {
  int age;
}
```

  对于没有赋值的变量，在使用时会报错

```dart
void main() {
  int age;
    
  // Error未使用非空值进行初始化
  print(age);
}
```

  在使用前必须对其进行赋值。

```dart
void main() {
  int age;
    
  // Random().nextInt(10) 方法生成 [0, 10) 的随机整数
  if (Random().nextInt(10) > 5) {
    age = 18;
  } else {
    age = 19;
  }

  print(age);
}
```

  上面代码中，Dart语言可以推断出使用age变量之前进行了赋值，下面这个情况就不正确，因为age变量在使用前不一定会被赋值，所以会报错。

```dart
void main() {
  int age;
    
  // Random().nextInt(10) 方法生成 [0, 10) 的随机整数
  if (Random().nextInt(10) > 5) {
    age = 18;
  }

  // Error
  print(age);
}
```

  如果你想让一个变量使用的使用也可以为null，那么在声明变量的时候使用`Type? Variables`的方式声明变量

```dart
String? name
```

  如：

```dart
void main() {
  int? age;

  print(age);
}
```

  上面代码不会报错。

#### late关键字

  `late` 修饰符有两种用法：

- 声明一个非空变量，但不在声明时初始化。
- 延迟初始化一个变量。

```dart
// 报错：变量必须被初始化
String name;

void main() {
  String uname;
}
```

  声明全局变量时，必须进行初始化，除了使用`String? name`定义变量不会报错，还可以使用late关键字

```dart
late String name;

void main() {
  String uname;
}
```

  当一个 `late` 修饰的变量在声明时就指定了初始化方法，那么内容会在第一次使用变量时运行初始化。这种延迟初始化在以下情况很方便：

- （Dart 推断）可能不需要该变量，并且初始化它的开销很高。
- 你正在初始化一个实例变量，它的初始化方法需要调用 `this`。

```dart
int fn() {
  print("fn()被调用");
  return 10;
}

void main() {
  late int age = fn();
}
```

  上面代码中并没有输出上面内容，原因是 age 变量没有被使用，没有被使用就不会进行赋值操作，fn()函数也不会被调用。

```dart
int fn() {
  print("fn()被调用");
  return 10;
}

void main() {
  late int age = fn();

  print(age);
}
```

  当我们使用age这个变量的使用，fn()函数被运行。

### 常量

  常量的意思是不可以改变的值，如果你不打算更改一个变量，可以使用 `final` 或 `const` 修饰它，而不是使用 `var` 或作为类型附加。一个 final 变量只能设置一次，const 变量是编译时常量。（const 常量隐式包含了 final。）

> [实例变量](https://dart.cn/language/classes#instance-variables) 可以是 `final` 但不能是 `const`。
>
> ```dart
> class Point {
>   double? x; // Declare instance variable x, initially null.
>   double? y; // Declare y, initially null.
> }
> 
> void main() {
>   final point1 = new Point();
>     
>   // Error：常量只能使用常量赋值
>   const point2 = new Point();
> }
> ```

#### final

  下面是创建和设置 `final` 变量的示例：

```dart
final name = 'Bob'; // Without a type annotation
final String nickname = 'Bobby';
```

  `final`声明的变量会自动推断出变量的类型

  当我们修改  `final`声明的变量

```dart
// static analysis: failure
name = 'Alice'; // Error: a final variable can only be set once.
```

#### const

  请使用 `const` 修饰 **编译时常量** 的变量。如果 const 变量位于类级别，请将其标记为 `static const`（静态常量）。在声明变量的位置，将其值设置为编译时常量，比如数字、字符串、`const` 常量或在常量数字上进行的算术运算的结果：

```dart
const bar = 1000000; // Unit of pressure (dynes/cm2)
const double atm = 1.01325 * bar; // Standard atmosphere
```

  `const` 关键字不仅仅可用于声明常量，你还可以使用它来创建常量 **值(values)**，以及声明 **创建(create)** 常量值的构造函数。任何变量都可以拥有常量值。

```dart
var foo = const [];
final bar = const [];
const baz = []; // Equivalent to `const []` 。const baz = const [];
```

  上面代码中，定义的数组（list）集合不能添加值，如使用`foo.add(1); bar.add(1); baz.add(1);`都会报错，

  你可以省略以 `const` 声明中的值的 `const` 修饰，就像上面的 `baz` 一样。

  如果变量的值没有被 `final` 或者 `const` 修饰，即使它以前被 `const` 修饰，你也可以修改这个变量：

```dart
var foo = const [];
foo = [1, 2, 3]; // Was const []
```

  上面代码中，即使foo变量的初始值使用的是`const`修饰，也可以修改foo变量的值，因为foo变量并没有使用 `final` 或者 `const` 修饰。

#### final和const不同

  `const` 变量是一个编译时常量（编译时直接替换为常量值），`final`变量在第一次使用时被初始化。

  final和const定义的常量虽然都不能直接被更改，但是final可以修改内部值。

```dart
void main() {
  final bar = [];
  const baz = [];

  // 运行时不报错
  bar.add(1);
    
  // 运行时报错
  baz.add(1);
}
```

  上面代码中`bar`的值是`[1]`。如果你学过JavaScript的ES6语法，可以将Dart语言的`final`声明的变量理解为JavaScript语言ES6的`const`声明的变量。

  上面代码报错的原因是，const声明的常量在编译时就已经确定值（编译时直接替换为常量值）。而final声明的常量在第一次使用时被初始化。

  final保存对象时保存的是对象的引用地址值，所以只要地址值没有被修改，final变量就不会报错。

### 类型

  Dart语言支持的类型有：

- [Numbers](https://dart.cn/language/built-in-types#numbers) (`int`, `double`)
- [Strings](https://dart.cn/language/built-in-types#strings) (`String`)
- [Booleans](https://dart.cn/language/built-in-types#booleans) (`bool`)
- [Records](https://dart.cn/language/records) (`(value1, value2)`)
- [Lists](https://dart.cn/language/collections#lists) (`List`, also known as *arrays*)
- [Sets](https://dart.cn/language/collections#sets) (`Set`)
- [Maps](https://dart.cn/language/collections#maps) (`Map`)
- [Runes](https://dart.cn/language/built-in-types#runes-and-grapheme-clusters) (`Runes`; often replaced by the `characters` API)
- [Symbols](https://dart.cn/language/built-in-types#symbols) (`Symbol`)
- The value `null` (`Null`)

  其他一些类型在 Dart 语言中也有特殊作用：

- `Object`: The superclass of all Dart classes except `Null`.
- `Enum`: The superclass of all enums.
- `Future` and `Stream`: Used in [asynchrony support](https://dart.cn/language/async).
- `Iterable`: Used in [for-in loops](https://dart.cn/libraries/dart-core#iteration) and in synchronous [generator functions](https://dart.cn/language/functions#generators).
- `Never`: Indicates that an expression can never successfully finish evaluating. Most often used for functions that always throw an exception.
- `dynamic`: Indicates that you want to disable static checking. Usually you should use `Object` or `Object?` instead.
- `void`: Indicates that a value is never used. Often used as a return type.

#### Numbers

​    int 和 double 都是 num 的子类型。 num 类型包括 +、-、/ 和 * 等基本运算符，您还可以在其中找到abs()、ceil() 和floor() 等方法。 （按位运算符，例如 >>，在 int 类中定义。）如果 num 及其子类型没有您要查找的内容，则 dart:math 库可能有。

##### num

  int 和 double 都是 num 的子类型，你可以将变量声明为 num。如果这样做，变量可以同时具有整数和双精度值。

```dart
num x = 1; // x can have both int and double values
x += 2.5;
```

  上面代码中 x 可以同时具有 int 和 double 值

##### int

  整数值不大于 64 位，具体取决于平台。在本地平台上，数值范围为 -2^63^ 至 2^63^ - 1。在网络上，整数值以 JavaScript 数（64 位浮点数值，不含小数部分）表示，数值范围为 -2^53^ 至 2^53^ - 1。

  因为JavaScript保存数值使用的是64位浮点数保存，整数最大值为 -2^53^。

```dart
void main() {
  int age = 18;
  
  // 16进制
  var hex = 0xDEADBEEF;
}
```

  将字符串转换为 int 类型的数值

```dart
void main() {
  var one = int.parse('1');
  assert(one != 1);
}
```

  将int类型的值转换为字符串

```dart
void main() {
  // int -> String
  String oneAsString = 1.toString();
  assert(oneAsString == '1');
}
```

##### double

  double保存的是IEEE 754 标准规定的 64 位（双精度）浮点数。

```dart
void main() {
  double age = 18.0;
  var exponents = 1.42e5;
}
```

  必要时 double 会转换 int 值 为 double 值

```dart
double z = 1; // Equivalent to double z = 1.0.
```

  将字符串转换为double类型的值

```dart
void main() {
  var onePointOne = double.parse('1.1');
  assert(onePointOne == 1.1);
}
```

  将double类型的值转换为字符串

```dart
void main() {
  // double -> String
  String piAsString = 3.14159.toStringAsFixed(2);
  assert(piAsString == '3.14');
}
```

  `toStringAsFixed()`方法会根据参数转换为字符串时保留几位小数。

#### String

  一个 Dart 字符串（String 对象）包含一个 UTF-16 代码单元序列。您可以使用单引号或双引号来创建字符串：

```dart
var s1 = 'Single quotes work well for string literals.';
var s2 = "Double quotes work just as well.";
var s3 = 'It\'s easy to escape the string delimiter.';
var s4 = "It's even easier to use the other delimiter.";
```

  在字符串中可以使用`$变量`的方式将表达式的值放入字符串中。

```dart
void main() {
  var name = "Tom";
  var age = 18;

  // I\'m 这里使用了转义符号，如果不想要转义就将最外面的单引号字符串改为双引号字符串
  // "my name is $name, I'm $age years old."
  var str = 'my name is $name, I\'m $age years old.';

  // my name is Tom, I'm 18 years old.
  print(str);
}
```

  对于`$变量`的方式，如果获取的值不是字符串，那么Dart语言就会调用该变量的`toString()`方法将其转换为字符串。

  我们还可以使用`+`将字符串进行拼接

```dart
void main() {
  var template = "my name is ";
  var name = "Tom";

  var str = template + name;

  // my name is Tom
  print(str);
}
```

  对于多行字符串在以前的方法是使用`+`和`\n`配合使用，现在可以使用带单引号或双引号的三引号。

```dart
void main() {
  var title = "title";
  var template = "<div>\n" + "  <span>" + title + "</span>\n" + "</div>";

/**
 *  <div>
 *    <span>title</span>
 *  </div>
 */
  print(template);
}
```

  现在的做法，三个单引号

```dart
void main() {
  var title = "title";
  var template = '''
<div>
  <span>title</span>
</div>''';

/**
 *  <div>
      <span>title</span>
    </div>
 */
  print(template);
}
```

  三个双引号

```dart
void main() {
  var title = "title";
  var template = """
<div>
  <span>title</span>
</div>""";

/**
 *  <div>
      <span>title</span>
    </div>
 */
  print(template);
}
```

  在字符串中使用一些转义字符

```dart
void main() {
  var template = 'In a raw string, not even \n gets special treatment.';

/**
 * In a raw string, not even 
 *  gets special treatment.
 */
  print(template);
}

```

  Dart语言按照我们的设想将`\n`转义为换行符，但是如果我们想输出原来的句子呢？在一些其他编程语言中很老的办法是将`\n`换行符再进行一次转义

```dart
void main() {
  var template = 'In a raw string, not even \\n gets special treatment.';

  // In a raw string, not even \n gets special treatment.
  print(template);
}
```

  如果有很多的地方使用到了一些转义字符，如`\n、\t`，每次手动更改很麻烦，Dart语言提供了"raw" string。在字符串的前面添加一个`r`，字符串会按照格式原来的样子输出不会进行转义。

```dart
void main() {
  var template = r'In a raw string, not even \n gets special treatment.';

  // In a raw string, not even \n gets special treatment.
  print(template);
}
```

  使用const声明的字面字符串是编译时常量，只要任何插值表达式是求值为空或数值、字符串或布尔值的编译时常量即可

```dart
class Point {
  double? x; // Declare instance variable x, initially null.
  double? y; // Declare y, initially null.
}

void main() {
  const aConstNum = 0;
  const aConstBool = true;
  const aConstString = 'a constant string';
  var point = new Point();

  var validConstString = '$aConstNum $aConstBool $aConstString $point';
  // error
  const validConstString1 = '$aConstNum $aConstBool $aConstString $point';
    
  // 0 true a constant string Instance of 'Point'
  print(validConstString);
}
```

​    使用const声明的字面字符串，对于`$变量`的插值表达式，必须是"bool"、"num"、"String "或 "null "类型的常量值。

  我们将`aConstBool`变量修改为var声明的变量，validConstString1也会报错

```dart
void main() {
  const aConstNum = 0;
  // 修改为 var 声明的变量
  var aConstBool = true;
  const aConstString = 'a constant string';

  var point = new Point();

  // Error：In constant expressions, operands of this operator must be of type 'bool', 'num', 'String' or 'null'
  const validConstString = '$aConstNum $aConstBool $aConstString';
  print(validConstString);
}
```

#### boolean

  为了表示布尔值，Dart 提供了一种名为 bool 的类型。只有两个对象具有 bool 类型：布尔字面量 true 和 false，它们都是编译时常量。

  Dart 的类型安全意味着不能使用 `if (nonbooleanValue)` 或 `assert (nonbooleanValue)` 这样的代码。取而代之的是明确检查值，就像下面这样：

```dart
void main() {
  // Check for an empty string.
  var fullName = '';
  assert(fullName.isEmpty);

// Check for zero.
  var hitPoints = 0;
  assert(hitPoints == 0);

// Check for null.
  var unicorn = null;
  assert(unicorn == null);

// Check for NaN.
  var iMeantToDoThis = 0 / 0;
  assert(iMeantToDoThis.isNaN);
}
```

#### Runes and grapheme clusters（字符集）

  在 Dart 中，Runes 提供了字符串的 Unicode 代码点。您可以使用 [characters package](https://pub-web.flutter-io.cn/packages/characters) 来查看或操作用户感知的字符，也称为 Unicode（扩展）词组。

  Unicode 为世界上所有书写系统中使用的每个字母、数字和符号定义了唯一的数值。由于 Dart 字符串是 UTF-16 代码单元的序列，因此在字符串中表达 Unicode 代码点需要特殊的语法。表达 Unicode 代码点的通常方法是 \uXXXX，其中 XXXX 是 4 位十六进制值。例如，心形字符（♥）就是 \u2665。要指定多于或少于 4 位十六进制数，请将数值置于大括号中。例如，大笑表情符号 (😆) 是 \u{1f606}。

  如果需要读取或写入单个 Unicode 字符，请使用 [characters package](https://pub-web.flutter-io.cn/packages/characters) 为 String 定义的字符获取器。返回的 Characters 对象是字符串的字符串簇序列。下面是一个使用字符 API 的示例：

```dart
import 'package:characters/characters.dart';

void main() {
  var hi = 'Hi 🇩🇰';
  print(hi);
  print('The end of the string: ${hi.substring(hi.length - 1)}');
  print('The last character: ${hi.characters.last}');
}
```

#### Symbol

  Symbol对象代表 Dart 程序中声明的运算符或变量。您可能永远都不需要使用Symbol，但是它们对于通过名称来标识引用的接口非常重要，因为缩写改变标识符的名字但不改变标识符的 symbols。

  要获取一个标识符的 symbol，使用 symbol 字面量，语法是 **#** 后面跟上标识符：

```dart
void main() {
  Symbol s = #hello;
    
  // Symbol("hello")
  print(s);
}
```

  Symbol字面量是编译时常量。

### Metadata（注解）

  使用 metadata 提供代码附加信息。metadata 注释以字符 @ 开头，后面是对编译时常量的引用（如 deprecated ）或对常量构造函数的调用。

  所有 Dart 代码都可以使用四种注解：@Deprecated、@deprecated、@override 和 @pragma。有关使用 @override 的示例，请参阅 [Extending a class](https://dart.cn/language/extend)。下面是使用 @Deprecated 注解的示例：

```dart
class Television {
  /// Use [turnOn] to turn the power on instead.
  @Deprecated('Use turnOn instead')
  void activate() {
    turnOn();
  }

  /// Turns the TV's power on.
  void turnOn() {...}
  // ···
}
```

  如果不想指定信息，可以使用 @deprecated。不过，我们建议您始终使用 @Deprecated 来指定信息。

  你可以定义自己的元数据注解。下面是一个定义 @Todo 注释的示例，它需要两个参数：

```dart
class Todo {
  final String who;
  final String what;

  const Todo(this.who, this.what);
}
```

  使用 @Todo 注解

```dart
@Todo('Dash', 'Implement this function')
void doSomething() {
  print('Do something');
}
```

  注解可以出现在library, class, typedef, type parameter, constructor, factory, function, field, parameter 或变量声明之前，也可以出现在导入或导出指令之前。

### 运算符

  Dart 支持下表所示的运算符。该表显示了 Dart 运算符的关联性和从高到低的运算符优先级，它们是 Dart 运算符关系的近似值。您可以将其中许多运算符作为类成员来实现。

| Description                                                  | Operator                                                     | Associativity |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------- |
| unary postfix                                                | *`expr`*`++`  *`expr`*`--`  `()`  `[]`  `?[]`  `.`  `?.`  `!` | None          |
| unary prefix                                                 | `-`*`expr`*  `!`*`expr`*  `~`*`expr`*  `++`*`expr`*  `--`*`expr`*   `await` *`expr`* | None          |
| multiplicative                                               | `*`  `/`  `%` `~/`                                           | Left          |
| additive                                                     | `+`  `-`                                                     | Left          |
| shift                                                        | `<<`  `>>`  `>>>`                                            | Left          |
| bitwise AND                                                  | `&`                                                          | Left          |
| bitwise XOR                                                  | `^`                                                          | Left          |
| bitwise OR                                                   | `|`                                                          | Left          |
| relational and type test                                     | `>=`  `>`  `<=`  `<`  `as`  `is`  `is!`                      | None          |
| equality                                                     | `==`  `!=`                                                   | None          |
| logical AND                                                  | `&&`                                                         | Left          |
| logical OR                                                   | `||`                                                         | Left          |
| if-null                                                      | `??`                                                         | Left          |
| conditional                                                  | *`expr1`*  `?`  *`expr2`*  `:`  *`expr3`*                    | Right         |
| cascade                                                      | `..`  `?..`                                                  | Left          |
| assignment                                                   | `=`  `*=`  `/=`  `+=`  `-=`  `&=`  `^=`  *etc.*              | Right         |
| spread ([See note](https://dart.cn/language/operators#spread-operators)) | `...`  `...?`                                                | None          |

### 模式匹配

  模式（Patterns）是Dart语言中的一个语法类别，类似于语句和表达式。模式用于表示一组可能匹配实际值的值的结构。在Dart中，模式主要用于`switch`语句中的`case`标签，以及在`for-in`循环中解构列表或映射。

#### 模式匹配作用

  一般来说，一个模式可以匹配一个值，也可以解构一个值，或者两者都有，具体取决于模式的上下文和类型。

  首先，模式匹配允许你检查一个给定的值是否符合某些的条件：

* 有一定的结构（**结构匹配（Shape Matching）**）
* 是一个常量（**常量匹配（Constant Matching）**）
* 等于某些值 （**相等性匹配（Equality Matching）**）
* 有特定的类型（**类型匹配（Type Matching）**）

  然后，解构赋值可以让你以便利的方式分割这个值的一部分，并且可以将分割的值绑定到变量上。

##### 匹配

  你使用的是哪种模式，取决于你使用什么匹配。例如，常量模式的匹配条件是值等于常量：

```dart
switch (number) {
  // Constant pattern matches if 1 == number.
  case 1:
    print('one');
}
```

  在模式匹配中，子模式（Subpatterns）是构成更大模式的更小单元，这些子模式有时被称为外部模式（outer patterns）和内部模式（inner patterns）。当一个模式包含其他模式时，它会递归地在其子模式上进行匹配。例如，在处理集合类型的模式匹配时，其各个字段可以是变量模式匹配或常量模式匹配：

```dart
const a = 'a';
const b = 'b';
switch (obj) {
  // List pattern [a, b] matches obj first if obj is a list with two fields,
  // then if its fields match the constant subpatterns 'a' and 'b'.
  case [a, b]:
    print('$a, $b');
}
```

  要忽略匹配值的部分内容，可以使用 `_` 通配符模式作为占位符。对于 List 匹配模式，可以使用 `...` 元素。

##### 解构

  当使用模式匹配，匹配的值是一个对象时，模式匹配可以访问对象的数据，并将其部分提取出来。换句话说，模式匹配会解构对象：

```dart
var numList = [1, 2, 3];
// List pattern [a, b, c] destructures the three elements from numList...
var [a, b, c] = numList;
// ...and assigns them to new variables.
print(a + b + c);
```

  你可以在解构中嵌套任何类型的模式匹配。例如，下面代码使用模式匹配并解构第一个元素可能为 "a "或 "b "的双元素 List：

```dart
switch (list) {
  case ['a' || 'b', var c]:
    print(c);
}
```

#### 使用场景

  在Dart语言中，模式（Patterns）主要出现在以下几个场景中：

* 赋值和声明一个局部变量
* [for 和 for-in 循环](https://dart.cn/language/loops#for-loops)
* [if-case](https://dart.cn/language/branches#if-case) 和 [switch-case](https://dart.cn/language/branches#switch-statements)
* 控制流程中的字面量集合

##### 声明变量

  在Dart中，你可以使用模式变量声明（pattern variable declaration）来替代传统的局部变量声明。这种声明不仅会检查右侧的值是否符合模式，还会对匹配成功的值进行解构，并将其绑定到新的局部变量中。下面是一个例子：

```dart
// 声明新的变量 a, b, and c.
var (a, [b, c]) = ('str', [1, 2]);
```

  模式变量声明必须以 **var 或 final** 开头

##### 变量赋值

  变量赋值模式位于赋值的左侧。首先，它会解构对象。然后，它将值赋给现有变量，而不是绑定新变量。

  使用变量赋值模式交换两个变量的值，而无需声明第三个临时变量：

```dart
var (a, b) = ('left', 'right');
(b, a) = (a, b); // Swap.
print('$a $b'); // Prints "right left".
```

##### switch语句和switch表达式

  每个 `case` 条件判断都可以使用模式匹配。这适用于 switch 语句和 switch 表达式，以及 if-case 语句。您可以在 case 中使用任何类型的模式匹配。

  `case`中的模式匹配是可反驳的（refutable）。这意味着控制流程可以根据以下情况做出决定：

* 匹配和解构符合模式匹配的对象
* 如果对象不符合模式匹配，则继续向下执行。

  在Dart的`switch`语句中，`case`标签中的模式如果包含解构（destructuring），那么解构出来的值会成为局部变量。这些局部变量的作用域仅限于该`case`块的体内。这意味着一旦`case`块结束，这些变量就会超出作用域，无法在其他`case`或`switch`语句的外部访问。

```dart
switch (obj) {
  // Matches if 1 == obj.
  case 1:
    print('one');

  // Matches if the value of obj is between the
  // constant values of 'first' and 'last'.
  case >= first && <= last:
    print('in range');

  // Matches if obj is a record with two fields,
  // then assigns the fields to 'a' and 'b'.
  case (var a, var b):
    print('a = $a, b = $b');

  default:
}
```

  **逻辑或**模式匹配让多个条件使用同一个 `case` 代码块

```dart
var isPrimary = switch (color) {
  Color.red || Color.yellow || Color.blue => true,
  _ => false
};
```

  switch 语句可以不使用**逻辑或**模式让多个case使用同一个代码块，允许多个`case`共享一个卫语句：

```dart
switch (shape) {
  case Square(size: var s) || Circle(size: var s) when s > 0:
    print('Non-empty symmetric shape');
}
```

  卫语句作为 case 的一部分进行判断，如果条件为假，则不会退出 switch（就像在 case 主体中使用 if 语句一样）。

```dart
switch (pair) {
  case (int a, int b):
    if (a > b) print('First element greater');
  // If false, prints nothing and exits the switch.
  case (int a, int b) when a > b:
    // 为假则 不运行 print 函数，并跳转到下一个 case
    print('First element greater');
  case (int a, int b):
    print('First element not greater');
}
```

##### for、for-in 循环

  您可以在 for 循环和 for-in 循环中使用模式匹配来遍历和解构集合中的值。

  下面代码中，在 for-in 循环中使用对象解构来解构 **\<Map>.entries()**  方法返回的 MapEntry 对象：

```dart
Map<String, int> hist = {
  'a': 23,
  'b': 100,
};

for (var MapEntry(key: key, value: count) in hist.entries) {
  print('$key occurred $count times');
}
```

  上面代码中，在for-in循环中解构 hist.entries 对象，并将对象对应的值绑定到局部变量 `key` 和 `count` 上，对于上面代码中的`key: key`，我们可以简写为`:key`，模式匹配会根据`:`后面变量的名字，去模式匹配的对象上寻找：

```dart
for (var MapEntry(:key, value: count) in hist.entries) {
  print('$key occurred $count times');
}
```

  对象解构的语法

```dart
var Object(key1: value1, key2: value2, ...) = Object;
```

#### 例子

##### 解构函数返回值

  如果函数返回值是一个 record 类型，一般我们可能会使用下面方式获取

```dart
var info = userInfo(json);
var name = info.$1;
var age = info.$2;
```

  但是我们可以对返回 record 类型的函数进行解构

```dart
var (name, age) = userInfo(json);
```

##### 解构类实例

  假设有一个 Foo 类

```dart
class Foo {
  String? one;
  int? two;

  Foo({required String one, required int two}) {
    this.one = one;
    this.two = two;
  }

  void printInfo() {
    print("调用printInfo");
    print(this);
  }
}
```

  生成实例时

```dart
final Foo myFoo = Foo(one: 'one', two: 2);
```

  访问实例身上的属性

```dart
print(myFoo.one);
print(myFoo.two);
```

  我们可以使用对象解构的语法来解构一个类的实例

```dart
final Foo myFoo = Foo(one: 'one', two: 2);
var Foo(:one, :two) = myFoo;
print('one $one, two $two');

var Foo(:printInfo) = myFoo;
printInfo();

```

##### Algebraic data types

```dart
sealed class Shape {}

class Square implements Shape {
  final double length;
  Square(this.length);
}

class Circle implements Shape {
  final double radius;
  Circle(this.radius);
}

double calculateArea(Shape shape) => switch (shape) {
      Square(length: var l) => l * l,
      Circle(radius: var r) => math.pi * r * r
    };
```

##### 验证传入的json

  Map和List模式匹配模式匹配，可以很好的解构 JSON 中的键值对：

```dart
var json = {
  'user': ['Lily', 13]
};
var {'user': [name, age]} = json;
```

  如果你了解你所解构的JSON的结构，那么就可以向上面那样解构 JSON，但是 JSON 数据一般是来自网络，所以我们得先了解JSON的结构，才能使用并解构JSON。

  如果没有模式匹配，那么代码就会冗余：

```dart
if (json is Map<String, Object?> &&
    json.length == 1 &&
    json.containsKey('user')) {
  var user = json['user'];
  if (user is List<Object> &&
      user.length == 2 &&
      user[0] is String &&
      user[1] is int) {
    var name = user[0] as String;
    var age = user[1] as int;
    print('User $name is $age years old.');
  }
}
```

  单个`case`模式匹配就可以验证 JSON，`if case`是最好使用的单个 `case` 模式匹配

```dart
if (json case {'user': [String name, int age]}) {
  print('User $name is $age years old.');
}
```

  上面代码中`case`同时验证了：

* **json** 是一个map。因为它必须先匹配map模式才能继续
  * 由于是 map 模式匹配，还能验证 **json** 不能为null
* **josn** 有一个 key（属性名） 为 user
* **json** 的 user 属性有一个两个子元素的 List
* List 元素的类型 是 String 和 int
* 用于保存值的新局部变量 是 `name` 和 `age`

#### 模式匹配类型

  模式匹配的类型像运算符一样也有优先级关系。

##### Logical-or（逻辑或）

  **subpattern1 || subpattern2**

  逻辑或模式（logical-or pattern）通过`||`分隔子模式，并且如果其中任何一个分支匹配成功，则整个模式匹配成功。分支按照从左至右的顺序进行判断。一旦某个分支匹配成功，剩余的分支就不会再进行判断（逻辑或短路）。

```dart
var isPrimary = switch (color) {
  Color.red || Color.yellow || Color.blue => true,
  _ => false
};
```

  逻辑-或模式中的子模式可以绑定变量，但各分支必须定义同一组变量，因为当模式匹配时，只会判断一个分支。

##### Logical-and（逻辑与）

  **subpattern1 && subpattern2**

  用 && 分隔的一对模式只有在两个子模式都匹配时才会匹配。如果左侧分支匹配不成功，则右侧分支就不会进行判断（逻辑与短路）。

  逻辑与模式中的子模式可以绑定变量，但每个子模式中的变量不得重复，因为如果模式匹配时，这些变量都会被使用（相当于同时声明一个变量）：

```dart
switch ((1, 2)) {
  // Error, both subpatterns attempt to bind 'b'.
  case (var a, var b) && (var b, var c): // ...
}
```

##### 关系运算符模式

```
== expression
< expression
```

  关系模式匹配使用任何 `==` 或 关系运算符 将 匹配的值与 给定常量进行比较：==、!=、<、>、<= 和 >=。

  将匹配的值作为常量与参数进行比较，当返回 true 时，模式匹配被调用。

  关系模式匹配可以用于匹配数字的范围，还可以使用 逻辑模式匹配

```dart
String asciiCharType(int char) {
  const space = 32;
  const zero = 48;
  const nine = 57;

  return switch (char) {
    < space => 'control',
    == space => 'space',
    > space && < zero => 'punctuation',
    >= zero && <= nine => 'digit',
    _ => ''
  };
}
```

##### Cast

  **foo as String**

  使用 Cast 模式匹配时， 可以将原来的类进行转换。

```dart
(num, Object) record = (1, 's');
var (i as int, s as String) = record;
```

  强制转换类型时，如果类型不匹配，就会报错。

##### null-check（零校验）

  **subpattern?**

  空值检查模式首先检查值是否非空，如果非空，然后将内层模式与该相同值进行匹配。使用空值检查模式还允许你在`case`绑定一个变量，其类型是正在匹配的非空类型。

  要将null值视为匹配失败而不抛出异常，可以使用空值检查模式。

```dart
String? maybeString = 'nullable with base type String';
switch (maybeString) {
  case var s?:
  // 's' has type non-nullable String here.
}
```

  如果要匹配 null 值，可以使用常量模式匹配

```dart
String? maybeString = 'nullable with base type String';
switch (maybeString) {
	case null:
}
```

##### Null-assert（空值断言）

  Null-assert 模式首先检查对象是否非空，然后对值进行匹配。它们允许非空值通过，但如果匹配的值为null，则会抛出异常。

  为确保空值不会被默视为匹配失败，请在匹配时使用 null-assert 模式：

```dart
List<String?> row = ['user', null];
switch (row) {
  case ['user', var name!]: // ...
  // 'name' is a non-nullable string here.
}
```

  要消除变量声明模式中的空值，使用 null-assert 模式

```dart
(int?, int?) position = (2, 3);

var (x!, y) = position;
```

   如上面的代码中，`x!`的类型为 int ，y 的类型为 `int?`。

##### 常量模式

  **123, null, 'string', math.pi, SomeClass.constant, const Thing(1, 2), const (1 + 2)**

  常量模式匹配的值是常量

```dart
switch (number) {
  // Matches if 1 == number.
  case 1: // ...
}
```

  您可以将常量字面量和 常量的引用 做常量模式匹配的值

- Number literals (`123`, `45.56`)
- Boolean literals (`true`)
- String literals (`'string'`)
- Named constants (`someConstant`, `math.pi`, `double.infinity`)
- Constant constructors (`const Point(0, 0)`)
- Constant collection literals (`const []`, `const {1, 2}`)

  更复杂的常量表达式必须用括号括起来，并以 const 作为前缀（const (1 + 2)）：

```dart
// List or map pattern:
case [a, b]: // ...

// List or map literal:
case const [a, b]: // ...
```

##### 变量

  **var bar, String str, final int _**

  变量模式将新变量绑定到已匹配或解构的值上。

  变量的作用域是代码中的一个区域，该区域只有在模式匹配后才能使用

```dart
switch ((1, 2)) {
  // 'var a' and 'var b' are variable patterns that bind to 1 and 2, respectively.
  case (var a, var b): // ...
  // 'a' and 'b' are in scope in the case body.
}
```

  类型变量模式只有匹配的值和声明的类型一样时才会匹配成功，否则匹配失败：

```dart
switch ((1, 2)) {
  // Does not match.
  case (int a, String b): // ...
}
```

##### Identifier

  **foo, _**

  标识符模式可能表现得像常量模式，也可能像变量模式，这取决于它们出现的上下文：

* 声明上下文：声明一个新变量，标识符名称为：var (a, b) = (1, 2);

* 赋值上下文：赋值给具有标识符名称的现有变量：(a, b) = (3, 4)；

* 匹配上下文：作为已命名常量模式处理（除非其名称为 _）：

  ```dart
  const c = 1;
  switch (2) {
    case c:
      print('match $c');
    default:
      print('no match'); // Prints "no match".
  }
  ```

* 任何上下文中的`_`标识符：匹配任何值并丢弃它： `case [_, var y, _]: print('The middle element is $y')；`

##### Parenthesized（括号）

  **(subpattern)**

  与括号表达式一样，在模式中使用括号可以控制模式的优先级，并在应该使用优先级较高的模式时插入优先级较低的模式。

  例如，假设布尔型常数 x、y 和 z 分别等于 true、true 和 false。虽然下面的示例与布尔表达式计算相似，但该示例匹配的是模式。

```dart
// ...
x || y => 'matches true',
x || y && z => 'matches true',
x || (y && z) => 'matches true',
// `x || y && z` is the same thing as `x || (y && z)`.
(x || y) && z => 'matches nothing',
// ...
```

  Dart 从左到右进行模式匹配.

1. The first pattern matches `true` as `x` matches `true`.
2. The second pattern matches `true` as `x` matches `true`.
3. The third pattern matches `true` as `x` matches `true`.
4. The fourth pattern `(x || y) && z` has no match.
   - The `x` matches `true`, so Dart doesn't try to match `y`.
   - Though `(x || y)` matches `true`, `z` doesn't match `true`
   - Therefore, pattern `(x || y) && z` doesn't match `true`.
   - The subpattern `(x || y)` doesn't match `false`, so Dart doesn't try to match `z`.
   - Therefore, pattern `(x || y) && z` doesn't match `false`.
   - As a conclusion, `(x || y) && z` has no match.

##### List

  **[subpattern1, subpattern2]**

  List 匹配模式 匹配 实现 List 的值，然后递归匹配 List 元素的子模式，按位置对元素进行解构：

```dart
const a = 'a';
const b = 'b';
switch (obj) {
  // List pattern [a, b] matches obj first if obj is a list with two fields,
  // then if its fields match the constant subpatterns 'a' and 'b'.
  case [a, b]:
    print('$a, $b');
}
```

###### Rest element（...）

  List 模式可以包含一个剩余元素（...），这样就可以匹配任意长度的 List。

```dart
var [a, b, ..., c, d] = [1, 2, 3, 4, 5, 6, 7];
// Prints "1 2 6 7".
print('$a $b $c $d');
```

 剩余元素也可以有一个子模式，将不匹配 List 中其他子模式的元素收集到一个新列表中：

```dart
var [a, b, ...rest, c, d] = [1, 2, 3, 4, 5, 6, 7];
// Prints "1 2 [3, 4, 5] 6 7".
print('$a $b $rest $c $d');
```

##### Map

  **{"key": subpattern1, someConst: subpattern2}**

  map 匹配模式 匹配实现 Map 的值，然后递归地将其子模式与 Map 的键进行匹配，以解构它们。

  map 匹配模式不要求匹配整个 Map。map 匹配模式 会忽略 Map 中任何与 map 匹配模式不匹配的 key。

##### Record

```dart
(subpattern1, subpattern2)
(x: subpattern1, y: subpattern2)
```

  Record 模式 匹配 record 并解构其字段。如果值不是与模式结构相同的record，则匹配失败。否则，字段子模式将与 record 中的相应字段匹配。

  Record 模式要求模式与整个 record 相匹配。要使用模式解构具名record，请在模式中包含字段名称：

```dart
var (myString: foo, myNumber: bar) = (myString: 'string', myNumber: 1);
```

  根据字段子模式中的变量模式或标识符模式推断， 可以省略 属性（key、getter） 名称。这两对模式是等价的：

```dart
// Record pattern with variable subpatterns:
var (untyped: untyped, typed: int typed) = record;
var (:untyped, :int typed) = record;

switch (record) {
  case (untyped: var untyped, typed: int typed): // ...
  case (:var untyped, :int typed): // ...
}

// Record pattern with null-check and null-assert subpatterns:
switch (record) {
  case (checked: var checked?, asserted: var asserted!): // ...
  case (:var checked?, :var asserted!): // ...
}

// Record pattern with cast subpattern:
var (untyped: untyped as int, typed: typed as String) = record;
var (:untyped as int, :typed as String) = record;
```

##### Object

  **SomeClass(x: subpattern1, y: subpattern2)**

  对象模式根据给定的 具名类型 检查匹配值，并使用对象属性上的 getter 对数据进行解构。

```dart
switch (shape) {
  // Matches if shape is of type Rect, and then against the properties of Rect.
  case Rect(width: var w, height: var h): // ...
}
```

  可以省略 getter（key、属性） 名称，根据字段子模式中的变量模式或标识符模式推断：

```dart
// Binds new variables x and y to the values of Point's x and y properties.
var Point(:x, :y) = Point(1, 2);
```

  对象模式不要求模式匹配整个对象。如果对象具有其他额外的属性，仍然可以匹配。

##### Wildcard

  **_**

  名为 _ 的模式是一个通配符，既可以是变量模式，也可以是标识符模式，它不会绑定或赋值给任何变量。

  在需要子模式的地方，它可以作为一个占位符，以便对后面的元素进行解构：

```dart
var list = [1, 2, 3];
var [_, two, _] = list;
```

  如果要检测值的类型，但又不想将值与局部变量绑定，那么带有类型注解的通配符就非常有用：

```dart
switch (record) {
  case (int _, String _):
    print('First field is int and second is String.');
}
```

### 函数

  Dart 是一种真正的面向对象语言，因此即使是函数也是对象并且具有类型[Function。](https://api.dart.cn/stable/dart-core/Function-class.html) 这意味着函数可以分配给变量或作为参数传递给其他函数。您还可以像调用函数一样调用 Dart 类的实例。

  下面就是定义一个函数的例子：

```dart
bool isNoble(int atomicNumber) {
  return _nobleGases[atomicNumber] != null;
}
```

  尽管Effective Dart建议定义函数时使用类型注释，但如果省略类型，该函数仍然有效：

```dart
isNoble(atomicNumber) {
  return 10;
}
```

  上面代码省略函数的参数和返回值的类型，函数仍可以被使用，但是参数和返回值的类型是dynamic

  对于只包含一个表达式的函数，可以使用新语法，如果你使用过JavaScript的ES6语法，那么你就知道这是箭头函数。

```dart
bool isNoble(int atomicNumber) => _nobleGases[atomicNumber] != null;

// 等同于
bool isNoble(int atomicNumber) {
  return _nobleGases[atomicNumber] != null;
}
```

  => expr 语法是 { return expr; } 的简写。=> 符号有时也被称为箭头语法。

  一个函数可以有任意数量的必填参数。这些参数后面可以是具名参数，也可以是可选参数（但不能同时是命名参数和可选的位置参数），也就是一个函数不能同时使用具名参数和可选参数。

#### 定义函数

```dart
函数返回类型 函数名(类型1 参数1, 类型2 参数2, ...) {
    return xxx;
}
```

  下面就是定义一个函数的例子：

```dart
bool isNoble(int atomicNumber) {
  return _nobleGases[atomicNumber] != null;
}
```

  尽管Effective Dart建议定义函数时使用类型注释，但如果省略类型，该函数仍然有效：

```dart
isNoble(atomicNumber) {
  return 10;
}
```

  上面代码省略函数的参数和返回值的类型，函数仍可以被使用，但是参数和返回值的类型是dynamic

#### 箭头函数

  对于一些简单的函数，我们可以使用箭头函数来创建一个函数

```dart
函数返回类型 函数名(类型1 参数1, 类型2 参数2, ...) => xxx;
```

  下面就是一个例子

```dart
bool isNoble(int atomicNumber) => _nobleGases[atomicNumber] != null;
```

  使用箭头函数

```dart
int add(int a, int b) => a + b;

void main() {
  print(add(1, 2));
}
```



#### 具名参数

  具名参数是可选的，除非明确标记为**required**

  定义函数时，使用 `{param1, param2, ...}`的形式指定参数为具名参数：

```dart
/// Sets the [bold] and [hidden] flags ...
void enableFlags({bool? bold, bool? hidden}) {...}
```

  如果不提供默认值或将具名参数标记为 **required**，那么它们的类型必须是可以为null的，因为具名参数的默认值为null：

```dart
// 报错
fun({String name}) {}

// 添加 required 关键字修改错误
fun({required String name}) {}
// 或者声明 参数 是可以为 null 的类型
fun({String? name}) {}

// 可以一起使用
fun({required String? name}) {}
```

  调用函数时，可以使用 **paramName: value** 指定具名参数的名称。例如  

```dart
enableFlags(bold: true, hidden: false);
```

  如下面这个例子

```dart
void fn({int? x, int? y}) {
  print(x);
  print(y);
}

void main() {
  fn();
  print("*******");
  fn(x: 10);
  print("*******");
  fn(y: 11);
  print("*******");
  fn(y: 11, x: 10);
}
```

  输出

```dart
null
null
*******
10
null
*******
null
11
*******
10
11
```

  使用 `=` 可以为具名参数设置默认值。设置的值必须是编译时常量。例如：

```dart
void fn({int x = 5, int? y}) {
  print(x);
  print(y);
}
```

  使用时，可以省略不传 x 的值，那么 x 默认为 5 ，如果传了值， x 为传入的值。

```dart
void fn({int x = 5, int? y}) {
  print(x);
  print(y);
}

void main() {
  // 5, null
  fn();
  // 10, null
  fn(x: 10);
}
```

  如果指定具名参数的默认值为 null，那么具名参数就得是可以为 null 的类型

```dart
void fn({int x = 5, int? y, int? z = null}) {
  print(x);
  print(y);
}
```

  我们可以定义具名参数是必须要传入值的参数，使用`required`关键字

```dart
void fn({int x = 5, required int y}) {
  print(x);
  print(y);
}
```

  使用时不传入参数时将报错

```dart
void fn({int x = 5, required int y}) {
  print(x);
  print(y);
}

void main() {
  // error
  fn(x: 10);
}
```

  `required`关键字不能和有默认值的具名参数一起使用

```dart
// 报错
void fn({required int? z = null}) {}
```

#### 可选参数

  用`[]`包裹一组函数的参数会将它们标记为可选参数。如果不提供默认值，可选参数的类型必须是可以为null的类型，因为可选参数的默认值是null：

```dart
void fn(int x, int y, [int? z]) {
  print(x);
  print(y);
  print(z);
}
```

  使用时

```dart
void fn(int x, int y, [int? z]) {
  // 10 20 null
  print(x);
  print(y);
  print(z);
}

void main() {
  fn(10, 20);
}
```

  使用`=`可以指定可选参数的默认值。指定的值必须是编译时常量。

```dart
void fn(int x, int y, [int? z = 30]) {
  print(x);
  print(y);
  print(z);
}
```

  使用时

```dart
void fn(int x, int y, [int? z = 30]) {
  print(x);
  print(y);
  print(z);
}

void main() {
  // 10  20  30
  fn(10, 20);
}
```

#### main() 函数

  每个应用程序都必须有一个顶级的 main() 函数，作为应用程序的入口点。main() 函数返回 void，并有一个可选的 List<String> 参数作为参数。

  下面是一个简单的 main() 函数：

```dart
void main() {
  print('Hello, World!');
}
```

  以下是带有参数的命令行应用程序的 main() 函数的示例：

```dart
// 运行命令: dart run args.dart 1 test
// 文件是 args.dart。  如果当前文件是其他文件，如 main.dart。运行命令修改为  dart run main.dart 1 test
void main(List<String> arguments) {
  // [1, test]
  print(arguments);

  assert(arguments.length == 2);
  assert(int.parse(arguments[0]) == 1);
  assert(arguments[1] == 'test');
}
```

  您可以使用 args 库来定义和解析命令行参数。

#### 函数作为一等公民

  您可以将一个函数作为参数传递给另一个函数。例如

```dart
void printElement(int element) {
  print(element);
}

var list = [1, 2, 3];

// Pass printElement as a parameter.
list.forEach(printElement);
```

  您还可以将函数赋值给变量，例如

```dart
// 箭头函数
var loudify = (msg) => '!!! ${msg.toUpperCase()} !!!';
assert(loudify('hello') == '!!! HELLO !!!');
```

#### 匿名函数

  大多数函数都有名称，如 main() 或 printElement()。您也可以创建一个无名函数，称为匿名函数，有时也称为 lambda 或闭包。您可能会将匿名函数赋值给一个变量，这样您就可以从集合中添加或删除该变量。

  匿名函数的外观与命名函数类似--在括号之间有零个或多个参数，用逗号和可选类型注释分隔。

  下面的代码块包含函数的主体：

```dart
([[Type] param1[, …]]) {
  codeBlock;
};
```

  定义一个匿名函数

```dart
(int x, int y) {
    print(x);
    print(y);
    return x + y;
};
```

  下面的示例定义了一个匿名函数，它带有一个不知道类型的参数 item，并将其传递给 map 函数。该函数为列表中的每个项调用，将每个字符串转换为大写字母。然后在传递给 forEach 的匿名函数中，打印出每个转换后的字符串及其长度。

```dart
const list = ['apples', 'bananas', 'oranges'];
list.map((item) {
  return item.toUpperCase();
}).forEach((item) {
  print('$item: ${item.length}');
});
```

  如果函数只包含一个表达式或返回语句，可以使用箭头函数来缩短它

```dart
list
    .map((item) => item.toUpperCase())
    .forEach((item) => print('$item: ${item.length}'));
```

#### 词法作用域

  Dart 是一种词法作用域语言，这意味着变量的作用域是由代码的布局静态决定的。您可以 "沿着大括号向外 "查看变量是否在作用域内。

  下面是一个嵌套函数的示例，每个作用域级别都有变量：

```dart
bool topLevel = true;

void main() {
  var insideMain = true;

  void myFunction() {
    var insideFunction = true;

    void nestedFunction() {
      var insideNestedFunction = true;

      assert(topLevel);
      assert(insideMain);
      assert(insideFunction);
      assert(insideNestedFunction);
    }
  }
}
```

  注意 **nestedFunction()** 可以使用各个层级的变量，一直到最外层。如在**nestedFunction()**函数中使用到了topLevel这个变量，由于**nestedFunction()**函数中并没有定义这个变量，所以**nestedFunction()**函数中会往外找这个变量，首先到 **myFunction()** 函数中找，没有找到，继续往外找，到 **main()** 函数中找没有找到，继续往外找直到全局作用域。

  如果全局作用域没有找到就会报错。

#### 词法闭包

  ”闭包“指可以访问词法作用域中变量的一个函数对象，即使这个函数是在它原本作用域的外部被使用的。

  函数可以捕获定义在它周围作用域中的变量。在下面的例子中，**makeAdder()** 捕获了变量 **addBy**。无论返回的函数到哪儿，它都记得 **addBy**。

```dart
/// 返回一个函数，该函数会添加 "addBy" 到
/// 这个函数的参数上并返回
Function makeAdder(num addBy) {
  return (num i) => addBy + i;
}

void main() {
  // 创建一个加2的函数
  var add2 = makeAdder(2);

  // 创建一个加4的函数
  var add4 = makeAdder(4);

  assert(add2(3) == 5);
  assert(add4(3) == 7);
}
```

#### 验证函数的相等性

  下面是一个测试顶层函数、静态方法和实例方法是否相等的示例：

```dart
void foo() {} // A top-level function

class A {
  static void bar() {} // A static method
  void baz() {} // An instance method
}

void main() {
  Function x;

  // Comparing top-level functions.
  x = foo;
  // true
  print(foo == x);

  // Comparing static methods.
  x = A.bar;
  // true
  print(A.bar == x);

  // Comparing instance methods.
  var v = A(); // Instance #1 of A
  var w = A(); // Instance #2 of A
  var y = w;
  x = w.baz;

  // These closures refer to the same instance (#2),
  // so they're equal.
  // true
  print(y.baz == x);

  // These closures refer to different instances,
  // so they're unequal.
  // true
  print(v.baz != w.baz);
}
```

  有一点和JavaScript不太一样，对于声明在class中的实例方法，JavaScript会将其声明在原型对象上。所以在JavaScript中v.baz == w.baz将会返回true，v.baz != w.baz返回false。

#### 返回值

  所有函数都会返回一个值。如果没有指定返回值，则该语句返回null；隐式附加到函数体

```dart
foo() {}

print(foo() == null);
```

  要在函数中返回多个值，请将这些值汇总到一个record。

```dart
(String, int) foo() {
  return ('something', 42);
}
```

#### Generators函数

  当您需要惰性地生成一串数值时，可以考虑使用生成器函数。Dart 内置支持两种生成器函数：

- **Synchronous** generator: Returns an [`Iterable`](https://api.dart.cn/stable/dart-core/Iterable-class.html) object（同步生成器: 返回 Iterable 对象。）.
- **Asynchronous** generator: Returns a [`Stream`](https://api.dart.cn/stable/dart-async/Stream-class.html) object （异步生成器: 返回 Stream对象。）.

  要实现同步生成器函数，可将函数体标记为 sync*，并使用 yield 语句传递值：

```dart
Iterable<int> naturalsTo(int n) sync* {
  int k = 0;
  while (k < n) yield k++;
}
```

  要实现异步生成器函数，可将函数体标记为 async*，并使用 yield 语句传递值：

```dart
Stream<int> asynchronousNaturalsTo(int n) async* {
  int k = 0;
  while (k < n) yield k++;
}
```

  如果生成器是递归的，可以使用 yield* 来提高性能：

```dart
Iterable<int> naturalsDownFrom(int n) sync* {
  if (n > 0) {
    yield n;
    yield* naturalsDownFrom(n - 1);
  }
}
```

#### External 函数

  external 函数是指主体与声明分开实现的函数，`external`关键字用于声明一个函数，但不提供其实现。在函数声明前加入 external 关键字，如

```dart
external void someFunc(int i);
```

  external 函数的实现可以来自其他 Dart 库，你需要在你的项目中提供该函数的实现。这通常涉及到与平台交互，如使用dart:ffi（用于C/C++）或MethodChannel（用于Android和iOS平台），因此请查看  [C](https://dart.cn/interop/c-interop) or [JavaScript](https://dart.cn/interop/js-interop) .等语言的互操作文档以了解更多信息。

  external 函数可以是顶层函数、实例方法、getter或setter，也可以是非重定向构造函数等。

### 流程控制

#### for 循环

  您可以使用标准 for 循环进行迭代。例如

```dart
var message = StringBuffer('Dart is fun');
for (var i = 0; i < 5; i++) {
  message.write('!');
}
```

  Dart for 循环中的闭包可以捕获索引值。这避免了 JavaScript 中的一个常见缺陷。例如

```dart
var callbacks = [];
for (var i = 0; i < 2; i++) {
  callbacks.add(() => print(i));
}

for (final c in callbacks) {
  c();
}
```

  早期的JavaScript的作用域只有函数作用域和全局作用域，所以使用var定义的变量在for循环结束时会一直被修改，如：

```js
for(var i = 0; i < 10; i++) {
  setTimeout(() => {
    console.log(i);
  })
}
```

  输出10个10。但是在JavaScript的ES6中，可以使用let和const声明变量，使用let和const声明变量具有块级作用域。

```js
for(let i = 0; i < 10; i++) {
  setTimeout(() => {
    console.log(i);
  })
}
```

  正常输出0~9。

  在迭代 List 或 Set 等 Iterable 类型时，有时可能不需要知道当前的迭代计数器（如迭代数组时，不需要知道数组的length）。在这种情况下，可以使用 for-in 循环来编写更简洁的代码：

```dart
for (final candidate in candidates) {
  candidate.interview();
}
```

  要处理从 iterable 获取的值，您还可以在 for-in 循环中使用pattern：

```dart
for (final Candidate(:name, :yearsExperience) in candidates) {
  print('$name has $yearsExperience of experience.');
}
```

  Iterable 类还有一个 forEach() 方法：

```dart
var collection = [1, 2, 3];
collection.forEach(print); // 1 2 3
```

#### while 和 do-while

  每次while循环之前都会进行判断，当 `!isDone()`为true时进入循环体

```dart
while (!isDone()) {
  doSomething();
}
```

  先运行一次循环体，不管`!atEndOfPage()`返回的值是否为true还是false，do-while循环都会运行一次。

```
do {
  printLine();
} while (!atEndOfPage());
```

#### break 和 continue

  使用break可以跳出循环，如：

```dart
for (var i = 0; i < 10; i++) {
    if (i > 5) break;
    
    print(i)
}
```

  上面for循环中，当 i 的值超过 5 的时候，循环就会结束。

  使用 continue 会跳过本次循环

```dart
for (var i = 0; i < 10; i++) {
    if (i > 5) continue ;
    
    print(i)
}
```

   上面for循环中，当 i 的值超过 5 的时候，就会跳过这次循环，后续代码不会执行，开启下一个循环。

#### if、else-if、else

  用于控制流程，当 if 中条件表达式判断为 true 时，才会运行括号里面的代码。

```dart
if (true) {
    print("if 判断为 true");
}
```

  esle 关键字配合 if 使用，当 if 中条件表达式判断为 false 时，会执行 else 括号的代码

```dart
if (done()) {
    print("done()函数返回 true ");
} else {
    print("done()函数返回 false ");
}
```

  else-if 关键字需要配合 if 使用，当 if 中条件表达式判断为 false 时，此时则到 else -if 进行判断，else-if 中条件表达式判断为 true 时，运行 else-if 括号里的代码，否则跳过

```dart
var score = 80;

if (score == 100) {
    print("nb");
} else if (score >= 60) {
    print("及格");
}
```

  else-if 可以有多个

```dart
var score = 80;  
if (score == 100) {
  print("nb");
} else if (score >= 90) {
  print("90分以上");
} else if (score >= 80) {
  print("80分以上");
} else if (score >= 70) {
  print("70分以上");
} else if (score >= 60) {
  print("60分以上");
}
```

  if、else-if、else可以配合一起使用

```dart
void main() {
  var score = 80;

  if (score == 100) {
    print("nb");
  } else if (score >= 90) {
    print("90分以上");
  } else if (score >= 80) {
    print("80分以上");
  } else if (score >= 70) {
    print("70分以上");
  } else if (score >= 60) {
    print("60分以上");
  } else {
    print("60分未満");
  }
}
```

#### if-case

  Dart 的 if 语句支持 case 后跟 模式匹配：

```dart
if (pair case [int x, int y]) return Point(x, y);
```

  如果模式与值匹配，那么该分支就会执行，同时在作用域内定义的任何变量都可以使用。

  在之前的示例中，`[int x, int y]` 与 `pair`想匹配，因此执行分支 `return Point(x, y)`，其中使用了模式定义的变量 `x` 和 `y`。这通常发生在模式匹配（Pattern Matching）的上下文中，如`switch`语句或函数参数解构。在这种情况下，`x` 和 `y` 从给定的值对中提取出来，并用于创建 `Point` 类的新实例。

  否则，执行 else 分支（如果有的话）

```dart
if (pair case [int x, int y]) {
  print('Was coordinate array $x,$y');
} else {
  throw FormatException('Invalid coordinates.');
}
```

  if-case 语句提供了一种针对单一模式进行匹配和解构的方法。要根据多个模式测试一个值，请使用 switch。

合并类型

#### switch、case

  `switch` 语句评估一个值表达式，将其与一系列的 `case` 子句进行比较。每个 `case` 子句都是一个模式，用于与值进行匹配。你可以为每个 `case` 使用任何类型的模式

  当值与 case 的模式匹配时，case 代码块就会执行。非空 case 子句执行完成后会跳转到 switch 的结尾。它们不需要使用 break 语句。其他有效的结束非空`case`子句的方式包括`continue`、`throw`或`return`语句。

  使用 default 或通配符 _ 子句，在没有匹配对应的 case 时执行代码：

```dart
var command = 'OPEN';
switch (command) {
  case 'CLOSED':
    executeClosed();
  case 'PENDING':
    executePending();
  case 'APPROVED':
    executeApproved();
  case 'DENIED':
    executeDenied();
  case 'OPEN':
    executeOpen();
  default:
    executeUnknown();
}
```

  没有代码块的`case`会穿透到下一个`case`，使得多个`case`可以共享同一个代码块。没有代码块的`case` 中使用 `break` ，可以阻止没有代码块的`case` 穿透到下一个`case`。

  对于不是连续的`case`穿透，可以使用 continue 关键字和标签：

```dart
switch (command) {
  case 'OPEN':
    executeOpen();
    continue newCase; // 继续在 newCase 标签上执行。.

  case 'DENIED': // Empty case 穿透
  case 'CLOSED':
    executeClosed(); // command 值等于 DENIED 或 CLOSED 运行，

  newCase:
  case 'PENDING':
    executeNowClosed(); // 同时用于 OPEN 和 PENDING。
}
```

  上面代码中`command`的值等于`OPEN`时就会运行 **case 'OPEN'**后面的代码块，这个代码块中还使用了 **continue** 关键字，那么当**case 'OPEN'**后面的代码块执行到  **continue** 关键字时，就会跳转到 label 对应的代码块中。

##### switch 表达式

  一个`switch`表达式根据匹配的`case`的表达式体生成一个值。除了在表达式语句的开头，您可以在 Dart 允许表达式的任何地方使用 switch 表达式。例如：

```dart
var x = switch (y) { ... };

print(switch (x) { ... });

return switch (x) { ... };
```

  如果要在表达式的开头使用 `switch`，请使用 `switch`语句。

  `switch` 表达式允许您这样重写 `switch` 语句：

```dart
// 其中斜线、星号、逗号、分号等是常量变量...
switch (charCode) {
  case slash || star || plus || minus: // 逻辑-或模式
    token = operator(charCode);
  case comma || semicolon: // 逻辑-或模式
    token = punctuation(charCode);
  case >= digit0 && <= digit9: // Relational and logical-and patterns
    token = number();
  default:
    throw FormatException('Invalid');
}
```

  变成一种表达方式，就像这样

```dart
token = switch (charCode) {
  slash || star || plus || minus => operator(charCode),
  comma || semicolon => punctuation(charCode),
  >= digit0 && <= digit9 => number(),
  _ => throw FormatException('Invalid')
};
```

  `switch`表达式的语法与`switch`语句的语法不同：

* 开头不能使用 `case`关键字
* `case`代码块应该是一个表达式，而不是语句
* 每一个`case`都应该有表达式，并且没有穿透效果
* 使用 `=>` 代替 `:` 将每一个 `case` 的 模式匹配 和 `case` 代码块分开
* 使用 `,` 分隔每一个 `case` （最后一个 `case` 结尾可以选择不使用 `,` ）
* `switch`表达式中使用 `_` 代替 `default case`，不能同时使用 default 和 _。

##### 完整性检查

  完整性检查是一种特性，如果存在一个值可能进入`switch`语句，`switch`语句没有匹配所有的可能值，则编译器会在编译时报告错误。这个特性确保了所有的可能值都得到了处理，避免了因忘记处理某些情况而导致的潜在逻辑错误

```dart
// Non-exhaustive switch on bool?, missing case to match null possibility:
switch (nullableBool) {
  case true:
    print('yes');
  case false:
    print('no');
}
```

  `default case`（default 或 _）涵盖了`switch`所有值。这使得任何类型的`switch`都是具有完整性。

  枚举（Enums）和密封类型（Sealed Types）在`switch`语句中特别有用，因为即使没有`default`情况，它们的可能值也是已知的并且可以完全枚举。在类上使用`sealed`修饰符可以在切换该类的子类型时启用完全性检查（Exhaustiveness Checking）：

```dart
sealed class Shape {}

class Square implements Shape {
  final double length;
  Square(this.length);
}

class Circle implements Shape {
  final double radius;
  Circle(this.radius);
}

double calculateArea(Shape shape) => switch (shape) {
      Square(length: var l) => l * l,
      Circle(radius: var r) => math.pi * r * r
    };
```

  如果有人添加了`Shape`的新子类，上述的`switch`表达式就会变得不完整。完备性检查（Exhaustiveness Checking）会告诉你缺少了哪个子类型。这使得你能够以一种近似函数式代数数据类型风格使用Dart

#### 卫语句

  使用关键字 **when** 可以在 **case** 子句后设置卫语句。卫语句可以跟在 if case 之后，也可以跟在 switch 语句和表达式之后。

```dart
// Switch statement:
switch (something) {
  case somePattern when some || boolean || expression:
    //             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ Guard clause.
    body;
}

// Switch expression:
var value = switch (something) {
  somePattern when some || boolean || expression => body,
  //               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ Guard clause.
}

// If-case statement:
if (something case somePattern when some || boolean || expression) {
  //                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ Guard clause.
  body;
}
```

  卫语句（Guards）是在匹配到某个`case`后任意判断的表达式。这让你可以添加更多的条件来确定是否执行`case`体。如果卫语句判断的结果为`false`，执行将转移到下一个`case`，而不是退出整个`switch`语句

```dart
String str = "hello";

switch (str) {
  case "hello" when Random().nextInt(100) > 50:
    print(str);
  default:
    print('default');
}
```

```dart
switch (pair) {
  case (int a, int b):
    if (a > b) print('First element greater');
  // If false, prints nothing and exits the switch.
  case (int a, int b) when a > b:
    // 为假则 不运行 print 函数，并跳转到下一个 case
    print('First element greater');
  case (int a, int b):
    print('First element not greater');
}
```

### 错误处理

#### 异常

  您的 Dart 代码可以抛出和捕获异常。异常是错误，表明发生了意想不到的事情。如果异常没有被捕获，引发异常的 isolate 就会被暂停，通常 isolate 及其程序都会被终止。

  与 Java 不同，Dart 的所有异常都是未检查异常。方法不会声明它们会抛出哪些异常，您也不需要捕获任何异常Dart 提供了[`Exception`](https://api.dart.cn/stable/dart-core/Exception-class.html) 和 [`Error 类型`](https://api.dart.cn/stable/dart-core/Error-class.html)，以及许多预定义的子类型。当然，您也可以定义自己的异常类。不过，Dart 程序可以将任何非空对象（不仅仅是 Exception 和 Error 对象）作为异常抛出。

##### throw

  下面是一个抛出或引发异常的例子：

```dart
throw FormatException('Expected at least 1 section');
```

  您还可以抛出任意对象：

```dart
throw 'Out of llamas!';
```

  由于抛出异常是一种表达式，因此可以在 => 语句中抛出异常，也可以在其他允许表达式的地方抛出异常：

```dart
void distanceTo(Point other) => throw UnimplementedError();
```

##### catch

Catching, or capturing 异常可以阻止异常传播（除非重新抛出异常）。捕获异常会给你一个处理异常的机会：

```dart
try {
  breedMoreLlamas();
} on OutOfLlamasException {
  buyMoreLlamas();
}
```

  要处理可能抛出不止一种异常的代码，可以指定多个 catch 子句。与抛出对象类型相匹配的第一个 catch 子句将处理异常。如果 catch 子句没有指定类型，则该子句可以处理任何类型的抛出对象：

```dart
try {
  breedMoreLlamas();
} on OutOfLlamasException {
  // A specific exception
  buyMoreLlamas();
} on Exception catch (e) {
  // Anything else that is an exception
  print('Unknown exception: $e');
} catch (e) {
  // No specified type, handles all
  print('Something really unknown: $e');
}
```

  如前面的代码所示，可以使用 on 或 catch，也可以同时使用。当需要指定异常类型时，使用 on。当异常处理程序需要异常对象时，使用 catch。

 你可以为 catch() 指定一个或两个参数。第一个参数是抛出的异常，第二个参数是堆栈跟踪（StackTrace 对象）。

```dart
try {
  // ···
} on Exception catch (e) {
  print('Exception details:\n $e');
} catch (e, s) {
  print('Exception details:\n $e');
  print('Stack trace:\n $s');
}
```

  使用 rethrow 关键字可以部分处理异常，同时允许异常继续传播。

```dart
void misbehave() {
  try {
    dynamic foo = true;
    print(foo++); // Runtime error
  } catch (e) {
    print('misbehave() partially handled ${e.runtimeType}.');
    rethrow; // Allow callers to see the exception.
  }
}

void main() {
  try {
    misbehave();
  } catch (e) {
    print('main() finished handling ${e.runtimeType}.');
  }
}
```

##### Finally

  要确保某些代码无论是否抛出异常都能运行，可使用 finally 子句。如果没有与异常匹配的 catch 子句，异常会在 finally 子句运行后传播：

```dart
try {
  breedMoreLlamas();
} finally {
  // Always clean up, even if an exception is thrown.
  cleanLlamaStalls();
}
```

  finally 子句在任何匹配的 catch 子句之后运行：

```dart
try {
  breedMoreLlamas();
} catch (e) {
  print('Error: $e'); // Handle the exception first.
} finally {
  cleanLlamaStalls(); // Then clean up.
}
```

####  断言

  在开发过程中，使用 assert 语句- assert(<condition>, <optionalMessage>); -在布尔条件为假时中断正常执行。

```dart
// Make sure the variable has a non-null value.
assert(text != null);

// Make sure the value is less than 100.
assert(number < 100);

// Make sure this is an https URL.
assert(urlString.startsWith('https'));
```

  要在断言中附加信息，请在断言的第二个参数中添加一个字符串（可选择使用  [trailing comma](https://dart.cn/language/collections#trailing-comma)）：

```dart
assert(urlString.startsWith('https'),
    'URL ($urlString) should start with "https".');
```

  assert 的第一个参数可以是任何解析为布尔值的表达式。如果表达式的值为真，则断言成功并继续执行。如果表达式的值为假，则断言失败并抛出异常（AssertionError）。

  断言究竟何时起作用？这取决于您使用的工具和框架：

* Flutter 启用断言在  [debug mode.](https://docs.flutter.cn/testing/debugging#debug-mode-assertions) 中
* 仅用于开发的工具（如 webdev 服务）通常默认启用断言。
* 一些工具（如 dart run 和 dart compile js）通过命令行标志 --enable-asserts 支持断言。

  在生产代码中，断言会被忽略，断言的参数也不会进行判断。

### Records

  Records是一种匿名、不可变的集合类型。与其他集合类型一样，Records可以将多个对象捆绑成一个对象。与其他集合类型不同，记录是固定大小、异构和类型化的。

  Records是真实的值；你可以将它们存储在变量中、嵌套它们、将它们传递给函数或从函数中传递它们，还可以将它们存储在数据结构中，如list、map和set。

#### 语法

  记录表达式是以逗号分隔的命名或位置字段列表，用括号括起来：

```dart
var record = ('first', a: 2, b: true, 'last');
```

  类型Python的元组，但还是有些不同。

  Record的类型是以逗号分隔的类型列表，用括号括起来。可以将函数的返回类型和参数类型定义为Record类型。例如，以下 (int, int) 语句就是Record类型：

```dart
(int, int) swap((int, int) record) {
  var (a, b) = record;
  return (b, a);
}
```

  上面代码可以交换两个int类型变量的值

  Record表达式和类型注解中的字段反映了[parameters 和 arguments](https://dart.cn/language/functions#parameters)在函数中的工作方式。位置字段直接放在括号内：

```dart
// 声明变量为 Record 类型
(String, int) record;

// 用一个Record表达式初始化
record = ('A string', 123);
```

  在Record类型中，命名字段是以 `Type`和`name`成对的大括号，在所有**位置字段**之后。在Record表达式中，名称在每个字段值之前，冒号在后：

```dart
// Record 类型中的命名字段
({int a, bool b}) record;

// Record表达式中，名称在每个字段值之前，冒号在后
record = (a: 123, b: true);
```

  Record类型中已命名字段的`name`是Record类型的一部分。两个Record类型的命名字段的`name`不同，其类型也就不同：

```dart
({int a, int b}) recordAB = (a: 1, b: 2);
({int x, int y}) recordXY = (x: 3, y: 4);

// 编译错误！这些record的类型不相同
// recordAB = recordXY;
```

  在Record类型中，也可以为位置字段命名，但这些名称纯粹是位置字段的一种标记，并不影响Record的类型：

```dart
(int a, int b) recordAB = (1, 2);
(int x, int y) recordXY = (3, 4);

recordAB = recordXY; // OK.
```

  类似于函数声明或函数类型定义中的位置参数可以有名称，但这些名称不会影响函数的签名。

#### Record fields(Record 字段)

  Recoed fields可通过内置的getter访问。Record类型是不可变的，因此Recoed fields没有setter。

  已命名字段使用同名的getter获取值，位置字段使用 $<position> 的getter获取值：

```dart
var record = ('first', a: 2, b: true, 'last');

print(record.$1); // Prints 'first'
print(record.a); // Prints 2
print(record.b); // Prints true
print(record.$2); // Prints 'last'
```

#### Record types

  单个Record类型没有类型声明。Record是根据其字段类型进行结构类型化的。Record的类型是根据（字段集、字段类型及其名称（如有有））决定的。

  Record中的每个fields都有自己的类型。Record类型中字段之间类型可以不同。无论访问Record的哪个字段，类型系统都知道每个字段的类型：

```dart
(num, Object) pair = (42, 'a');

var first = pair.$1; // 编译时类型 `num`, 运行时类型 `int`.
var second = pair.$2; // 编译时类型 `Object`, 运行时类型 `String`.
```

  考虑两个不相关的库，它们创建的Record具有相同的`fields`集合。尽管两个库之间没有耦合，但类型系统认为这些Record是同一类型。

#### Record相等性

  如果两个Record具有相同的fields集合，且相应`fields`的值相同，则这两个Record是相等的。由于已命名的位置字段的顺序不是Record类型的一部分，因此已命名的位置字段的顺序不会影响相等性。

```dart
(int x, int y, int z) point = (1, 2, 3);
(int r, int g, int b) color = (1, 2, 3);

print(point == color); // Prints 'true'.
```

  不相同的例子，由于命名字段是Record类型的一部分，所以下面的两个 record 不同

```dart
({int x, int y, int z}) point = (x: 1, y: 2, z: 3);
({int r, int g, int b}) color = (r: 1, g: 2, b: 3);

print(point == color); // Prints 'false'. Lint: Equals on unrelated types.
```

  Record会根据其字段结构自动定义 hashCode 和 == 方法。

#### 多个返回值

  Record允许函数将多个值捆绑在一起返回。要从返回值中取出record值，可使用模式匹配将值重组为局部变量。

```dart
(int, String) fn() {
  return (1, "hello");
}

void main() {
  var (number, str) = fn();

  // 1
  print(number);
  // "hello"
  print(str);
}
```

  您还可以使用`冒号 : 语法`，使用命名字段对Record进行解构。

```dart
({int age, String name}) fn() {
  return (age: 20, name: 'John');
}

void main() {
  var (:name, :age) = fn();

  print(name);
  print(age);
}
```

  您可以不使用Record从一个函数中返回多个值，但其他方法也有缺点。例如，创建一个类会更加繁琐，而且使用 List 或 Map 等其他集合类型会失去类型安全性。

### 集合

  Dart 内置支持 list、set 和 map 集合。要了解有关配置集合类型的更多信息，请查看 [泛型](https://dart.cn/language/generics).。

#### List

  在几乎所有编程语言中，最常见的集合可能就是数组或有序对象。在 Dart 中，数组是 List 对象，因此大多数人都称其为列表。

  Dart list 字面量是用方括号（`[]`）括起来的表达式或值，表达式或值之间使用逗号分隔。下面是一个简单的 Dart list：

```dart
var list = [1, 2, 3];
```

> Dart 推断 list 的类型为 List<int>。如果您尝试向该列表添加非int值，分析器或运行时将引发错误。

  您可以在 Dart list最后一项后添加逗号。这个逗号不会影响list，但有助于防止复制粘贴错误。

```dart
var list = [
  'Car',
  'Boat',
  'Plane',
];
```

  list使用基于零的 index （索引、下标），其中 0 是第一个值的索引，list.length - 1 是最后一个值的索引。您可以使用` .length`属性获取列表的长度，并使用下标运算符（`[]`）访问列表的值：

```dart
var list = [1, 2, 3];
print(list.length == 3);
print(list[1] == 2);

list[1] = 1;
print(list[1] == 1);
```

  要创建一个编译时常量的 list，请在 list 之前添加 const：

```dart
var constantList = const [1, 2, 3];
// constantList[1] = 1; // This line will cause an error.
```

#### Set

  Dart 中的`set`是由每个唯一值组成的无序集合。

  这是一个简单的 Dart set，使用set字面量创建：

```dart
var halogens = {'fluorine', 'chlorine', 'bromine', 'iodine', 'astatine'};
```

  要创建一个空的set，请使用前面带有类型参数的` {}`，或将 `{} `分配给 Set 类型的变量：

```dart
var names = <String>{};
// Set<String> names = {}; // This works, too.
// var names = {}; // Creates a map, not a set.
```

  上面代码中` var names = {};`创建的一个`map`集合，不是一个`set`集合

  使用 `add()` 或 `addAll()` 方法将值添加到现有set集合：

```dart
var halogens = {'fluorine', 'chlorine', 'bromine', 'iodine', 'astatine'};
var elements = <String>{};

elements.add('fluorine');
elements.addAll(halogens);
```

  使用 `.length` 获取set集合大小：

```dart
var halogens = {'fluorine', 'chlorine', 'bromine', 'iodine', 'astatine'};
var elements = <String>{};

elements.add('fluorine');
elements.addAll(halogens);

print(elements.length == 5);
```

  要创建一个编译时常量的set，请在set字面值之前添加 const：

```dart
final constantSet = const {
  'fluorine',
  'chlorine',
  'bromine',
  'iodine',
  'astatine',
};
// constantSet.add('helium'); // This line will cause an error.
```

#### Map

  一般来说，Map是一个关联key和value的对象。key和value都可以是任何类型。每个键只能出现一次，但可以多次使用同一个值。Dart 对映射的支持由映射字面量和映射类型提供。

  下面是几个简单的 Dart Map，都是使用Map字面量创建的：

```dart
var gifts = {
  // Key:    Value
  'first': 'partridge',
  'second': 'turtledoves',
  'fifth': 'golden rings'
};

var nobleGases = {
  2: 'helium',
  10: 'neon',
  18: 'argon',
};
```

  您可以使用 Map 构造函数创建相同的对象，下面使用了泛型：

```dart
var gifts = Map<String, String>();
gifts['first'] = 'partridge';
gifts['second'] = 'turtledoves';
gifts['fifth'] = 'golden rings';

var nobleGases = Map<int, String>();
nobleGases[2] = 'helium';
nobleGases[10] = 'neon';
nobleGases[18] = 'argon';
```

  使用下标赋值运算符 (`[]=`) 将新的`keyvalue键值对`添加到现有map：

```dart
var gifts = {'first': 'partridge'};
gifts['fourth'] = 'calling birds'; // Add a key-value pair
```

  使用下标运算符（`[]`）从map中读取值：

```dart
var gifts = {'first': 'partridge'};
print(gifts['first'] == 'partridge');
```

  如果查找的key不在map中，则返回null：

```dart
var gifts = {'first': 'partridge'};
// true
print(gifts['fifth'] == null);
```

  使用 `.length`属性 获取map中键值对的数量：

```dart
var gifts = {'first': 'partridge'};
gifts['fourth'] = 'calling birds';
assert(gifts.length == 2);
```

  要创建一个编译时常量的Map，请在创建Map字面量之前添加 const：

```dart
final constantMap = const {
  2: 'helium',
  10: 'neon',
  18: 'argon',
};

// constantMap[2] = 'Helium'; // This line will cause an error
```

#### 运算符

##### Spread 运算符

  Dart 支持 list、map 和 set 字面中的展开运算符 (`...`) 和**null-aware**展开运算符(`...?`) 。展开运算符为在集合中插入多个值提供了一种简洁的方法。

  例如，您可以使用展开运算符(`...`) 将一个列表中的所有值插入到另一个列表中：

```dart
var list = [1, 2, 3];
var list2 = [0, ...list];
assert(list2.length == 4);
```

  如果扩展运算符右侧的表达式可能为 null，则可以使用支持 null 的扩展运算符 (...?) 来避免异常：

```dart
void main() {
  var list;
  var list2 = [0, ...?list];

  // [0]
  print(list2);
}
```

##### 流程控制运算符

  Dart 提供了用于 list、map 和 set 字面量的**collection if**和**collection for**。您可以使用这些运算符通过条件（if）和循环（for）来构建集合。

  下面是一个使用**collection if**创建一个包含三到四个子元素的list的示例：

```
var nav = ['Home', 'Furniture', 'Plants', if (promoActive) 'Outlet'];
```

  Dart 还支持字面量集合使用 if-case：

```dart
var nav = ['Home', 'Furniture', 'Plants', if (login case 'Manager') 'Inventory'];
```

  下面是一个例子，说明如何使用 **collection for** 在将一个list中的子元素添加到另一个list的操作：

```dart
var listOfInts = [1, 2, 3];
var listOfStrings = ['#0', for (var i in listOfInts) '#$i'];
print(listOfStrings[1] == '#1');
```

  **collection if**和**collection for**可以配合一起使用

```dart
void main() {
  var listOfInts = [1, 2, 3];
  var listOfStrings = [
    '#0',
    for (var i in listOfInts)
      if (i > 1) '#$i'
  ];

  print(listOfStrings);
}
```

### 泛型

  如果查看 List 的 API 文档，就会发现 List 类型实际上是 List<E>。`<...>`符号将 List 标记为泛型（或参数化）类型--一种具有类型参数的类型。按照惯例，大多数类型变量都使用单字母名称，如 E、T、S、K 和 V。

#### 如何使用泛型

  类型安全通常需要使用泛型，但泛型的好处远不止让代码运行起来这么简单：

* 正确指定泛型类型可以生成更好的代码
* 您可以使用泛型来减少代码重复

  如果你想让 List 只包含字符串，可以将其声明为 List<String>（读作 "字符串列表"）。将不是字符串值添加到 List<String> 会报错。下面是一个例子：

```dart
var names = <String>[];
names.addAll(['Seth', 'Kathy', 'Lars']);
names.add(42); // Error
```

  使用泛型的另一个原因是减少代码重复。通过泛型，您可以在多种类型之间共享一个接口和实现，同时还能利用静态分析的优势。例如，您创建了一个用于缓存对象的接口：

```dart
interface class ObjectCache {
  Object getByKey(String key);
  void setByKey(String key, Object value);
}
```

  你突然发现你需要一个用于特殊字符串的接口，于是又创建了另外一个接口：

```dart
interface class StringCache {
  String getByKey(String key);
  void setByKey(String key, String value);
}
```

  后来，你决定要一个特定数字版本的接口......，每次需要一个特定类型的接口，就需要重新创建接口  

  泛型可以省去创建所有这些麻烦的接口。取而代之的是，您可以创建一个接口，该接口接受一个类型作为参数：

```
interface class Cache<T> {
  T getByKey(String key);
  void setByKey(String key, T value);
}
```

  在这段代码中，T 相当于一个占位符，你可以将其视为之后才会定义的类型。

#### 使用字面量集合

  List、set和Map字面量可以参数化。参数化字面量就像你已经见过的字面量一样，只是在开头括号前添加了 <type>（用于List和set）或 <keyType，valueType>（用于map）。下面是一个使用类型化字面量的示例：

```dart
var names = <String>['Seth', 'Kathy', 'Lars'];
var uniqueNames = <String>{'Seth', 'Kathy', 'Lars'};
var pages = <String, String>{
  'index.html': 'Homepage',
  'robots.txt': 'Hints for web robots',
  'humans.txt': 'We are people, not machines'
};
```

#### 将参数化类型与构造函数一起使用

  要在使用构造函数时指定一种或多种类型，请将类型放在类名后面的尖括号 (`<...>`) 中。例如：

```dart
var nameSet = Set<String>.from(names);
```

  下面的代码创建了一个具有 int键 和 View值 的 map：

```dart
var views = Map<int, View>();
```

#### 泛型集合及其包含的类型

  Dart的泛型类型是具体的（reified），这意味着它们在运行时携带类型信息。例如，你可以测试一个集合的类型：

```dart
var names = <String>[];
names.addAll(['Seth', 'Kathy', 'Lars']);
print(names is List<String>); // true
```

> 相比之下，Java 中的泛型使用擦除，这意味着泛型类型参数在运行时被删除。在Java中，你可以测试一个对象是否是一个List，但你不能测试它是否是一个List<String>

#### 限制泛型参数类型

  在实现泛型时，您可能希望限制泛型参数，您可以使用 extends 来做到这一点。

  一个常见的用例是，通过使其成为 Object 的子类型来确保类型不可为 null（而不是默认的 Object？）

```dart
class Foo<T extends Object> {
  // Any type provided to Foo for T must be non-nullable.
}
```

  除了Object，你还可以使用`extends`限制泛型参数为其他类型。下面是泛型参数限制为 SomeBaseClass 类型的示例，这样就可以在 T 类型的对象上调用 SomeBaseClass 的成员：

```dart
class Foo<T extends SomeBaseClass> {
  // Implementation goes here...
  String toString() => "Instance of 'Foo<$T>'";
}

class Extender extends SomeBaseClass {...}
```

  使用 SomeBaseClass 或其任何子类作为泛型参数都是可以的：

```dart
var someBaseClassFoo = Foo<SomeBaseClass>();
var extenderFoo = Foo<Extender>();
```

  不指定泛型参数也是可以的

```dart
var foo = Foo();
print(foo); // Instance of 'Foo<SomeBaseClass>'
```

  指定任何非 SomeBaseClass 类型都会导致错误：

```dart
// Error
var foo = Foo<Object>();
```

#### 使用泛型方法

  方法和函数也可以定义泛型

```dart
T first<T>(List<T> ts) {
  // Do some initial work or error checking, then...
  T tmp = ts[0];
  // Do some additional checking or processing...
  return tmp;
}
```

  在这里，泛型类型参数 (<T>) 可以在多个地方使用类型参数 T：

* 在函数返回值中使用 T
* 在函数的参数使用 List<T>
* 在函数中，局部变量使用 T

### 别名

   typedefs 通常称为 类型别名，因为它是用关键字 typedef 声明的，是一种简洁的类型引用方式。下面是一个声明和使用名为 IntList 的类型别名的示例：

```dart
typedef IntList = List<int>;
IntList il = [1, 2, 3];
```

  类型别名也可以使用类型参数

```dart
typedef ListMapper<X> = Map<X, List<X>>;
Map<String, List<String>> m1 = {}; // Verbose.
ListMapper<String> m2 = {}; // Same thing but shorter and clearer.
```

  在大多数情况下，对于函数 建议使用内联函数类型而不是 给函数定义别名。不过，函数定义别名仍然有用：

```dart
typedef Compare<T> = int Function(T a, T b);

int sort(int a, int b) => a - b;

void main() {
  assert(sort is Compare<int>); // True!
}
```

  在 Dart 中，如果要在字段、变量或泛型参数中使用函数类型，你可以为函数类型定义一个 typedef。不过，Dart 支持内联函数类型语法，可以在任何允许类型注解的地方使用：

```dart
class FilteredObservable {
  final bool Function(Event) _predicate;
  final List<void Function(Event)> _observers;

  FilteredObservable(this._predicate, this._observers);

  void Function(Event)? notify(Event event) {
    if (!_predicate(event)) return null;

    void Function(Event)? last;
    for (final observer in _observers) {
      observer(event);
      last = observer;
    }

    return last;
  }
}
```

  如果函数类型特别长或经常使用，那么还是有必要使用 typedef 进行定义。但在大多数情况下，使用者更希望知道函数使用时的真实类型，这样函数类型语法使它们清晰。

### 类和对象

#### 类

  Dart 是一种面向对象的语言，具有类和基于 mixin 的继承。每个对象都是一个类的实例，除了 Null 之外，所有类都是从 Object 派生的，Object类是所有类的父类（超类）。基于 Mixin 的继承意味着，尽管每个类（除了顶层类，Object?）都只有一个超类，但一个类的**body**可以在多个类的层次结构中重复使用。[Extension methods](https://dart.cn/language/extension-methods)是在不改变类或创建子类的情况下为类添加功能的一种方法。[Class modifiers](https://dart.cn/language/class-modifiers)允许你控制库如何对类进行子类型化。

##### 访问类成员

  对象的成员包括函数和数据（分别是方法和实例变量）。调用方法时，是在对象（实例）上调用方法：方法可以访问该对象的函数和数据。

  使用(`.`)访问对象的属性和方法。

```dart
var p = Point(2, 2);

// Get the value of y.
assert(p.y == 2);

// Invoke distanceTo() on p.
double distance = p.distanceTo(Point(4, 4));
```

  使用"?. "代替"."，以避免在变量访问属性时，变量的值为null时出现异常，当变量为null的时候，使用·`?.`访问属性返回的值为null：

```dart
void main() {
  String? str;
    
  // null
  print(str?.length);
}
```

##### 使用构造函数

  您可以使用构造函数创建对象。构造函数名称可以是 ClassName（和类名相同） 或 **ClassName*.*identifier**。例如，以下代码使用 Point() 和 Point.fromJson() 构造函数创建了 Point 对象：

```dart
var p1 = Point(2, 2);
var p2 = Point.fromJson({'x': 1, 'y': 2});
```

  下面的代码具有相同的效果，但在构造函数名称前使用了可选的 new 关键字：

```dart
var p1 = new Point(2, 2);
var p2 = new Point.fromJson({'x': 1, 'y': 2});
```

  有些类提供常量构造函数。要使用常量构造函数创建编译时常量，在构造函数名称前加上 const 关键字：

```dart
var p = const ImmutablePoint(2, 2);
```

  使用类创建两个完全相同的编译时常量，就会产生一个统一的实例：

```dart
var a = const ImmutablePoint(1, 1);
var b = const ImmutablePoint(1, 1);

// true
print(identical(a, b)) // 相同的实例
```

  在**constant context**（常量上下文）中，可以省略构造函数或字面量前的 const。例如，请看这段代码，它创建了一个 const map：

```dart
// 使用太多的 const
const pointAndLine = const {
  'point': const [const ImmutablePoint(0, 0)],
  'line': const [const ImmutablePoint(1, 10), const ImmutablePoint(-2, 11)],
};
```

  除了第一次使用 const 关键字外，可以省略其他所有const关键字

```dart
// Only one const, which establishes the constant context.
const pointAndLine = {
  'point': [ImmutablePoint(0, 0)],
  'line': [ImmutablePoint(1, 10), ImmutablePoint(-2, 11)],
};
```

  如果常量构造函数在常量上下文之外，且调用时不使用常量，则会创建一个非常量对象：

```dart
var a = const ImmutablePoint(1, 1); // Creates a constant
var b = ImmutablePoint(1, 1); // Does NOT create a constant

print(!identical(a, b));  // 不相等
```

##### 获取对象的类型

  要在运行时获取对象的类型，可以使用对象属性 runtimeType，它会返回一个 Type 对象。

```dart
print('The type of a is ${a.runtimeType}');
```

##### 实例成员

  以下是声明实例成员的方法：

```dart
class Point {
  double? x; // Declare instance variable x, initially null.
  double? y; // Declare y, initially null.
  double z = 0; // Declare z, initially 0.
}
```

  使用可以为 null 的类型声明的未初始化实例变量的值为 null。不可为 null 的实例成员必须在声明时初始化。

  所有实例成员都会生成隐式 getter 方法。没有初始化值的**Non-final**实例成员和**late final**实例成员也会生成隐式 setter 方法。有关详细信息，请查看  [Getters and setters](https://dart.cn/language/methods#getters-and-setters)。

```dart
class Point {
  double? x; // Declare instance variable x, initially null.
  double? y; // Declare y, initially null.
}

void main() {
  var point = Point();
  point.x = 4; // Use the setter method for x.
  assert(point.x == 4); // Use the getter method for x.
  assert(point.y == null); // Values default to null.
}
```

  在构造函数之前，设置**non-`late`**实例成员的值时是不能访问this。因此，**non-`late`**实例成员的初始化表达式（在 = 之后）无法访问this。

```dart
double initialX = 1.5;

class Point {
  // OK, can access declarations that do not depend on `this`:
  double? x = initialX;

  // ERROR, can't access `this` in non-`late` initializer:
  double? y = this.x;

  // OK, can access `this` in `late` initializer:
  late double? z = this.x;

  // OK, `this.fieldName` is a parameter declaration, not an expression:
  Point(this.x, this.y);
}
```

  声明为 final 的实例成员只能进行一次赋值操作，请在声明实例成员、使用构造函数参数或使用构造函数的初始化列表时初始化`final`, `non-`late的实例成员：

```dart
class ProfileMark {
  final String name;
  final DateTime start = DateTime.now();

  ProfileMark(this.name);
  ProfileMark.unnamed() : name = '';
}
```

  如果需要在构造函数主体开始后为**final**实例成员赋值，可以使用以下方法之一：

- Use a [factory constructor](https://dart.cn/language/constructors#factory-constructors).
- Use `late final`, but [*be careful:*](https://dart.cn/effective-dart/design#avoid-public-late-final-fields-without-initializers) a `late final` without an initializer adds a setter to the API.

##### 隐式接口

  每个类都隐式定义一个接口，其中包含该类及其实现的其他类（接口）的所有实例成员。如果要创建一个支持类 B 的应用程序接口的类 A，而不继承 B 的 实现类，则类 A 应实现 B 接口。

  一个类通过在 **implements** 关键字实现一个或多个接口。例如

```dart
// A person. The implicit interface contains greet().
class Person {
  // In the interface, but visible only in this library.
  final String _name;

  // Not in the interface, since this is a constructor.
  Person(this._name);

  // In the interface.
  String greet(String who) => 'Hello, $who. I am $_name.';
}

// An implementation of the Person interface.
class Impostor implements Person {
  String get _name => '';

  String greet(String who) => 'Hi $who. Do you know who I am?';
}

String greetBob(Person person) => person.greet('Bob');

void main() {
  print(greetBob(Person('Kathy')));
  print(greetBob(Impostor()));
}
```

  下面是一个指定一个类实现多个接口的例子：

```dart
class Point implements Comparable, Location {...}
```

  如果实现的接口出现重复的成员（如实例成员或方法），那么后实现的接口会覆盖之前实现的接口，如上面的代码中Location接口会覆盖Comparable接口相同的成员和方法。

##### 类的静态变量成员和方法

  使用 static 定义的 成员 和 方法 就是静态成员和静态方法。

```dart
class A {
  static String name = "tom";

  static getName() {
    return name;
  }
}

void main() {
  print(A.name);
  print(A.getName());
}
```

#### 构造函数

  通过创建一个与其类同名的函数来声明一个构造函数。

  使用最常用的构造函数（generative 构造函数）来创建类的新实例，并在必要时[initializing formal parameters](https://dart.cn/language/constructors#initializing-formal-parameters)以实例化任何实例变量：

```dart
class Point {
  double x = 0;
  double y = 0;

  // Generative constructor with initializing formal parameters:
  Point(this.x, this.y);
}
```

  this关键字引用当前的实例

##### Initializing formal parameters（初始化形参）

  Dart 提供了初始化形参的构造函数，以简化将构造函数参数赋值给实例成员的常见情况。

```dart
class Point {
  final double x;
  final double y;
  
  Point(this.x, this.y) {
      this.x = x;
      this.y = y;
  }
}
```

  在构造函数声明中直接使用 this.propertyName，省略方法体。

```dart
class Point {
  final double x;
  final double y;
  
  // 省略方法体
  Point(this.x, this.y);
}
```

  初始化形参的构造函数还可以初始化 非null 或 final 类型的实例成员，这两种成员在创建对象实例时，都必须初始化或提供默认值：

```dart
class Point {
  final double x;
  final double y;
    
  // int z; error：因为 z 不能是 null，没有给默认值 或者 使用构造函数进行初始化
  // final double z; error，因为 z 不能是 null，没有给默认值 或者 使用构造函数进行初始化

  // Sets the x and y instance variables
  // before the constructor body runs.
  Point(this.x, this.y);
}
```

  初始化形参引入的变量是隐式的final变量，并且仅在初始化列表的范围内。

  如果需要执行一些无法在初始化器列表中表达的逻辑，可以创建一个包含该逻辑的工厂构造函数（或静态方法），然后将计算值传递给普通构造函数。

```dart
class Point {
  final double x;
  final double y;
  Point(this.x, this.y);

  Point.cratePoint(): x = 9, y = 11 {
    print(x);
    print(x);
  }
}
```

##### 默认构造函数

  如果不声明构造函数，则会提供一个默认构造函数。默认构造函数没有参数，会调用超类中的无参数构造函数。

##### 构造函数不会被继承

  子类不会从超类继承构造函数。没有声明构造函数的子类只有默认（无参数、无名称）构造函数。

##### Named constructors（具名构造函数）

  使用具名构造函数来实现一个类有多个构造函数，或提供一些额外的功能：

```dart
const double xOrigin = 0;
const double yOrigin = 0;

class Point {
  final double x;
  final double y;

  // Sets the x and y instance variables
  // before the constructor body runs.
  Point(this.x, this.y);

  // 具名构造函数
  Point.origin()
      : x = xOrigin,
        y = yOrigin;
}
```

  请记住，构造函数是不可继承的，这意味着子类不能继承超类的命名构造函数。如果要使用超类中定义的命名构造函数创建子类，就必须在子类中实现该构造函数。

##### 调用父类的构造函数

  默认情况下，子类中的构造函数会调用超类的未命名、无参数构造函数。超类的构造函数会在构造函数主体的开头被调用。如果还使用了初始化器列表，它将在调用超类之前执行。总之，执行顺序如下：

1. initializer list
2. superclass's no-arg constructor
3. main class's no-arg constructor

  如果超类没有未命名的无参数构造函数，则必须手动调用超类中的一个构造函数。请在冒号（:）之后、构造函数主体（如果有）之前指定超类构造函数。

```dart
class Person {
  String? firstName;

  Person.fromJson(Map data) {
    print('in Person');
  }
}

class Employee extends Person {
  // Person does not have a default constructor;
  // you must call super.fromJson().
  Employee.fromJson(super.data) : super.fromJson() {
    print('in Employee');
  }
}

void main() {
  var employee = Employee.fromJson({});
  print(employee);
  // Prints:
  // in Person
  // in Employee
  // Instance of 'Employee'
}
```

  由于超类构造函数的参数会在调用构造函数前进行计算，因此参数可以是一个表达式，如函数调用：

```dart
class Employee extends Person {
  Employee() : super.fromJson(fetchDefaultData());
  // ···
}
```

> 超类构造函数的参数无权访问 this。例如，参数可以调用静态方法，但不能调用实例方法。

##### 父类成员

  为了避免在构造函数的调用父类方法中手动传递每个参数，可以使用父类初始化器参数将参数转发给指定或默认的父类类构造函数。此功能不能用于重定向构造函数。父类初始化器参数的语法和语义与初始化形式参数类似：

```dart
class Vector2d {
  final double x;
  final double y;

  Vector2d(this.x, this.y);
}

class Vector3d extends Vector2d {
  final double z;

  // Forward the x and y parameters to the default super constructor like:
  // Vector3d(final double x, final double y, this.z) : super(x, y);
  Vector3d(super.x, super.y, this.z);
}
```

  如果父类构造函数调用已经有位置参数，父类初始化器参数就不能是位置参数，但它们总是可以命名的：

```dart
class Vector2d {
  // ...

  Vector2d.named({required this.x, required this.y});
}

class Vector3d extends Vector2d {
  // ...

  // Forward the y parameter to the named super constructor like:
  // Vector3d.yzPlane({required double y, required this.z})
  //       : super.named(x: 0, y: y);
  Vector3d.yzPlane({required super.y, required this.z}) : super.named(x: 0);
}
```

##### 初始化列表

  除了调用父类构造函数外，还可以在构造函数运行前初始化实例变量。用逗号分隔初始化变量。

```dart
// Initializer list sets instance variables before
// the constructor body runs.
Point.fromJson(Map<String, double> json)
    : x = json['x']!,
      y = json['y']! {
  print('In Point.fromJson(): ($x, $y)');
}
```

> 初始化列表不能访问 this

  在开发过程中，你可以在初始化列表中使用 **assets** 验证输入。

```dart
Point.withAssert(this.x, this.y) : assert(x >= 0) {
  print('In Point.withAssert(): ($x, $y)');
}
```

  初始化列表是设置 final 属性的方便方法。下面的例子在初始化列表中初始了三个 final 属性。

```dart
import 'dart:math';

class Point {
  final double x;
  final double y;
  final double distanceFromOrigin;

  Point(double x, double y)
      : x = x,
        y = y,
        distanceFromOrigin = sqrt(x * x + y * y);
}

void main() {
  var p = Point(2, 3);
  print(p.distanceFromOrigin);
}
```

##### 重定向构造函数

  有时候一个构造函数的唯一目的是重定向到同一个类的另一个构造函数。一个重定向构造函数的函数体是空的，构造函数的调用在冒号 (:) 后面。

```dart
class Point {
  double x, y;

  // The main constructor for this class.
  Point(this.x, this.y);

  // Delegates to the main constructor.
  Point.alongXAxis(double x) : this(x, 0);
}
```

##### 常量构造函数

  如果你的类生成的对象从不改变，你可以让这些对象变成编译期常量。要想这样，定义一个**常量**构造函数并确保所有实例变量都是 **final** 的。

```dart
class ImmutablePoint {
  static const ImmutablePoint origin = ImmutablePoint(0, 0);

  final double x, y;

  const ImmutablePoint(this.x, this.y);
}
```

  常量构造函数并不总是会创建常量，因为没有用 const 修饰

```dart
var b = ImmutablePoint(1, 1); // Does NOT create a constant
```

##### 构造函数工厂

  当要实现一个不总是创建这个类新实例的构造函数时，请使用 factory 关键字。例如，工厂构造函数可能从缓存中返回一个实例，也可能返回一个子类型的实例。工厂构造函数的另一个作用是初始化列表中无法处理的逻辑来初始化final变量。

  在以下示例中，Logger 工厂构造函数从缓存返回对象，Logger.fromJson 工厂构造函数从 JSON 对象初始化最终变量。

```dart
class Logger {
  final String name;
  bool mute = false;

  // _cache is library-private, thanks to
  // the _ in front of its name.
  static final Map<String, Logger> _cache = <String, Logger>{};

  factory Logger(String name) {
    return _cache.putIfAbsent(name, () => Logger._internal(name));
  }

  factory Logger.fromJson(Map<String, Object> json) {
    return Logger(json['name'].toString());
  }

  Logger._internal(this.name);

  void log(String msg) {
    if (!mute) print(msg);
  }
}
```

> 说明：工厂构造函数无法访问 **this**。

  调用工厂构造函数的方式和其他构造函数一样：

```dart
var logger = Logger('UI');
logger.log('Button clicked');

var logMap = {'name': 'UI'};
var loggerJson = Logger.fromJson(logMap);
```

#### 成员方法

  方法是为对象提供行为的函数。

##### 实例方法（成员方法）

  对象的实例方法可以访问实例成员和this。下面示例中的 distanceTo() 方法就是实例方法的一个例子：

```dart
import 'dart:math';

class Point {
  final double x;
  final double y;

  // Sets the x and y instance variables
  // before the constructor body runs.
  Point(this.x, this.y);

  double distanceTo(Point other) {
    var dx = x - other.x;
    var dy = y - other.y;
    return sqrt(dx * dx + dy * dy);
  }
}
```

##### 重载运算符

  大多数运算符都是具有特殊名称的实例方法。Dart 允许使用以下名称定义运算符：

| `<`   | `>`  | `<=` | `>=` | `==`  | `~`  |
| ----- | ---- | ---- | ---- | ----- | ---- |
| `-`   | `+`  | `/`  | `~/` | `*`   | `%`  |
| `|`   | `ˆ`  | `&`  | `<<` | `>>>` | `>>` |
| `[]=` | `[]` |      |      |       |      |

> 您可能已经注意到，某些运算符（例如 !=）不在名称列表中。这些运算符不是实例方法。他们的行为内置于 Dart 中。

  要声明运算符，先使用内置 **operator** 运算符，然后再使用要定义的运算符。下面的示例定义了向量加法 (+)、减法 (-) 和相等 (==)：

```dart
class Vector {
  final int x, y;

  Vector(this.x, this.y);

  Vector operator +(Vector v) => Vector(x + v.x, y + v.y);
  Vector operator -(Vector v) => Vector(x - v.x, y - v.y);

  @override
  bool operator ==(Object other) =>
      other is Vector && x == other.x && y == other.y;

  @override
  int get hashCode => Object.hash(x, y);
}

void main() {
  final v = Vector(2, 3);
  final w = Vector(2, 2);

  assert(v + w == Vector(4, 5));
  assert(v - w == Vector(0, 1));
}
```

  另一个例子

```dart
class A {
  void operator +(A other) {
    print('+');
  }

  void operator -(A other) {
    print('-');
  }

  void operator *(A other) {
    print('*');
  }

  void operator /(A other) {
    print('/');
  }

  void operator ~/(A other) {
    print('~/');
  }

  void operator %(A other) {}
}
```

##### Getters和setters

  getter和setter是对对象属性进行读写访问的特殊方法。回顾一下，每个实例变量都有一个隐式 getter，如果符合条件，还有一个 setter。你可以通过实现 getters 和 setters 创建额外的属性和额外的操作，使用 **get** 和 **set** 关键词：

```dart
class Rectangle {
  double left, top, width, height;

  Rectangle(this.left, this.top, this.width, this.height);

  // Define two calculated properties: right and bottom.
  double get right => left + width;
  set right(double value) => left = value - width;
  double get bottom => top + height;
  set bottom(double value) => top = value - height;
}

void main() {
  var rect = Rectangle(3, 4, 20, 15);
  print(rect.left == 3);
  rect.right = 12;
  print(rect.left == -8);
}
```

  有了 getters 和 setters，你就可以先使用实例变量，然后再用方法对它们进行封装，所有这一切都不需要修改代码。  

> 无论是否明确定义了getter，自增 (++) 等运算符都会以预期的方式工作。为避免任何意想不到的副作用，运算符只调用一次getter，并将其值保存在临时变量中。

##### 抽象方法

  实例方法、getter 方法和 setter 方法可以是抽象方法，它们定义了一个接口，但由其他类来实现。抽象方法只能存在于抽象类或 Mixin 中。

  要使方法成为抽象方法，请使用分号（;）代替方法体：

```dart
abstract class Doer {
  // Define instance variables and methods...

  void doSomething(); // Define an abstract method.
}

class EffectiveDoer extends Doer {
  void doSomething() {
    // Provide an implementation, so the method is not abstract here...
  }
}
```

#### 继承

  使用 extends 关键字创建子类，使用 super 关键字引用超类：

```dart
class Television {
  void turnOn() {
    _illuminateDisplay();
    _activateIrSensor();
  }
  // ···
}

class SmartTelevision extends Television {
  void turnOn() {
    super.turnOn();
    _bootNetworkInterface();
    _initializeMemory();
    _upgradeApps();
  }
  // ···
}
```

##### Overriding成员（重写成员）

  子类可以覆盖父类的实例方法（包括运算符）、获取器和设置器。您可以使用 @override 注解来表明有意覆盖父类某个成员：

```dart
class Television {
  // ···
  set contrast(int value) {...}
}

class SmartTelevision extends Television {
  @override
  set contrast(num value) {...}
  // ···
}
```

  声明一个重写的方法必须在以下几个方面与被重写的方法相匹配

* 返回类型必须与重写方法的返回类型相同（或为其子类型）。
* 参数类型必须与重写方法的参数类型相同（或为其超类型）。在上例中，SmartTelevision 的 contrast setter 将参数类型从 int 变为超类型 num。
* 如果被重写方法接受 n 个位置参数，那么重写方法也必须接受 n 个位置参数。
* 泛型方法不能覆盖非泛型方法，非泛型方法也不能覆盖泛型方法。

  有时，您可能想缩小方法参数或实例变量的类型。这违反了正常规则，这与向下转换类似，可能会在运行时导致类型错误。不过，如果代码能保证不发生类型错误，缩小类型范围还是可行的。在这种情况下，可以在参数声明中使用[covariant](https://dart.cn/guides/language/sound-problems#the-covariant-keyword)关键字。有关详细信息，请参阅 Dart 语言规范。

```dart
// 编译成功
class Animal {
  void chase(Animal x) { ... }
}

class Mouse extends Animal { ... }

class Cat extends Animal {
  // 使用 covariant 关键字
  @override
  void chase(covariant Mouse x) { ... }
}
```

> 如果重写 ==，则还应重写 Object 的 hashCode getter方法。有关覆盖 == 和 hashCode 的示例，请参阅[Implementing map keys](https://dart.cn/libraries/dart-core#implementing-map-keys)。

##### noSuchMethod()

  重写`noSuchMethod()`方法可以检测出代码是否试图使用不存在的方法或实例成员：

```dart
class A {
  // Unless you override noSuchMethod, using a
  // non-existent member results in a NoSuchMethodError.
  @override
  void noSuchMethod(Invocation invocation) {
    print('You tried to use a non-existent member: '
        '${invocation.memberName}');
  }
}
```

  除非满足以下条件之一，否则无法调用未实现的方法：

* 变量是 dynamic 类型
* 变量的类型定义了未实现的方法（抽象也可以），变量的动态类型实现了与Object类不同的 noSuchMethod() 方法。

#### Mixin（混入）

  Mixin 是一种定义可在多个类层次中重复使用的代码的方法。其目的是复用代码。

  要使用 mixin，请使用 with 关键字，后面跟一个或多个 mixin 名称。下面的示例显示了两个使用了 mixin 的类：

```dart
class Musician extends Performer with Musical {
  // ···
}

class Maestro extends Person with Musical, Aggressive, Demented {
  Maestro(String maestroName) {
    name = maestroName;
    canConduct = true;
  }
}
```

  要定义一个 mixin，请使用 mixin 声明。在极少数情况下，如果需要同时定义一个 mixin 和一个类，可以使用 [`mixin class`](https://dart.cn/language/mixins#class-mixin-or-mixin-class)声明。

  Mixin 和 Mixin Class 不能有 extends 子句，也不能声明任何构造函数。

```dart
mixin Musical {
  bool canPlayPiano = false;
  bool canCompose = false;
  bool canConduct = false;

  void entertainMe() {
    if (canPlayPiano) {
      print('Playing piano');
    } else if (canConduct) {
      print('Waving hands');
    } else {
      print('Humming to self');
    }
  }
}
```

  使用 on 关键字限制 mixin 的使用：

```dart
class Musician {
  // ...
}

mixin MusicalPerformer on Musician {
  // ...
}
class SingerDancer extends Musician with MusicalPerformer {
  // ...
}
```

  在上面代码中，只有继承或实现 `Musician` class  才可以使用 mixin `MusicalPerformer`，因为 `SingerDancer` extends `Musician`，`SingerDancer` 能使用 mixin `MusicalPerformer`.

##### `class`, `mixin`, or `mixin class`?

   mixin 关键字声明定义一个 mixin。class 关键字声明定义一个类。mixin class 关键字声明定义了一个类，该类既可作为普通类使用，也可作为 mixin 使用，名称和类型相同。

  适用于 class 或 mixin 的任何限制同样适用于 mixin class：

* Mixin 不能使用 extends 或 with 关键字，因此 mixin class也不能使用。
* class 不能使用 on 关键字，因此 mixin class也不能使用。

> mixin class 可以有构造函数

##### `abstract mixin class`

  您可以为 **mixin class** 实现与 on 指令类似的行为。让 **mixin class** 成为抽象类，并定义其行为所依赖的抽象方法：

```dart
abstract mixin class Musician {
  // 没有 "on "子句，但有一个抽象方法，其他类型如果要使用（混入或扩展）该方法，就必须定义该方法。
  // 他们想使用（mixin或extends）Musician，就必须定义该抽象方法：
  void playInstrument(String instrumentName);

  void playPiano() {
    playInstrument('Piano');
  }
  void playFlute() {
    playInstrument('Flute');
  }
}

class Virtuoso with Musician { // Use Musician as a mixin
  void playInstrument(String instrumentName) {
    print('Plays the $instrumentName beautifully');
  }  
} 

class Novice extends Musician { // Use Musician as a class
  void playInstrument(String instrumentName) {
    print('Plays the $instrumentName poorly');
  }  
}
```

  通过将 mixin class Musician 声明为抽象类，可以强制任何使用它的类实现抽象方法。

  这类似于 on 指令通过指定接口的超类来确保 mixin 可以访问其依赖的任何接口。

#### 枚举

  枚举类型通常称为枚举，是一种特殊的类，用于表示固定数量的常量值。

>所有枚举都会自动继承 class Enum。枚举类是 sealed （密闭的），这意味着它们不能被子类化、实现、mixin 或以其他方式显式实例化。
>
>抽象类和mixins 可以显式实现或extends class Enum，但除非它们被枚举声明实现或 mixin 到枚举声明中，否则任何对象都不能实现或mixin枚举类。

##### 声明简单枚举

  要声明一个简单的枚举类型，请使用**enum**关键字并列出要枚举的值：

```dart
enum Color { red, green, blue }
```

> 在声明枚举类型时，还可以使用逗号来防止复制粘贴错误。

##### 声明增强型枚举

  Dart 还允许使用**enum**声明关键字来声明具有字段、方法和 const 构造函数的类，这些类仅限于固定数量的已知常量实例。

  要声明增强型枚举，请遵循与普通类类似的语法，但有一些额外的要求：

* 实例变量必须是final变量，包括由mixin添加的变量。
* 所有的构造函数都是常量构造函数
* 构造函数工厂只能返回一个固定的已知枚举实例。
* 由于 枚举 是自动extends class Enum，因此不能extend其他类。
* 不能重写index、hashCode()和相等运算符 ==。
* 不能在枚举中声明名为 values 的成员，因为它会与自动生成的 getter.冲突。
* 必须在声明的开头声明枚举的所有实例，而且必须至少声明一个实例。

  增强型枚举中的实例方法可以使用它来引用当前的枚举值。

  下面是一个示例，它声明了一个具有多个实例、实例变量、getter和实现接口的增强型枚举：

```dart
enum Vehicle implements Comparable<Vehicle> {
  car(tires: 4, passengers: 5, carbonPerKilometer: 400),
  bus(tires: 6, passengers: 50, carbonPerKilometer: 800),
  bicycle(tires: 2, passengers: 1, carbonPerKilometer: 0);

  const Vehicle({
    required this.tires,
    required this.passengers,
    required this.carbonPerKilometer,
  });

  final int tires;
  final int passengers;
  final int carbonPerKilometer;

  int get carbonFootprint => (carbonPerKilometer / passengers).round();

  bool get isTwoWheeled => this == Vehicle.bicycle;

  @override
  int compareTo(Vehicle other) => carbonFootprint - other.carbonFootprint;
}
```

##### 使用枚举

  像访问其他静态变量一样访问枚举值：

```dart
final favoriteColor = Color.blue;
if (favoriteColor == Color.blue) {
  print('Your favorite color is blue!');
}
```

  枚举中的每个值都有一个索引获取器，用于返回该值在枚举声明中的零基位置。例如，第一个值的索引为 0，第二个值的索引为 1。

```dart
assert(Color.red.index == 0);
assert(Color.green.index == 1);
assert(Color.blue.index == 2);
```

  要获取所有枚举值的List，请使用枚举的 values 属性。

```dart
List<Color> colors = Color.values;
assert(colors[2] == Color.blue);
```

  您可以在 switch 语句中使用枚举，如果您没有处理枚举的所有值，就会收到警告：

```dart
var aColor = Color.blue;

switch (aColor) {
  case Color.red:
    print('Red as roses!');
  case Color.green:
    print('Green as grass!');
  default: // Without this, you see a WARNING.
    print(aColor); // 'Color.blue'
}
```

  如果需要访问枚举值的名称，如 Color.blue 中的 "blue"，请使用 .name 属性：

```dart
print(Color.blue.name); // 'blue'
```

  您可以像访问普通对象一样访问枚举值的成员：

```dart
print(Vehicle.car.carbonFootprint);
```

#### Extension 方法

  扩展方法为现有库添加功能。你可能会在不知不觉中使用扩展方法。例如，当你在集成开发环境中使用代码自动补全时，它会建议你在使用常规方法的同时使用扩展方法。

  当您使用别人的 API 或 实现 一个经常使用的库时，更改库里面的 API 通常是不可能的。但您可能仍想添加一些功能，这时就可以使用 扩展方法。

  例如，考虑以下将字符串解析为整数的代码：

```dart
int.parse('42')
```

  如果将该功能放在 String 上，可能会更简洁，也更容易使用：

```dart
'42'.parseInt()
```

  要启用该代码，可以导入一个包含 String 类扩展的库：

```dart
import 'string_apis.dart';
// ···
print('42'.parseInt()); //  使用一个扩展方法.
```

  extension 不仅可以扩展方法，还可以扩展其他成员，如 getter、setter 和运算符。此外，extension 还可以有名称，这在出现 API 冲突时很有帮助。下面是使用对字符串进行操作的扩展（名为 NumberParsing）实现扩展方法 parseInt() 的过程：

```dart
extension NumberParsing on String {
  int parseInt() {
    return int.parse(this);
  }
  // ···
}
```

  上面代码扩展了内置String类的功能。

> extension 和 on 关键字一起使用

##### 使用 extension 方法

  与所有 Dart 代码一样，扩展方法也在库中。您已经知道如何使用扩展方法--只需导入它所在的库，然后像使用普通方法一样使用它：

```dart
// Import a library that contains an extension on String.
import 'string_apis.dart';
// ···
print('42'.padLeft(5)); // Use a String method.
print('42'.parseInt()); // Use an extension method.
```

  这就是使用extension 方法通常需要了解的全部内容。在编写代码时，您可能还需要了解extension 方法如何依赖于静态类型（而不是动态类型），以及如何解决 API 冲突。

##### 静态类型和动态类型

  不能在动态类型变量上使用扩展方法。例如，以下代码会导致运行时异常：

```dart
dynamic d = '2';
print(d.parseInt()); // Runtime exception: NoSuchMethodError
```

  扩展方法确实可以使用 Dart 的类型推断。下面的代码没有问题，因为变量 v 被推断为 String 类型：

```dart
var v = '2';
print(v.parseInt()); // Output: 2
```

  dynamic 不起作用的原因是，扩展方法是针对变量的类型进行解析的。由于扩展方法是静态解析的，因此它们与调用静态函数一样快。

##### API 冲突

  如果扩展成员与接口或其他扩展成员发生冲突，你有几种方法解决。

  一种方法是改变导入冲突扩展的方式，使用显示或隐藏来限制暴露的 API：

```dart
// Defines the String extension method parseInt().
import 'string_apis.dart';

// Also defines parseInt(), but hiding NumberParsing2
// hides that extension method.
import 'string_apis_2.dart' hide NumberParsing2;

// ···
// Uses the parseInt() defined in 'string_apis.dart'.
print('42'.parseInt());
```

  另一种方法是显式的使用 extension 名称，这样代码看起来就好像 extension 是一个封装类：

```dart
// 两个库都定义了包含 parseInt() 的 String extension、
// extension名不同。
import 'string_apis.dart'; // Contains NumberParsing extension.
import 'string_apis_2.dart'; // Contains NumberParsing2 extension.

// ···
// print('42'.parseInt()); // Doesn't work.
print(NumberParsing('42').parseInt());
print(NumberParsing2('42').parseInt());
```

  如果两个扩展名相同，则可能需要使用 **as** 给包一个别名：

```dart
// Both libraries define extensions named NumberParsing
// that contain the extension method parseInt(). One NumberParsing
// extension (in 'string_apis_3.dart') also defines parseNum().
import 'string_apis.dart';
import 'string_apis_3.dart' as rad;

// ···
// print('42'.parseInt()); // Doesn't work.

// Use the ParseNumbers extension from string_apis.dart.
print(NumberParsing('42').parseInt());

// Use the ParseNumbers extension from string_apis_3.dart.
print(rad.NumberParsing('42').parseInt());

// Only string_apis_3.dart has parseNum().
print('42'.parseNum());
```

  上面代码中对于同名的 extension 方法，在导入包时给包起一个别名，如上面 `import 'string_apis_3.dart' as rad;`，**as**关键字在导入一个包时可以给这个包起一个别名。

  调用别名包的时候需要加上前缀，如：`rad.NumberParsing('42').parseInt()`

##### 创建扩展方法

  使用以下语法创建扩展方法：

```dart
extension <extension name>? on <type> {
  (<member definition>)*
}
```

  例如，您可以在 String 类上实现扩展，添加一些额外功能：

```dart
extension NumberParsing on String {
  int parseInt() {
    return int.parse(this);
  }

  double parseDouble() {
    return double.parse(this);
  }
}
```

  扩展的成员可以是方法、getter、setter或运算符。扩展还可以有静态成员和静态方法。要访问扩展声明之外的静态成员，可以像类成员和方法一样，通过声明名称调用它们。

```dart
extension StringExtension on String {
  static void printInfo() => print("访问StringExtension的静态方法");
}

void main() {
  StringExtension.printInfo();
}
```

##### 没有名字的 extensions

  在声明extensions时，可以省略名称。未命名的extensions只在声明它们的库中可见。由于它们没有名称，因此无法显式解决 API 冲突。

```dart
extension on String {
  bool get isBlank => trim().isEmpty;
}
```

```dart
extension on String {
  bool get isBlank => trim().isEmpty;
}

void main() {
  var str = "     ";

  print(str.isBlank);
}
```

> 您只能在声明 **extension** 中调用 没有名字 的 **extension** 的静态成员。
>
> ```dart
> extension on String {
>   void printAInfo() {
>     A();
>   }
> 
>   static void A() {
>     print("A");
>   }
> }
> 
> 
> void main() {
>   var str = "";
>   str.printAInfo();
> }
> ```

##### 创建通用扩展（使用泛型 extension）

  Extensions  可以有通用类型参数。例如，下面的代码用  extension 扩展了内置的 List<T> 类型的  一个getter、一个运算符和一个方法：

```dart
extension MyFancyList<T> on List<T> {
  int get doubleLength => length * 2;
  List<T> operator -() => reversed.toList();
  List<List<T>> split(int at) => [sublist(0, at), sublist(at)];
}
```

  dart 会根据创建 List 的类型推断出 T。

#### 扩展类型

  扩展的类型是一种编译时类型，用不同的静态接口 "包装 "现有类型。扩展类型是静态 JS 互操作的主要组成部分，因为它们可以轻松修改现有类型的接口（这对任何类型的互操作都至关重要），而无需承担实际封装的成本。如果你学过TS或go，上面所说的情况应该是类型别名。

  扩展类型对底层对象可用的运算符（或接口）进行约束。在定义扩展类型的接口时，你可以选择复用表示类型（representation type）的某些成员、省略其他成员、替换其他成员或添加新功能。

  下面的示例封装了 int 类型，创建了一个扩展类型，只允许对 ID 编号进行合理的操作：

```dart
extension type IdNumber(int id) {
  // Wraps the 'int' type's '<' operator:
  operator <(IdNumber other) => id < other.id;
  // Doesn't declare the '+' operator, for example,
  // because addition does not make sense for ID numbers.
}

void main() {
  // Without the discipline of an extension type,
  // 'int' exposes ID numbers to unsafe operations:
  int myUnsafeId = 42424242;
  myUnsafeId = myUnsafeId + 10; // This works, but shouldn't be allowed for IDs.

  var safeId = IdNumber(42424242);
  safeId + 10; // Compile-time error: No '+' operator.
  myUnsafeId = safeId; // Compile-time error: Wrong type.
  myUnsafeId = safeId as int; // OK: Run-time cast to representation type.
  safeId < IdNumber(42424241); // OK: Uses wrapped '<' operator.
}
```

> 扩展类型的作用与封装类相同，但不需要创建额外的运行时对象，而当需要封装大量对象时，创建额外的运行时对象的成本会很高。由于扩展类型是只静态的，并在运行时编译，因此基本上是零成本。
>
> 扩展方法（也称为 "扩展"）是一种静态抽象，与扩展类型类似。不过，扩展方法直接为其底层类型的每个实例添加功能。扩展类型则不同；扩展类型的接口只适用于静态类型为该扩展类型的表达式。默认情况下，它们与底层类型的接口是不同的。

##### 语法

###### 声明

  定义一个扩展类型使用**extension type**关键字和扩展类型名称，然后在括号中输入表示类型声明：

```dart
extension type E(int i) {
  // Define set of operations.
}
```

  上面代码 表示类型为 `(int i)` ，指定扩展类型 E 的底层类型为 int，并且对表示对象的引用命名为 ：

* 表示对象有一个隐式getter，以表示类型作为返回类型：**int get i**。
* 隐式构造函数：**`E(int i) : i = i`.**

  表示对象允许 extension type 访问底层类型的对象。该对象位于extension type主体的范围内，可以使用其名称作为 getter 对其进行访问：

* 在 extension type body 中使用 **i**（或在构造函数中使用 **this.i**）

  ```dart
  extension type E(int i) {
    // this.i.toString().length 或 i.toString().length
    int get Elength => this.i.toString().length;
  }
  
  void main() {
    var num = E(123456);
    print(num.Elength);
  }
  ```

* 外部使用 **e.i** （这里是实例）进行访问，其中 e 的类型是 extension type （扩展类型）E

  ```dart
  extension type E(int i) {
    // Define set of operations.
    int get Elength => this.i.toString().length;
  }
  
  void main() {
    var num = E(-123456);
  
    // true
    print(num == num.i);
    // 123456
    print(num.i.abs());
  }
  ```

  声明 Extension type 还可以使用泛型

```dart
extension type E<T>(List<T> elements) {
  // ...
}
```

###### 构造器

  您可以选择在 Extension type 中声明构造函数。 Extension type 本身就是一个隐式构造函数，因此默认情况下会取代扩展类型的未命名构造函数。任何非重定向 generative 构造函数都必须在初始化器列表或形式参数中使用 **this.i** 表示对象的实例变量。

```dart
extension type E(int i) {
  E.n(this.i);
  E.m(int j, String foo) : i = j + foo.length;
}

void main() {
  E(4); // 隐式构造函数.
  E.n(3); // 具名构造函数.
  E.m(5, "Hello!"); // 具名构造函数 和 附加的参数.
}
```

  或者，你也可以为构造函数命名，同时也可以使用未命名的构造函数：

```dart
extension type const E._(int it) {
  E(): this._(42);
  E.otherName(this.it);
}

void main2() {
  E();
  const E._(2);
  E.otherName(3);
}
```

  您还可以使用与类相同的私有构造函数语法，**_** （**下划线**）来封装构造函数，而不只是定义一个新的构造函数。例如，如果您只想让客户端用字符串构造 E，即使底层类型是 int：

```dart
extension type E._(int i) {
  E.fromString(String foo) : i = int.parse(foo);
}
```

  您还可以声明forwarding generative constructors或工厂构造函数（它们也可以转发到子扩展类型的构造函数）。

###### 成员

  在扩展类型中声明成员，定义其接口的方法与定义类成员的方法相同。扩展类型成员可以是方法、getter、setter或运算符（不允许使用non-[`external`](https://dart.cn/language/functions#external)实例成员和抽象成员）：

```dart
extension type NumberE(int value) {
  // Operator:
  NumberE operator +(NumberE other) =>
      NumberE(value + other.value);
  // Getter:
  NumberE get myNum => this;
  // Method:
  bool isValid() => !value.isNegative;
}
```

  默认情况下，表示类型的接口成员不是扩展类型的接口成员。要在扩展类型中使用表示类型的某个成员，必须在扩展类型定义中为其编写声明，如 NumberE 中的运算符 +。您还可以定义与表示类型无关的新成员，如 i getter 和 isValid 方法。

###### Implements

  您可以选择使用 implements 子句：

* 在扩展类型上引入子类型关系
* 将表示对象的成员添加到扩展类型接口中。

  implements 子句引入了扩展方法与其 on 类型之间的适用性关系。适用于超类型的成员也适用于子类型，除非子类型有一个具有相同成员名称的声明。

扩展类型只能实现：

* **Its representation type**。这使得扩展类型可以隐式地使用表示类型的所有成员。

  ```dart
  extension type NumberI(int i) implements int{
    // 'NumberI' can invoke all members of 'int',
    // plus anything else it declares here.
  }
  ```

* **A supertype of its representation type**. 这使得 **supertype** 的成员可用，而所有成员不一定是representation type的。

  ```dart
  extension type Sequence<T>(List<T> _) implements Iterable<T> {
    // Better operations than List.
  }
  
  extension type Id(int _id) implements Object {
    // Makes the extension type non-nullable.
    static Id? tryParse(String source) => int.tryParse(source) as Id?;
  }
  ```

* **Another extension type**。在同一 representation type 上有效。这样就可以在多个扩展类型中重复使用操作（类似于多重继承）。

  ```dart
  extension type const Opt<T>._(({T value})? _) { 
    const factory Opt(T value) = Val<T>;
    const factory Opt.none() = Non<T>;
  }
  extension type const Val<T>._(({T value}) _) implements Opt<T> { 
    const Val(T value) : this._((value: value));
    T get value => _.value;
  }
  extension type const Non<T>._(Null _) implements Opt<Never> {
    const Non() : this._(null);
  }
  ```

##### 使用

  要使用扩展类型，创建实例的方法与类相同：调用构造函数：

```dart
extension type NumberE(int value) {
  NumberE operator +(NumberE other) =>
      NumberE(value + other.value);

  NumberE get next => NumberE(value + 1);
  bool isValid() => !value.isNegative;
}

void testE() { 
  var num = NumberE(1);
}
```

  然后，就可以像调用类对象的方法一样调用 extension type 对象上的方法。

  扩展类型有两种同样有效但却大相径庭的核心用例：：

* 为现有类型提供扩展接口。
* 为现有类型提供不同的接口。

###### Provide an *extended* interface to an existing type

  当扩展类型实现了它的表示类型时，你可以认为它是 "透明的"，因为它允许扩展类型 "看到 "底层类型。

```dart
extension type NumberT(int value) implements int {
  // Doesn't explicitly declare any members of 'int'.
  NumberT get i => this;
}

void main () {
  // All OK: Transparency allows invoking `int` members on the extension type:
  var v1 = NumberT(1); // v1 type: NumberT
  int v2 = NumberT(2); // v2 type: int
  var v3 = v1.i - v1;  // v3 type: int
  var v4 = v2 + v1; // v4 type: int
  var v5 = 2 + v1; // v5 type: int
  // Error: Extension type interface is not available to representation type
  // v2 是 int 类型
  v2.i;
}
```

###### Provide a *different* interface to an existing type

  不透明的扩展类型（不实现其表示类型）被静态地视为一种全新的类型，与其表示类型截然不同。你不能把它赋值给它的表示类型，它也不会公开其表示类型的成员。

  例如，我们在 "使用 "部分声明了 NumberE 扩展类型：

```dart
extension type NumberE(int value) {
  NumberE operator +(NumberE other) =>
      NumberE(value + other.value);

  NumberE get next => NumberE(value + 1);
  bool isValid() => !value.isNegative;
}

void testE() { 
  var num1 = NumberE(1);
  int num2 = NumberE(2); // Error: Can't assign 'NumberE' to 'int'.
  
  num1.isValid(); // OK: Extension member invocation.
  num1.isNegative(); // Error: 'NumberE' does not define 'int' member 'isNegative'.
  
  var sum1 = num1 + num1; // OK: 'NumberE' defines '+'.
  var diff1 = num1 - num1; // Error: 'NumberE' does not define 'int' member '-'.
  var diff2 = num1.value - 2; // OK: Can access representation object with reference.
  var sum2 = num1 + 2; // Error: Can't assign 'int' to parameter type 'NumberE'. 
  
  List<NumberE> numbers = [
    NumberE(1), 
    num1.next, // OK: 'next' getter returns type 'NumberE'.
    1, // Error: Can't assign 'int' element to list type 'NumberE'.
  ];
}
```

  您可以使用扩展类型来替换现有类型的接口。这样，您就可以根据新类型的约束条件（如介绍中的 IdNumber 示例）来建立一个合理的接口模型，同时还可以从简单的预定义类型（如 int）的性能和便利性中获益。

  这种用例最接近于封装类的完全封装（但实际上只是一种受保护的抽象）。

#### callable 对象（可调用对象）

  实现 call() 方法可以让类的实例像函数一样被调用。

  任何定义了`call()`方法的类都允许该类的实例像函数一样被调用。`call()`方法与普通函数具有相同的功能，如参数和返回类型。

  在下面的示例中，WannabeFunction 类定义了一个 call() 函数，该函数接收三个字符串并将它们连接起来，每个字符串之间用空格隔开，并加上一个感叹号。

```dart
class WannabeFunction {
  String call(String a, String b, String c) => '$a $b $c!';
}

var wf = WannabeFunction();
var out = wf('Hi', 'there,', 'gang');

void main() => print(out);
```

### 类型修饰符

  一个类或 mixin 如何使用类型修饰符，both [from within its own library](https://dart.cn/language/class-modifiers#abstract), and from outside the library where it's defined.

  修饰关键字位于类或混合体声明之前。例如，编写 abstract class（抽象类）就定义了一个抽象类。可以出现在类声明前的修饰符包括：

- `abstract`
- `base`
- `final`
- `interface`
- `sealed`
- [`mixin`](https://dart.cn/language/mixins#class-mixin-or-mixin-class)

  只有 base 修饰符可以出现在 mixin 声明之前。其他修饰符不适用于其他声明，如`enum`, `typedef`, `extension`, or `extension type`.。

  在决定是否使用类修饰符时，要考虑类的预期用途，以及类需要依赖哪些行为。

#### 不使用修饰符

  想要不受限制地从任何库中使用构造函数或子类，请使用不带修饰符的 class 或 mixin 声明。默认情况下，您可以：

* 使用  [Construct ](https://dart.cn/language/constructors) 构建类的新实例
* 创建一个子类 [Extend](https://dart.cn/language/extend)
* [Implement](https://dart.cn/language/classes#implicit-interfaces) 一个类或接口
* 混入（[Mix in](https://dart.cn/language/mixins)）一个 mixin 或 mixin 类。

#### `abstract`

  使用 `abstract` 定义一个抽象类，抽象类不能被实例化，无论是在哪个库。抽象类通常有抽象方法。

```dart
abstract class Vehicle {
  void moveForward(int meters);
}
```

  抽象方法只有返回值类型和参数类型，没有方法体

```dart
import 'a.dart';

// Error: 不能被实例化.
Vehicle myVehicle = Vehicle();

// 能够 extended.
class Car extends Vehicle {
  int passengers = 4;
  // ···
}

// 能够被 implemented.
class MockVehicle implements Vehicle {
  @override
  void moveForward(int meters) {
    // ...
  }
}
```

  如果您希望抽象类看起来是可实例化的，请定义一个工厂构造函数（[factory constructor](https://dart.cn/language/constructors#factory-constructors)）。

```dart
abstract class Logger {
  // 抽象方法
  void log(String message);

  // 抽象类可以有工厂构造函数
  factory Logger.fromJson(Map<String, dynamic> json) {
    // 这里不会创建Logger的实例，而是返回一个Logger的子类实例
    // 假设我们有一个名为ConcreteLogger的子类
    return ConcreteLogger.fromJson(json);
  }
}

// 具体的实现类
class ConcreteLogger implements Logger {
  // 实现log方法
  @override
  void log(String message) {
    print('Logging: $message');
  }

  // 从JSON创建ConcreteLogger的工厂构造函数
  static ConcreteLogger fromJson(Map<String, dynamic> json) {
    // 从json数据中解析并初始化ConcreteLogger
    // ...
    return ConcreteLogger();
  }
}

void main() {
  var log = Logger.fromJson({"name": "tom"});
  log.log("hello");
}
```

#### `base`

  强制一个继承类或 mixin 接口使用base修饰符，base修饰符的作用就是这个类只能在自己的文件（库）中被实现，其他的文件（库）不能实现这个 base class，这就保证了：

* 每当创建一个 base class 类的实例时，都会调用 base class 的构造函数。
* 所有已实现的私有成员都存在于子类中
* 基类中新实现的成员不会破坏子类，因为所有子类都继承了新成员。
  * 除非子类型已经声明了一个具有相同名称和不兼容签名的成员，否则这种情况是正确的。

  实现或继承 base class 的任何类都必须使用 base、final 或 sealed 其中一个修饰符。这样可以防止外部库破坏base类。

```dart
// a.dart
base class Vehicle {
  void moveForward(int meters) {
    // ...
  }
}
```

```dart
// b.dart
import 'a.dart';

// Can be constructed.
Vehicle myVehicle = Vehicle();

// Can be extended.
base class Car extends Vehicle {
  int passengers = 4;
  // ...
}

// ERROR: base 类不能在外部库被实现
base class MockVehicle implements Vehicle {
  @override
  void moveForward() {
    // ...
  }
}
```

#### `interface`

  要定义接口，请使用 **interface** 修饰符。定义接口本身之外的库可以实现该接口，但不能继承接口。这就保证了：

* 当该类的一个实例方法调用另一个实例方法时，总是会调用同一库中已知方法的实现。
* 其他库无法覆盖接口类自己的方法，而接口类自己的方法以后可能会以意想不到的方式调用这些方法。这就减少了 [fragile base class problem](https://en.wikipedia.org/wiki/Fragile_base_class)。

> **interface class 可以被实例化**

```dart
// a.dart
interface class Vehicle {
  void moveForward(int meters) {
    // ...
  }
}
```

```dart
// b.dart
import 'a.dart';

// Can be constructed.
Vehicle myVehicle = Vehicle();

// ERROR: Can't be inherited.
class Car extends Vehicle {
  int passengers = 4;
  // ...
}

// Can be implemented.
class MockVehicle implements Vehicle {
  @override
  void moveForward(int meters) {
    // ...
  }
}
```

#### `abstract interface`

  `interface`修饰符最常用于定义纯接口。将`interface`修饰符和`abstract`修饰符结合起来，就可以定义一个`abstract interface`类。

  与接口类一样，其他库可以实现但不能继承`abstract interface`类。与抽象类一样，`abstract interface`类可以有抽象成员，但是不能被实例化。

#### `final`

  要关闭 **type hierarchy**（类继承关系），使用 final 修饰符。这可以阻止其他库继承和实现 final 类。这保证了：

* 你可以安全的添加渐进式的API
* 您可以调用实例方法，因为您知道这些方法不会子类覆盖。

  final 类可以在同一个库中被 继承 或 实现 。final 修饰符包含 base 的效果，因此任何子类也必须标记为 base、final 或 sealed。

```dart
// a.dart
final class Vehicle {
  void moveForward(int meters) {
    // ...
  }
}
```

```dart
// b.dart
import 'a.dart';

// Can be constructed.
Vehicle myVehicle = Vehicle();

// ERROR: Can't be inherited.
class Car extends Vehicle {
  int passengers = 4;
  // ...
}

class MockVehicle implements Vehicle {
  // ERROR: Can't be implemented.
  @override
  void moveForward(int meters) {
    // ...
  }
}
```

#### `sealed`

  创建一个已知的、可枚举的子类型集合，可以使用`sealed`修饰符。这使得你能够创建一个覆盖这些子类型的switch语句，并且编译器会静态地确保该switch是 [*exhaustive*](https://dart.cn/language/branches#exhaustiveness-checking).（详尽）的。

  sealed 修饰符可防止类在自身库之外被 继承或实现 。sealed 类是隐式的抽象类。

* 不能被实例化
* 它们可以有工厂构造函数。
* 它们可以定义构造函数供子类使用。

  然而，sealed 类的子类并不是隐式抽象类

  编译器知道所有子类型，因为它们只能存在于同一个库中。这使得编译器能够在`switch`语句没有完全处理所有可能的子类型情况时提醒你：

```dart
sealed class Vehicle {}

class Car extends Vehicle {}

class Truck implements Vehicle {}

class Bicycle extends Vehicle {}

// ERROR: Can't be instantiated.
Vehicle myVehicle = Vehicle();

// Subclasses can be instantiated.
Vehicle myCar = Car();

String getVehicleSound(Vehicle vehicle) {
  // ERROR: The switch 缺少 Bicycle 子类型或 default case。
  return switch (vehicle) {
    Car() => 'vroom',
    Truck() => 'VROOOOMM',
  };
}
```

  如果你不希望 switch 列出所有的可能，或者希望在以后添加子类型时不破坏API，可以使用`final`修饰符。要深入了解`sealed`与`final`的比较，请阅读有关[`sealed` versus `final`](https://dart.cn/language/class-modifiers-for-apis#sealed-versus-final)的详细对比资料。

#### Combining modifiers（组合修饰符）

  你可以组合一些修饰符来实现分层限制。类声明可以按照以下顺序进行：

* **Abstract** (`可选的`): 如果类是抽象类，表示它不能被实例化，通常用作其他类的基类，定义一些抽象方法（没有实现的方法）供子类实现。
* **base**、**interface**、**final** 或 **sealed** 中的一种（`4中都可选`），用于描述对该类对外库子类的限制。
* **Mixin** (`可选`): 用于声明类实现了混合类型（mixin），混合类型允许类可以使用 mixin 变量和方法，而不需要直接继承
* **class**：声明一个类

  不能将某些修饰词组合在一起，因为它们相互矛盾、多余或相互排斥：

* **abstract**` 和 `**sealed**：因为 sealed 类是隐式抽象类
* **`interface`**, **`final`** , **`sealed`** 和**`mixin`**：这些修饰符阻止类被 mix in

### 并发

  Dart 中的并发编程指的是异步 API（例如 Future 和 Stream）和*isolates*（可以将进程移动到不同的内核上）

  所有 Dart 代码都在 `isolates` 中运行，从默认的主 `isolates` 开始，然后扩展到您显式创建的任何后续 `isolates` 。当你创建一个新的 `isolates` 时，它有自己的内存和自己的事件循环。事件循环使异步和并发编程在 Dart 中成为可能。

#### 事件循环

  Dart中事件循环和JavaScript的一致。

  Dart 运行时的模式是基于事件循环。事件循环负责执行程序代码、收集和处理事件等。

  当应用程序运行时，所有事件都会被添加到一个队列，称为事件队列。事件可以是重新绘制UI界面的请求，也可以是用户的轻触和按键行为，还可以是磁盘的 I/O。由于应用程序无法预测事件发生的先后顺序，因此事件循环会按照队列顺序逐一处理事件。

![A figure showing events being fed, one by one, into the event loop](https://dart.cn/assets/img/language/concurrency/event-loop.png)

  事件循环的功能类似于这段代码：

```dart
while (eventQueue.waitForEvent()) {
  eventQueue.processNextEvent();
}
```

  这个示例的事件循环是同步的并且在单线程上运行。然而，大多数 Dart 应用程序需要同时做多件事情。例如，客户端应用程序可能需要执行 HTTP 请求，同时还要监听用户点击按钮。为了处理这种情况，Dart 提供了许多异步 API，如 Futures、Streams 和 async-await。这些 API 都是围绕事件循环构建的。

  例如，考虑发出网络请求：

```dart
http.get('https://example.com').then((response) {
  if (response.statusCode == 200) {
    print('Success!')'
  }  
}
```

  当这段代码到达事件循环时，它会立即调用 `http.get()`，并返回一个 Future。它还会告诉事件循环保留 `then()` 方法中的回调函数，直到 HTTP 请求解析为止。解析完成后，它将执行回调函数，并将请求结果作为参数传递给回调函数。

![Figure showing async events being added to an event loop and holding onto a callback to execute later .](https://dart.cn/assets/img/language/concurrency/async-event-loop.png)

  在 Dart 中，事件循环处理所有其他异步事件（如 Stream 对象）的方式通常也是这种模式。

  和浏览器的事件循环是一致的。

#### 异步编程

##### Futures

  Future 表示异步操作的结果，最终结果是一个值或一个错误。

  在下面示例代码中，Future<String> 表示返回值类型最终提供一个字符串值（或错误）的承诺。

```dart
Future<String> _readFileAsync(String filename) {
  final file = File(filename);

  // .readAsString() returns a Future.
  // .then() registers a callback to be executed when `readAsString` resolves.
  return file.readAsString().then((contents) {
    return contents.trim();
  });
}
```

  有点像 Javascript ES6 的 promise，可能就API的名称不同。

##### async-await 语法

  async 和 await 关键字为定义异步函数和使用其结果提供了一种声明式方法。

  下面是一些同步代码的示例，这些代码在等待文件 I/O 时会阻塞：

```dart
const String filename = 'with_keys.json';

void main() {
  // Read some data.
  final fileData = _readFileSync();
  final jsonData = jsonDecode(fileData);

  // Use that data.
  print('Number of JSON keys: ${jsonData.length}');
}

String _readFileSync() {
  final file = File(filename);
  // 同步 读取文件
  final contents = file.readAsStringSync();
  return contents.trim();
}
```

  下面是类似的代码，但做了修改，使其成为异步代码：

```dart
const String filename = 'with_keys.json';

void main() async {
  // Read some data.
  final fileData = await _readFileAsync();
  final jsonData = jsonDecode(fileData);

  // Use that data.
  print('Number of JSON keys: ${jsonData.length}');
}

Future<String> _readFileAsync() async {
  final file = File(filename);
  final contents = await file.readAsString();
  return contents.trim();
}
```

  main()函数在 _readFileAsync()函数前面使用了 await 关键字，以便让其他 Dart 代码（如事件处理程序）在原生代码（文件 I/O）执行时使用 CPU。使用 await 还可以将 _readFileAsync() 返回的 Future<String> 转换为字符串。因此，contents 变量具有隐式字符串类型。

> wait 关键字仅适用于函数体之前具有 async 的函数。

  如下图所示，当 readAsString() 在 Dart 运行时或操作系统中执行非 Dart 代码时，Dart 代码会暂停。一旦 readAsString() 返回一个值，Dart 代码就会恢复执行。

![Flowchart-like figure showing app code executing from start to exit, waiting for native I/O in between](https://dart.cn/assets/img/language/concurrency/basics-await.png)

  和 JavaScript ES6 的 async-await 一样用法，并且也是一个语法糖

##### Streams

  Dart 还支持流形式的异步代码。Streams  在 将来一段时间重复提供值。 Stream<int> 类型承诺一段时间内提供一系列 int 值。

  在以下示例中，使用 Stream.periodic 创建的流每秒重复输出一个新的 int 值。

```dart
Stream<int> stream = Stream.periodic(const Duration(seconds: 1), (i) => i * i);
```

###### await-for and yield

  Await-for 是 for 循环的一种类型，它在循环的每次后续迭代中都会执行新值。换句话说，它用于对流进行 "循环"。在本例中，当作为参数的流中出现新值时，函数 sumStream 将输出新值。在返回值流的函数中，使用 yield 关键字而不是 return。

```dart
Stream<int> sumStream(Stream<int> stream) async* {
  var sum = 0;
  await for (final value in stream) {
    yield sum += value;
  }
}
```

#### Isolates

  除了异步 API 之外，Dart 还通过 isolates 支持并发。大多数现代设备都有多核 CPU。为了利用多核优势，开发人员有时会使用共享内存线程并发运行。不过，共享状态并发容易出错，而且会导致代码复杂。

  与线程不同，所有 Dart 代码都在  isolates  内运行。使用 isolates ，您的 Dart 代码可以同时执行多个独立任务。就像线程或进程，但每个 isolates  都有自己的内存和运行事件循环的单线程。

  每个 isolates  都有自己的全局字段，确保 isolates 无法访问其他 isolates 中的任何状态。 isolates 之间只能通过消息传递进行通信。 isolates 之间不共享状态意味着 Dart 不会出现互斥、锁和数据竞争等复杂的并发问题。尽管如此， isolates 并不能完全避免数据竞争。有关此并发模型的更多信息，请阅读 [Actor model](https://en.wikipedia.org/wiki/Actor_model)。

  使用  isolates ，您的 Dart 代码可以同时执行多个独立任务，如果有额外的处理器内核，还可以使用它们。 isolates 就像线程或进程，但每个 isolates 都有自己的内存和运行事件循环的单线程。

> ### Platform note
>
> 只有  [Dart Native ](https://dart.cn/overview#platform) 平台实现了 isolates 。要了解有关 Dart Web 平台的更多信息，请参阅[Concurrency on the web](https://dart.cn/language/concurrency#concurrency-on-the-web)部分

##### mian isolates 

  在大多数情况下，您根本不需要考虑 isolates 。Dart 程序默认运行在 main isolates 中。它是程序开始运行和执行的线程，如下图所示：

![A figure showing a main isolate, which runs , responds to events, and then exits](https://dart.cn/assets/img/language/concurrency/basics-main-isolate.png)

  即使是单一  isolates 的程序也能顺利执行。在继续执行下一行代码之前，这些应用程序会使用 async-await 等待异步操作完成。一个表现良好的应用程序会快速启动，尽快进入事件循环。然后，应用程序会迅速响应每个队列中事件，并在必要时使用异步操作。

##### isolates 生命周期

  如下图所示，每个 isolates 都会先运行一些 Dart 代码，如 main() 函数。这些 Dart 代码可能会注册一些事件监听器来响应用户输入或文件 I/O。当 isolates 的初始化（initial ）函数返回时，如果有需要处理事件， isolates 就会保持不退出（ stays around ）。处理完事件后， isolates 退出。

![A more general figure showing that any isolate runs some code, optionally responds to events, and then exits](https://dart.cn/assets/img/language/concurrency/basics-isolate.png)

##### Event handling

  在客户端应用程序中， main isolate 的事件队列可能包含重绘请求（ repaint requests ）以及轻触通知和其他UI事件。例如，下图显示了一个重绘（repaint）事件，接着是一个轻触（tap）事件，然后是两个重绘（repaint）事件。事件循环以先进先出的顺序从事件队列中获取事件。

![A figure showing events being fed, one by one, into the event loop](https://dart.cn/assets/img/language/concurrency/event-loop.png)

  事件处理发生在 main() 退出后的 main isolate。在下图中，main()退出后，主 isolate 会处理第一个重绘（repaint）事件。之后，main isolate 会处理轻触（tap）事件，接着是重绘（repaint）事件。

  如果同步操作耗费过长的时间，应用程序就会变得卡顿。在下图中，由于轻触（tap）事件耗时过长，因此后续事件就会延迟处理。应用程序可能会停止响应，执行的任何动画也可能会变得卡顿。

![A figure showing a tap handler with a too-long execution time](https://dart.cn/assets/img/language/concurrency/event-jank.png)

  在客户端应用中，长时间的同步操作通常会导致UI动画变得卡顿（不流畅）。更糟糕的是，UI可能会变得完全无响应

##### Background Workers

  如果你的应用程序的UI由于进行耗时计算而变得无响应（例如解析大型JSON文件），你可以考虑将该计算转移到工作线程（worker isolate），通常称为后台工作线程（Background Workers）。以下图表中的常见情况是启动一个简单的工作线程来执行计算，然后退出。工作线程在退出时通过消息返回其计算结果。

![A figure showing a main isolate and a simple worker isolate](https://dart.cn/assets/img/language/concurrency/isolate-bg-worker.png)

  Worker isolate 可以执行 I/O（例如读写文件）、设置定时器等操作。它有自己的内存，不会与主 isolate 共享任何状态。Worker isolate 可以被阻塞而不影响其他 isolate 。

##### 使用 isolate

  在 Dart 中，根据不同的使用情况，有两种使用 isolate 的方法：

* 使用 [`Isolate.run()`](https://api.dart.cn/stable/dart-isolate/Isolate/run.html) 方法在单独的线程执行单次计算
* 使用  [`Isolate.spawn()`](https://api.dart.cn/stable/dart-isolate/Isolate/spawn.html)创建一个在一段时间内处理多个消息的 isolate 或 background worker。有关使用持久的 isolates（long-lived isolates）更多信息，请阅读[Isolates](https://dart.cn/language/isolates)页面。

  在大多数情况下，推荐使用 Isolate.run API 。

###### `Isolate.run()`

  静态 `Isolate.run()` 方法需要一个参数：一个可以运行在新生成的 isolate 上的 回调函数。

```dart
int slowFib(int n) => n <= 1 ? 1 : slowFib(n - 1) + slowFib(n - 2);

// Compute without blocking current isolate.
void fib40() async {
  var result = await Isolate.run(() => slowFib(40));
  print('Fib(40) = $result');
}
```

##### 性能和 isolate 组

  当一个 isolate 调用 Isolate.spawn() 时，两个 isolate 拥有相同的可执行代码，并处于同一个 isolate 组中。isolate 组可以实现代码共享等性能优化；新的 isolate 会立即运行 isolate  组拥有的代码。此外，Isolate.exit() 只有在两个 isolate 处于同一个 isolate 组时才会起作用。

  在某些特殊情况下，你可能需要使用 Isolate.spawnUri()，它可以创建新的 isolate 使用用 URI 下的代码。然而，spawnUri() 要比 spawn() 慢得多，而且新创建的 isolate 并不在其创建 isolate 组中。另一个影响性能的是，当 isolate 处于不同组中时，消息传递会更慢。

##### isolate 局限性

**isolate**不是一个线程

  如果你是从使用多线程的语言中学习 Dart 的，那么您有理由希望 isolate 的行为类似于线程，但事实并非如此。每个 isolate 都有自己的状态，确保 isolate 中的任何状态都不能被其他 isolate 访问。因此，isolate 只能访问自己的内存。

  例如，如果你的应用程序有一个全局可变变量，那么该变量在生成的 isolate 中将是一个单独的变量。如果你在生成的 isolate 中更改了该变量，它在 main isolate 中将保持不变。这就是 isolate 的功能，当你考虑使用isolate 时，一定要记住这一点。

##### 消息类型

  通过 SendPort 发送的消息几乎可以是任何类型的 Dart 对象，但也有少数例外：

- 具有本地资源的对象, 例如 [`Socket`](https://api.dart.cn/stable/dart-io/Socket-class.html).
- [`ReceivePort`](https://api.dart.cn/stable/dart-isolate/ReceivePort-class.html)
- [`DynamicLibrary`](https://api.dart.cn/stable/dart-ffi/DynamicLibrary-class.html)
- [`Finalizable`](https://api.dart.cn/stable/dart-ffi/Finalizable-class.html)
- [`Finalizer`](https://api.dart.cn/stable/dart-core/Finalizer-class.html)
- [`NativeFinalizer`](https://api.dart.cn/stable/dart-ffi/NativeFinalizer-class.html)
- [`Pointer`](https://api.dart.cn/stable/dart-ffi/Pointer-class.html)
- [`UserTag`](https://api.dart.cn/stable/dart-developer/UserTag-class.html)
- 使用 **@pragma('vm:isolate-unsendable')** 标记的类的实例

  除了上面这些情况，任何对象都可以发送。更多信息请查看  [`SendPort.send`](https://api.dart.cn/stable/dart-isolate/SendPort/send.html)文档。

  请注意，Isolate.spawn() 和 Isolate.exit() 对 SendPort 对象进行了抽象，因此它们也受到同样的限制。

#### web 并发

  所有 Dart 应用程序都可以使用 async-await、Future 和 Stream 进行非阻塞（non-blocking）、交错计算（interleaved computations.）。但是，[Dart web platform](https://dart.cn/overview#platform) 不支持 isolated 。[web workers](https://developer.mozilla.org/docs/Web/API/Web_Workers_API/Using_web_workers)  应用程序可以使用 Web Worker 在后台线程中运行脚本，这与 类似 isolate 。不过，Web Worker 的功能和能力与 isolates 有些不同。

  例如，web worker 在线程间发送数据时，会来回复制数据。然而，数据复制的速度可能会非常慢，尤其是对于大型消息而言。isolate 也执行类似的操作，但还提供了可以更高效地转移持有消息内存的API，从而提高效率。

  创建 Web Worker 和 isolate 也有所不同。创建Web Worker需要声明一个单独的程序入口点并单独编译。启动 Web Worker 与使用 Isolate.spawnUri 启动 isolate 类似。你也可以使用 Isolate.spawn 启动 isolate，它需要的资源更少，因为它复用了与启动 isolate 部分相同的代码和数据。Web Worker 没有类似的 API。

#### 其他资源

* 如果要使用很多 isolate ，可以考虑使用 Flutter 中的  [`IsolateNameServer`](https://api.flutter-io.cn/flutter/dart-ui/IsolateNameServer-class.html)，或者为非 Flutter Dart 应用程序提供类似功能的[`package:isolate_name_server`](https://pub-web.flutter-io.cn/packages/isolate_name_server)。
* 了解更多有关[Actor model](https://en.wikipedia.org/wiki/Actor_model)的信息，Dart 的 isolate 正是基于该模型。
* 有关 Isolate API 的其他文档
  * [`Isolate.exit()`](https://api.dart.cn/stable/dart-isolate/Isolate/exit.html)
  * [`Isolate.spawn()`](https://api.dart.cn/stable/dart-isolate/Isolate/spawn.html)
  * [`ReceivePort`](https://api.dart.cn/stable/dart-isolate/ReceivePort-class.html)
  * [`SendPort`](https://api.dart.cn/stable/dart-isolate/SendPort-class.html)

#### 异步支持

  Dart 库中有很多返回 Future 或 Stream 对象的函数。这些函数是异步的：它们在设置了可能耗时的操作（如 I/O）后返回，而无需等待该操作完成。

  `async` 和 `await` 关键字支持异步编程，让你可以编写看起来与同步代码相似的异步代码。

##### Handling Futures

  当您需要Future 的结果时，您有两种选择：

* 按照 [asynchronous programming codelab](https://dart.cn/codelabs/async-await)描述，使用 async 和 await。
* 使用 Future API，如  [`dart:async` 文档](https://dart.cn/libraries/dart-async#future)  描述

  使用 async 和 await 的代码是异步代码，但看起来很像同步代码。例如，下面是一些使用 await 等待异步函数结果的代码：

```dart
await lookUpVersion();
```

  要使用 await 关键字，代码必须位于一个异步函数中一个标记为 async 的函数：

```dart
Future<void> checkVersion() async {
  var version = await lookUpVersion();
  // Do something with version
}
```

> 虽然异步函数可能会执行耗时的操作，但它不会等待这些操作完成。相反，异步函数只执行到遇到第一个 await 表达式为止。然后返回一个 Future 对象，只有在 await 表达式完成后才继续执行。

  在使用await的代码中使用 try、catch 和 finally 来处理错误和清理

```dart
try {
  version = await lookUpVersion();
} catch (e) {
  // React to inability to look up the version
}
```

  您可以在一个异步函数中多次使用 await。例如，下面的代码会等待三次：

```dart
var entrypoint = await findEntryPoint();
var exitCode = await runExecutable(entrypoint, args);
await flushThenExit(exitCode);
```

  在 await 表达式中，表达式的值通常是一个 Future；如果不是，那么值会自动封装在一个 Future 中。这个 Future 对象表示返回一个对象的承诺。await 表达式的值就是返回的对象。await 表达式使执行暂停，直到该对象可用。

  **如果在使用await时遇到 编译时错误，请确保await位于async函数中**。例如，要在应用程序的 main() 函数中使用 wait，main() 的主体必须标记为异步：

```dart
void main() async {
  checkVersion();
  print('In main: version is ${await lookUpVersion()}');
}
```

##### 声明异步函数

  异步函数是指标有 async 修饰符的函数。

  在函数中添加 async 关键字会使函数返回一个 Future。例如，请看这个同步函数，它返回一个字符串：

```dart
String lookUpVersion() => '1.0.0';
```

  如果将其改为异步函数。例如，返回值是一个 Future：

```dart
Future<String> lookUpVersion() async => '1.0.0';
```

  请注意，函数体中并不需要使用 Future API。如果需要，Dart 会创建 Future 对象。如果函数不返回值，将函数返回类型设为 Future<void>。

##### Handling Streams

  当您需要从 Stream 获取值时，您有两种选择

* 使用 async 和异步 for 循环（await for）。
* 如  [`dart:async` ](https://dart.cn/libraries/dart-async#stream) 文档所述，使用 Stream API。

  异步 for 循环的形式如下：

```dart
await for (varOrType identifier in expression) {
  // Executes each time the stream emits a value.
}
```

  表达式的值必须是 Stream 类型。执行过程如下：

* 等待数据流输出一个值。
* 执行 for 循环的主体，并将变量设置为输出的值。
* 重复上面过程，直到流被关闭

  要停止监听数据流，可以使用 break 或 return 语句，跳出 for 循环并取消订阅数据流。

  如果在使用 异步 for 循环时出现编译时错误，请确保 await for 位于 async 函数中。例如，要在应用程序的 main() 函数中使用异步 for 循环，main() 主体必须标记为异步：

```dart
void main() async {
  // ...
  await for (final request in requestServer) {
    handleRequest(request);
  }
  // ...
}
```

  有关 Dart 异步编程支持的更多信息，请查看 [`dart:async`](https://dart.cn/libraries/dart-async) 库文档。

#### isolate 示例

  当您的应用程序要处理的计算量大到足以暂时阻塞其他计算时，就应该使用 isolate。最常见的例子是在 Flutter 应用程序中，当您需要执行大型计算时，可能会导致 UI 无法响应。

  关于什么时候必须使用 isolate ，并没有任何规定，但在以下几种情况下，isolate 可能会派上用场：

* 解析和解码超大 JSON 二进制数据（Blobs）。
* 处理和压缩照片、音频和视频
* 转换音频和视频文件
* 在大型 List 或文件系统内执行复杂的搜索和过滤操作。
* 执行 I/O，例如查询数据库。
* 处理大量网络请求

##### 实现简单的worker isolate

  这些示例实现了一个 main isolate ，它能生成一个简单的 worker isolate 。Isolate.run() 简化了设置和管理 worker isolate的步骤：

1. 创建 (开始并创建) 一个 isolate.
2. 在创建的 isolate 上运行一个函数
3. 捕获结果
4. 将结果返回给 main isolate
5. 函数完成后终止 isolate 。
6. 检测、捕获、抛出一个异常或错误给 main isolate

##### 在新的isolate中运行已有方法

  在 main() 等待结果时，调用 run() 在 main isolate 中生成一个新的 isolate（background worker）：

```dart
const String filename = 'with_keys.json';

void main() async {
  // Read some data.
  final jsonData = await Isolate.run(_readAndParseJson);

  // Use that data.
  print('Number of JSON keys: ${jsonData.length}');
}
```

  将您希望它执行的函数作为第一个参数传递给 Worker isolate。在本例中，它就是现有函数 _readAndParseJson()：

```dart
Future<Map<String, dynamic>> _readAndParseJson() async {
  final fileData = await File(filename).readAsString();
  final jsonData = jsonDecode(fileData) as Map<String, dynamic>;
  return jsonData;
}
```

  Isolate.run() 会获取 _readAndParseJson() 返回的结果，并将该值发送回 main isolate，同时关闭 Worker isolate。

  Worker isolate 会将保存结果的内存传输到 main isolate。它不会复制数据。worker isolate 会进行验证，以确保允许传输对象。

  _readAndParseJson() 是一个现有的异步函数，可以直接在 mian isolate 中运行。使用 Isolate.run() 运行该函数可以实现并发。Worker isolate 完全获取 _readAndParseJson() 的计算。它可以在不阻塞 main isolate 的情况下完成计算。

  Isolate.run() 的结果始终是一个 Future， main isolate 中的代码会继续运行。至于 Worker isolate 执行的计算是同步还是异步，对 main isolate 并无影响，因为无论哪种方式，main isolate 都在并发运行。

##### 发送有闭包 isolate

  您也可以直接在 main isolate 中使用函数字面或闭包，通过 run() 创建一个简单的 Worker isolate 程序。

```dart
const String filename = 'with_keys.json';

void main() async {
  // Read some data.
  final jsonData = await Isolate.run(() async {
    final fileData = await File(filename).readAsString();
    final jsonData = jsonDecode(fileData) as Map<String, dynamic>;
    return jsonData;
  });

  // Use that data.
  print('Number of JSON keys: ${jsonData.length}');
}
```

  这个示例与上一个示例实现的功能相同。一个新的 isolate 被创建，然后计算某些内容，并将结果发送回来。

  不过，现在 isolate 会发送一个闭包。闭包在功能和编写方式上比典型的命名函数限制更少。在这个例子中，`Isolate.run()` 执行看起来像是本地代码的并发操作。从这个意义上说，你可以想象`run()`像是一个控制流操作符，用于“并行运行”。

##### 使用 prot 在 isolate 发送多个信息

  使用运行短暂的 isolate 很方便，但在创建新 isolate 和将对象从一个 isolate 复制到另一个 isolate 时需要性能开销。如果你的代码依赖于使用 Isolate.run 重复运行相同的计算，你可以通过创建不会立即退出的持久型  isolate 来提高性能。

  为此，你可以使用 Isolate.run 抽象的一些底层 isolate API：

- [`Isolate.spawn()`](https://api.dart.cn/stable/dart-isolate/Isolate/spawn.html) and [`Isolate.exit()`](https://api.dart.cn/stable/dart-isolate/Isolate/exit.html)
- [`ReceivePort`](https://api.dart.cn/stable/dart-isolate/ReceivePort-class.html) and [`SendPort`](https://api.dart.cn/stable/dart-isolate/SendPort-class.html)
- [`SendPort.send()` method](https://api.dart.cn/stable/dart-isolate/SendPort/send.html)

###### `ReceivePort` and `SendPort`

  在 isolate 之间建立长期通信需要两个类（除了 Isolate 之外）：ReceivePort 和 SendPort。这些 prots 是 isolate 之间进行通信的唯一途径。

  接收端口（ReceivePort）是一个对象，用于处理从其他 isolate 发送的信息。这些信息通过 SendPort 发送。

> 一个 SendPort 对象正好与一个 ReceivePort 关联，但一个 ReceivePort 可以有多个 SendPort。创建一个 ReceivePort 时，它会为自己创建一个 SendPort。您可以创建更多可以向现有 ReceivePort 发送信息的 SendPort。

  Ports 的行为类似于 Stream 对象（事实上，接收端口实现了 Stream! ），可以把 SendPort 和 ReceivePort 分别看作 Stream 的 StreamController 和 监听器。SendPort 类似于 StreamController，因为您可以使用 SendPort.send() 方法向其 "添加 "信息，而这些信息将由监听器（在本例中为 ReceivePort）处理。然后，ReceivePort 将收到的消息作为参数传递给您提供的回调函数，从而处理这些消息。

**设置 Ports**

  新生成的 isolate 只拥有通过 Isolate.spawn 调用接收到的信息。如果需要 main isolate 在初始创建后继续与生成的 isolate 通信，就必须设置一个通信通道，让被生成的 isolate 可以向 main isolate 发送信息。 isolate 只能通过消息传递进行通信。它们不能 "看到 "对方的内存，这就是 " isolate  "名称的由来。

  要建立这种双向通信，首先要在 mian isolate  中创建一个 ReceivePort，然后在使用 Isolate.spawn 生成新 isolated 时，将其 SendPort 作为参数传递给新 isolate 。然后，新 isolate 创建自己的 ReceivePort，并将其 SendPort 发送回 mian isolate 传递给它的 SendPort。main  isolate 接收到这个 SendPort 后，双方就都有了收发信息的功能。

![A figure showing events being fed, one by one, into the event loop](https://dart.cn/assets/img/language/concurrency/ports-setup.png)

* 在main  isolate 中创建一个 ReceivePort。ReceivePort 会有一个 SendPort  属性。
* 使用 Isolate.spawn() 创建 worker  isolate 
* 将 ReceivePort.sendPort 作为第一条消息传递给 Worker  isolate 。
* 在 Worker  isolate 中创建另一个新的 ReceivePort。
* 将 Worker  isolate 的 ReceivePort.sendPort 作为第一条消息传回主 isolate 。

  在创建端口和设置通信的同时，您还需要告诉端口在接收到消息时该做什么。这可以使用每个 ReceivePort 上的 listen 方法来完成。

![A figure showing events being fed, one by one, into the event loop](https://dart.cn/assets/img/language/concurrency/ports-passing-messages.png)

* main isolate 通过使用 worker isolate 的 SendPort 发送消息。
* worker isolate 通过 ReceivePort 的 listener 接受和处理消息，您希望从 main isolate 移出的计算就在这里执行。
*  worker isolate 通过使用 main isolate 的 SendPort 属性发送一个返回值信息
* main isolate 通过 ReceivePort 的 listener 接受和处理消息。

##### 基本的 prot 示例

**第1步**：定义一个 worker 类

  首先，为 background Worker isolate 创建一个类。该类包含你所需要的功能：

* 生成一个 isolate 
* 发送信息到这个 isolate
* 让 isolate 解码一些 JSON 
* 将解码后的 JSON 返回给 main isolate

  该类有两个 public 方法：一个用于生成 Worker  isolate ，另一个用于向 Worker  isolate 发送消息。

```dart
class Worker {
  Future<void> spawn() async {
    // TODO: 添加生成 worker isolate 的功能.
  }

  void _handleResponsesFromIsolate(dynamic message) {
    // TODO: 处理从 Worker  isolate 发回的信息。
  }

  static void _startRemoteIsolate(SendPort port) {
    // TODO: 定义在 Worker  isolate 上执行的代码。
  }

  Future<void> parseJson(String message) async {
    // TODO: 定义一个公共方法
	// 用于向 Worker  isolate 发送消息
  }
}
```

**第 2 步**：创建一个 worker isolate

  Worker.spawn 方法是您创建 Worker  isolate 并确保其能接收和发送信息的代码组。

* 首先，创建一个 ReceivePort。这样主 isolate 就能接收从新创建的 Worker  isolate 发送的信息。
* 接下来，在接收端口上添加一个监听器，以处理 Worker  isolate 发回的信息。传递给监听器的回调 _handleResponsesFromIsolate 将在第 4 步中介绍。
* 最后，使用 Isolate.spawn 创建 Worker  isolate 。它需要两个参数：一个要在 Worker isolate 上执行的函数（见第 3 步）和接收端口的 sendPort 属性。

```dart
Future<void> spawn() async {
  final receivePort = ReceivePort();
  receivePort.listen(_handleResponsesFromIsolate);
  await Isolate.spawn(_startRemoteIsolate, receivePort.sendPort);
}
```

  `receivePort.sendPort`参数将在回调函数（_startRemoteIsolate）被 worker  isolate 调用时作为参数传递。这是确保 worker  isolate 有办法向main  isolate 发送消息的第一步。

**第 3 步**：在 worker isolate 上执行代码

 在这步骤中，您需要定义 _startRemoteIsolate 方法，该方法将在 Worker  isolate 启动时被调用。该方法就像 Worker  isolate 的 "main "方法。

* 首先，创建一个新的 ReceivePort。该端口接收来自 main isolate 之后的信息
* 然后，将该端口的 SendPort 发送回main  isolate 。
* 最后，为新的 ReceivePort 添加一个监听器。该监听器将处理主 isolate 发送给 Worker  isolate 的信息。

```dart
static void _startRemoteIsolate(SendPort port) {
  final receivePort = ReceivePort();
  port.send(receivePort.sendPort);

  receivePort.listen((dynamic message) async {
    if (message is String) {
      final transformed = jsonDecode(message);
      port.send(transformed);
    }
  });
}
```

  Worker 的 ReceivePort 上的侦听器对从 main isolate 传递过来的 JSON 进行解码，然后将解码后的 JSON 发送回main  isolate 。

  该监听器是从主 isolate 向 Worker  isolate 发送消息的入口点。这是您告诉 Worker  isolate 将来要执行哪些代码的唯一机会。

**第 4 步**：在 main isolate 处理消息

  最后，您需要告诉主 isolate 如何处理从 Worker  isolate 发回的消息。为此，您需要创建 _handleResponsesFromIsolate 方法。请注意，该方法将传递给 receivePort.listen 方法，如第 2 步所描述：

```dart
Future<void> spawn() async {
  final receivePort = ReceivePort();
  receivePort.listen(_handleResponsesFromIsolate);
  await Isolate.spawn(_startRemoteIsolate, receivePort.sendPort);
}
```

  另请记住，您在步骤 3 中将 SendPort 发送回 main isolate 。该方法将处理 SendPort 的数据以及处理 future 的信息（这些信息将被解码为 JSON）。

* 首先，检查消息是否是 SendPort。如果是，则将该端口赋值给类的 _sendPort 属性，以便以后用来发送信息
* 接下来，检查消息是否属于 Map<String, dynamic> 类型，即希望解码 JSON 的类型。如果是，就使用你的应用程序特定的逻辑来处理这条消息。在本例中，将打印该消息。

```dart
void _handleResponsesFromIsolate(dynamic message) {
  if (message is SendPort) {
    _sendPort = message;
    _isolateReady.complete();
  } else if (message is Map<String, dynamic>) {
    print(message);
  }
}
```

**第 5 步**：添加一个Completer来确保 isolate 设置完成。

  为了完成该类，定义一个名为 parseJson 的公共方法，它负责向 worker  isolate 发送消息。它还需要确保可以在 isolate 完全设置之前发送消息。要处理此问题，请使用 Completer。

* 首先，在类级别上添加一个名为 `_isolateReady` 的Completer属性。
* 接下来，如果消息是 SendPort，则在 _handleResponsesFromIsolate 方法（在第 4 步中创建）添加对complete() 的调用。
* 最后，在 parseJson 方法中，在添加 `_sendPort.send` 之前添加 `await _isolateReady.future`。这样就能确保在 Worker isolate 创建并将 SendPort 发送回 main isolate 之前，不会有任何消息发送到 Worker isolate。

```dart
Future<void> parseJson(String message) async {
  await _isolateReady.future;
  _sendPort.send(message);
}
```

**完整代码**

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

void main() async {
  final worker = Worker();
  await worker.spawn();
  await worker.parseJson('{"key":"value"}');
}

class Worker {
  late SendPort _sendPort;
  final Completer<void> _isolateReady = Completer.sync();

  Future<void> spawn() async {
    final receivePort = ReceivePort();
    receivePort.listen(_handleResponsesFromIsolate);
    await Isolate.spawn(_startRemoteIsolate, receivePort.sendPort);
  }

  void _handleResponsesFromIsolate(dynamic message) {
    if (message is SendPort) {
      _sendPort = message;
      _isolateReady.complete();
    } else if (message is Map<String, dynamic>) {
      print(message);
    }
  }

  static void _startRemoteIsolate(SendPort port) {
    final receivePort = ReceivePort();
    port.send(receivePort.sendPort);

    receivePort.listen((dynamic message) async {
      if (message is String) {
        final transformed = jsonDecode(message);
        port.send(transformed);
      }
    });
  }

  Future<void> parseJson(String message) async {
    await _isolateReady.future;
    _sendPort.send(message);
  }
}
```

##### 健壮的 port 示例

**第一步**：定义 worker 类

  首先，为后台 Worker isolate 创建一个类。该类包含您需要的所有功能：

* 生成一个 isolate
* 向该 isolate 发送信息。
* 让isolate解码一些JSON
* 将解码后的 JSON 发送回 main isolate

  该类公开了三个公共方法：一个用于创建 Worker isolate，一个用于向 Worker isolate 发送消息，还有一个用于端口不再使用时关闭端口。

```dart
class Worker {
  final SendPort _commands;
  final ReceivePort _responses;

  Future<Object?> parseJson(String message) async {
    // TODO: 确保 port 打开.
    _commands.send(message);
  }

  static Future<Worker> spawn() async {
    // TODO: Add functionality to create a new Worker object with a
    // 添加一个可以 创建 worker 对象并连接到生成 isolate 的方法
    //  connection to a spawned isolate.
    throw UnimplementedError();
  }

  Worker._(this._commands, this._responses) {
    // TODO: 初始化 main isolate 的接收端口监听器.
  }

  void _handleResponsesFromIsolate(dynamic message) {
    // TODO: 处理从 worker isolate 发回的信息.
  }

  static void _handleCommandsToIsolate(ReceivePort rp, SendPort sp) async {
    // TODO: 处理从 worker isolate 发回的信息.
  }

  static void _startRemoteIsolate(SendPort sp) {
    // TODO: 初始化 worker isolate 的 ports.
  }
}
```

**第 2 步**：在Worker.spawn方法中创建RawReceivePort

  在生成 isolate 之前，您需要创建一个 [`RawReceivePort`](https://api.dart.cn/stable/dart-isolate/RawReceivePort-class.html)，它是一个较低级的 ReceivePort。使用 RawReceivePort 是一种优先模式，因为它可以将 isolate 的启动逻辑与在 isolate 上处理消息传递的逻辑分开。

在 `Worker.spawn` 方法中

* 首先，创建 RawReceivePort。该 ReceivePort 仅负责接收来自 worker isolate 的初始消息，该消息将是一个 SendPort
* 接下来，创建一个 Completer，它将指示 isolate 什么时候准备好接收消息。完成后，它将返回带有 ReceivePort 和 SendPort 的 record
* 接下来，定义 RawReceivePort.handler 属性。这个属性是一个 `Function?`，其行为类似于 ReceivePort.listener。当该端口收到消息时调用该函数。
* 在处理函数中，调用 connection.complete()。该方法的参数是一个包含 ReceivePort 和 SendPort 的 record。SendPort 是 Worker isolate 发送的初始消息，将在下一步分配给名为 _commands 的 SendPort 类。
* 然后，使用 ReceivePort.fromRawReceivePort 构造函数创建一个新的 ReceivePort，并传入 initPort。

```dart
class Worker {
  final SendPort _commands;
  final ReceivePort _responses;

  static Future<Worker> spawn() async {
    // Create a receive port and add its initial message handler.
    final initPort = RawReceivePort();
    final connection = Completer<(ReceivePort, SendPort)>.sync();
    initPort.handler = (initialMessage) {
      final commandPort = initialMessage as SendPort;
      connection.complete((
        ReceivePort.fromRawReceivePort(initPort),
        commandPort,
      ));
    };
// ···
  }
```

  先创建一个 RawReceivePort，然后再创建一个 ReceivePort，之后你将能够向 ReceivePort.listen 添加新的回调函数。相反，如果直接创建 ReceivePort，则只能添加一个监听器，因为 ReceivePort 实现的是 Stream 而不是 BroadcastStream。

  实际上，这样可以将 isolate 启动逻辑与完成通信设置后处理接收信息的逻辑分开。随着其他方法中逻辑的增多，这种好处会越来越明显。

**第 3 步**：使用 Isolate.spawn 生成 worker isolate

  这一步继续补充 Worker.spawn 方法。您将添加创建 isolate 所需的代码，并返回一个 Worker 实例。在本示例中，Isolate.spawn 被包裹在一个 try/catch 块中，这样可以确保如果 isolate 启动失败，initPort 将被关闭，Worker 对象也不会被创建。

* 首先，尝试在 try/catch 块中创建 Worker isolate。如果创建 Worker isolate 失败，则关闭上一步创建的接收端口。传递给 Isolate.spawn 的方法将在后面的步骤中介绍。
* 接下来，等待 connection.future，并从它返回的 record 中解构发送端口和接收端口。
* 最后，调用 Worker 的私有构造函数并从该 completer 中传入端口，返回 Worker 的实例。

```dart
class Worker {
  final SendPort _commands;
  final ReceivePort _responses;

  static Future<Worker> spawn() async {
    // Create a receive port and add its initial message handler
    final initPort = RawReceivePort();
    final connection = Completer<(ReceivePort, SendPort)>.sync();
    initPort.handler = (initialMessage) {
      final commandPort = initialMessage as SendPort;
      connection.complete((
        ReceivePort.fromRawReceivePort(initPort),
        commandPort,
      ));
    };
    // Spawn the isolate.
    try {
      await Isolate.spawn(_startRemoteIsolate, (initPort.sendPort));
    } on Object {
      initPort.close();
      rethrow;
    }

    final (ReceivePort receivePort, SendPort sendPort) =
        await connection.future;

    return Worker._(sendPort, receivePort);
  }
```

  请注意，在本示例中（与上一示例相比），Worker.spawn 充当了该类的异步静态构造函数，是创建 Worker 实例的唯一方法。这简化了 API，使创建 Worker 实例的代码更加简洁。

**第 4 步**：完成 isolate 设置过程

  在这一步中，您将完成基本的 isolate 设置过程。这几乎与上一个示例完全类似，没有新的概念。略有不同的是，代码被分解成了更多的方法，这是一种设计的做法，为在本示例的剩余部分中添加更多功能做好了准备。要深入了解设置 isolate 的基本过程，请参阅[basic ports example](https://dart.cn/language/isolates#basic-ports-example)。

  首先，创建从`Worker.spawn`方法返回的私有构造函数。在构造函数方法体中，为 main isolate 使用的接收端口添加一个监听器，并将一个未定义的 _handleResponsesFromIsolate 方法传递给该监听器。

```dart
class Worker {
  final SendPort _commands;
  final ReceivePort _responses;
// ···
  Worker._(this._responses, this._commands) {
    _responses.listen(_handleResponsesFromIsolate);
  }
```

  接下来，在 _startRemoteIsolate 中添加负责初始化 Worker isolate 端口的代码。请注意，该方法已在 Worker.spawn 方法中传递给了 Isolate.spawn，它将传递 mian isolate 的 SendPort 作为参数。

* 创建一个新的 ReceivePort
* 将该端口的 SendPort 发送回 main isolate 。
* 调用名为 _handleCommandsToIsolate 的新方法，并将来新自 main isolate 的 ReceivePort 和 SendPort 作为参数传递

```dart
static void _startRemoteIsolate(SendPort sendPort) {
  final receivePort = ReceivePort();
  sendPort.send(receivePort.sendPort);
  _handleCommandsToIsolate(receivePort, sendPort);
}
```

  接下来，添加 _handleCommandsToIsolate 方法，该方法负责接收 main isolate 发送的消息，在 Worker isolate 解码 json，并将解码后的 json 作为响应发送回去。

* 首先，在 Worker isolate 的 ReceivePort 上声明一个监听器。
* 在添加到监听器的回调函数中，尝试在 try/catch 块内解码从 main isolate 传递过来的 JSON。如果解码成功，则将解码后的 JSON 发送回 main isolate 。
* 如果出现错误，则返回 RemoteError

```dart
static void _handleCommandsToIsolate(
    ReceivePort receivePort, SendPort sendPort) {
  receivePort.listen((message) {
    try {
      final jsonData = jsonDecode(message as String);
      sendPort.send(jsonData);
    } catch (e) {
      sendPort.send(RemoteError(e.toString(), ''));
    }
  });
}
```

  接下来，在 _handleResponsesFromIsolate 方法添加代码。

* 首先，检查消息是否为 RemoteError，如果是，则应抛出该错误。
* 否则，打印信息。在之后的步骤中，您将更新此代码以返回消息而不是打印它们。

```dart
void _handleResponsesFromIsolate(dynamic message) {
  if (message is RemoteError) {
    throw message;
  } else {
    print(message);
  }
}
```

  最后，添加 parseJson 方法，这是一个公共方法，允许外部代码发送 JSON 到 worker isolate 进行解码。

```dart
Future<Object?> parseJson(String message) async {
  _commands.send(message);
}
```

  您将在下一步中更新此方法



**第 5 步**：同时处理多条信息

  目前，如果向 Worker isolate 迅速发送消息，isolate 会按照消息完成的顺序发送解码后的 json ，而不是按照消息发送的顺序。您无法确定哪个响应对应哪个消息。

  在本步骤中，您将通过为每条消息赋予一个 id 来解决这个问题，并使用 Completter 对象来确保当外部代码调用 parseJson 时，返回给调用者的响应是正确的响应。

  首先，为 Worker 添加两个类级属性：

- `Map<int, Completer<Object?>> _activeRequests`
- `int _idCounter`

```dart
class Worker {
  final SendPort _commands;
  final ReceivePort _responses;
  final Map<int, Completer<Object?>> _activeRequests = {};
  int _idCounter = 0;
```

  接下来，更新 parseJson 方法，以便在向 Worker isolate 发送消息前创建 Completer。

* 首先创建一个 Completer
* 接下来，递增 _idCounter，使每个完成者都有一个唯一的编号。
* 在 _activeRequests map 中添加一个 entry，其中的键是 _idCounter 的当前 id，Completer 是值。
* 将信息连同 id 一起发送到 Worker isolate 。因为通过 SendPort 只能发送一个值，所以请将 id 和信息封装在一个 record 中。
* 最后，返回 completer’s future，它最终将包含来自 worker isolate 的响应。

```dart
Future<Object?> parseJson(String message) async {
  final completer = Completer<Object?>.sync();
  final id = _idCounter++;
  _activeRequests[id] = completer;
  _commands.send((id, message));
  return await completer.future;
}
```

  您还需要更新 _handleResponsesFromIsolate 和 _handleCommandsToIsolate 来处理该系统。

  在 _handleCommandsToIsolate 中，需要考虑到消息是一个包含2个值的record，而不仅仅是 json 文本。为此，需要对信息中的值进行解构。

  然后，在解码 json 之后，更新传入 sendPort.send 的参数，再次使用record将 id 和解码后的 json 传递回 main isolate。

```dart
static void _handleCommandsToIsolate(
    ReceivePort receivePort, SendPort sendPort) {
  receivePort.listen((message) {
    final (int id, String jsonText) = message as (int, String); // New
    try {
      final jsonData = jsonDecode(jsonText);
      sendPort.send((id, jsonData)); // Updated
    } catch (e) {
      sendPort.send((id, RemoteError(e.toString(), '')));
    }
  });
}
```

  最后，更新_handleResponsesFromIsolate。

* 从 message argument 中解构 id 和 response
* 然后，从 _activeRequests map中删除与该请求相对应的 completer 。
* 最后，与其抛出错误或打印解码后的 json，不如完成 completter，并将响应传入。完成后，响应将返回给在mian isolate 调用 parseJson 的代码。

```dart
void _handleResponsesFromIsolate(dynamic message) {
  final (int id, Object? response) = message as (int, Object?); // New
  final completer = _activeRequests.remove(id)!; // New

  if (response is RemoteError) {
    completer.completeError(response); // Updated
  } else {
    completer.complete(response); // Updated
  }
}
```

**第 6 步**： 添加关闭 port 的功能

  当代码不再使用 isolate 时，应关闭 main isolate 和 Worker isolate 的端口。

* 首先，添加一个类级布尔值来跟踪端口是否关闭。
* 然后，添加 Worker.close 方法。在该方法中：
  * 将 _close 更新为 true
  * 向 worker isolate 发送最终消息。该消息是一个字符串，内容为“shutdown”，但它可以是您想要的任何对象。您将在下一个代码片段中使用它。
* 最后，检查 _activeRequests 是否为空。如果是空的，则关闭 main isolate 名为 _responses 的 ReceivePort。

```dart
class Worker {
  bool _closed = false;
// ···
  void close() {
    if (!_closed) {
      _closed = true;
      _commands.send('shutdown');
      if (_activeRequests.isEmpty) _responses.close();
      print('--- port closed --- ');
    }
  }
```

  接下来，您需要在 Worker isolate 中处理 "“shutdown "消息。在 _handleCommandsToIsolate 方法中添加以下代码。这段代码将检查消息是否为 "shutdown "字符串。如果是，它将关闭 Worker isolate 的 ReceivePort 并返回。

```dart
static void _handleCommandsToIsolate(
  ReceivePort receivePort,
  SendPort sendPort,
) {
  receivePort.listen((message) {
    // New if-block.
    if (message == 'shutdown') {
      receivePort.close();
      return;
    }
    final (int id, String jsonText) = message as (int, String);
    try {
      final jsonData = jsonDecode(jsonText);
      sendPort.send((id, jsonData));
    } catch (e) {
      sendPort.send((id, RemoteError(e.toString(), '')));
    }
  });
}
```

  最后，在尝试发送信息前，应添加代码检查端口是否已关闭。在 Worker.parseJson 方法中添加一行代码。

```dart
Future<Object?> parseJson(String message) async {
  if (_closed) throw StateError('Closed'); // New
  final completer = Completer<Object?>.sync();
  final id = _idCounter++;
  _activeRequests[id] = completer;
  _commands.send((id, message));
  return await completer.future;
}
```

**完整代码**

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

void main() async {
  final worker = await Worker.spawn();
  print(await worker.parseJson('{"key":"value"}'));
  print(await worker.parseJson('"banana"'));
  print(await worker.parseJson('[true, false, null, 1, "string"]'));
  print(
      await Future.wait([worker.parseJson('"yes"'), worker.parseJson('"no"')]));
  worker.close();
}

class Worker {
  final SendPort _commands;
  final ReceivePort _responses;
  final Map<int, Completer<Object?>> _activeRequests = {};
  int _idCounter = 0;
  bool _closed = false;

  Future<Object?> parseJson(String message) async {
    if (_closed) throw StateError('Closed');
    final completer = Completer<Object?>.sync();
    final id = _idCounter++;
    _activeRequests[id] = completer;
    _commands.send((id, message));
    return await completer.future;
  }

  static Future<Worker> spawn() async {
    // Create a receive port and add its initial message handler
    final initPort = RawReceivePort();
    final connection = Completer<(ReceivePort, SendPort)>.sync();
    initPort.handler = (initialMessage) {
      final commandPort = initialMessage as SendPort;
      connection.complete((
        ReceivePort.fromRawReceivePort(initPort),
        commandPort,
      ));
    };

    // Spawn the isolate.
    try {
      await Isolate.spawn(_startRemoteIsolate, (initPort.sendPort));
    } on Object {
      initPort.close();
      rethrow;
    }

    final (ReceivePort receivePort, SendPort sendPort) =
        await connection.future;

    return Worker._(receivePort, sendPort);
  }

  Worker._(this._responses, this._commands) {
    _responses.listen(_handleResponsesFromIsolate);
  }

  void _handleResponsesFromIsolate(dynamic message) {
    final (int id, Object? response) = message as (int, Object?);
    final completer = _activeRequests.remove(id)!;

    if (response is RemoteError) {
      completer.completeError(response);
    } else {
      completer.complete(response);
    }

    if (_closed && _activeRequests.isEmpty) _responses.close();
  }

  static void _handleCommandsToIsolate(
    ReceivePort receivePort,
    SendPort sendPort,
  ) {
    receivePort.listen((message) {
      if (message == 'shutdown') {
        receivePort.close();
        return;
      }
      final (int id, String jsonText) = message as (int, String);
      try {
        final jsonData = jsonDecode(jsonText);
        sendPort.send((id, jsonData));
      } catch (e) {
        sendPort.send((id, RemoteError(e.toString(), '')));
      }
    });
  }

  static void _startRemoteIsolate(SendPort sendPort) {
    final receivePort = ReceivePort();
    sendPort.send(receivePort.sendPort);
    _handleCommandsToIsolate(receivePort, sendPort);
  }

  void close() {
    if (!_closed) {
      _closed = true;
      _commands.send('shutdown');
      if (_activeRequests.isEmpty) _responses.close();
      print('--- port closed --- ');
    }
  }
}
```

### JSON

  许多移动或网页应用都使用 JSON 来处理类似与服务器交换数据的任务。本文将讨论如果使用 Dart 对 JSON 数据进行**序列化**和**反序列化**：即 Dart 对象与 JSON 数据之间的相互转换。

#### 需要用到的库

下述的库和包可以用作于所有的 Dart 平台：

- [dart:convert](https://dart.cn/libraries/dart-convert)
  包含 JSON 数据和 UTF-8（JSON 数据需要的字符编码）的转换器。
- [package:json_serializable](https://pub-web.flutter-io.cn/packages/json_serializable)
  一个易于使用的代码生成包。当你添加一些元注解以及使用该包提供的构建器时， Dart 编译器可以为你生成序列化和反序列化的代码。
- [package:built_value](https://pub-web.flutter-io.cn/packages/built_value)
  一个强大的，可以作为 json_serializable 替代的 package。

#### 编码

  将一个dart对象编码为json对象

```dart
Map<String, Object> p = {"name": "tom", "age": 18};

print(jsonEncode(p));
```

  如果需要将一个类的实例变成json对象，需要特殊处理。

  首先声明一个类，并且需要这个类定义一个方法，该方法返回一个可以被转为 json 对象的 dart 对象，如：Map、list。

```dart
class Person {
  final String name;
  final int age;

  Person(this.name, this.age);

  Map<String, Object> toMap() {
    return {
      'name': name,
      'age': age,
    };
  }
}
```

  使用 `jsonEncode()` 方法转换

```dart
void main() {
  // 创建一个Person实例
  var person = Person(name: 'Alice', age: 30);
  
  // 使用jsonEncode函数将Person实例转换成的Map转换成JSON字符串
  String jsonString = jsonEncode(person.toMap());
  
  // 打印JSON字符串
  print(jsonString); // 输出: {"name":"Alice","age":30}
}
```

  **`json.encode` 和 `jsonEncode` 实际上是同一个函数**

  只有 int、double、String、bool、null、List 或 Map（带有字符串键）类型的对象可以直接编码为 JSON。 List 和 Map 对象是递归编码的。

  对于无法直接编码的对象，有两种编码方式。第一种是调用 jsonEncode()，并加上第二个参数：一个返回可直接编码对象的函数。第二种方法是省略第二个参数，在这种情况下，编码器会调用对象的 toJson() 方法。

```dart
class Person {
  final String name;
  final int age;

  Person(this.name, this.age);

  toJson() {
    return "{\"name\": $name,\"age\": $age}";
  }
}
```

  使用`jsonEncode()`方法会调用对象的`toJson()`方法

```dart
void main() {
  var p = Person("Tom", 18);
  // "{\"name\": any,\"age\": 30}"
  print(jsonEncode(p));
}
```

  如果没有对象上没有`toJson()`方法，那么还可以传入第二个参数：toEncodable，toEncodable 是一个函数返回一个可以被编码的 dart 对象。

  `toEncodable()`函数接收一个参数，该参数就是调用 `jsonEncode()`或 `json.encode()`的·第一个参数。

```dart
class Person {
  final String name;
  final int age;

  Person(this.name, this.age);
}
```

  使用：

```dart
jsonEncode(p, toEncodable: (object) {
    return "{\"name\": ${(object as Person).name},\"age\": ${(object).age}}";
});
```

  

#### 解码

  将 json 解码为 dart 对象

```dart
var json = {"name":"Alice","age":30}

print(jsonDecode(p)['age']);
print(jsonDecode(p)['name']);
```

  **注意**：解码后的 dart 对象，不能通过 `.(点)属性名` 的方式访问，因为使用`jsonDecode`将JSON字符串解码后，得到的结果通常是一个`Map<String, dynamic>`对象，直接访问会报错，使用 `[属性名]` 方式访问。

  如果想通过 `.(点)属性名` 的方式访问，可以通过下面方式，如：

```dart
class Person {
  final String name;
  final int age;

  Person(this.name, this.age);

  factory Person.fromJson(Map<String, dynamic> json) {
    return Person(
      json['name'],
      json['age'],
    );
  }
}
```

  使用

```dart
void main() {
  var jsonString = '{"name": "Alice", "age": 30}';

  var decodedData = jsonDecode(jsonString);
  Person person = Person.fromJson(decodedData);

  print('Name: ${person.name}, Age: ${person.age}');
}
```

​    **`json.decode` 和 `jsonDecode` 实际上是同一个函数**

  

## Fultte

### 简介

### 内置组件

#### Text

  Text widget 是单一样式的文本字符串。根据布局限制，该字符串可能会跨行显示，也可能在同一行显示。

```dart
Text(
  String data, {
  Key? key,
  TextStyle? style,
  StrutStyle? strutStyle,
  TextAlign? textAlign,
  TextDirection? textDirection,
  Locale? locale,
  bool? softWrap,
  TextOverflow? overflow,
  double? textScaleFactor,
  TextScaler? textScaler,
  int? maxLines,
  String? semanticsLabel,
  TextWidthBasis? textWidthBasis,
  TextHeightBehavior? textHeightBehavior,
  Color? selectionColor,
})
```

* data：需要显示的字符串

* key：组件的唯一标识

* textStyle：设置文字的样式（TextStyle）

* strutStyle：定义文字的基线（StrutStyle）

* textAlign：定义文字水平对齐方式（TextAlign）

* textDirection：定义文字书写方向，如`ltr`（从左到右）、`rtl`从右到左

* locale：根据本地信息选择字体（locale），如：`Locale.fromSubtags(languageCode: "zh", countryCode: "CN"),`

* softWrap：超出的文本是否换行显示，默认为 true

* overflow：超出的文本如何显示，一般是` overflow: TextOverflow.ellipsis,`超出的部分用`...`代替

* textScaleFactor：缩放文本大小，如：`textScaleFactor: 1.2,`。

  * **注意：textScaleFactor 已被废弃，使用 textScaler 代替**

* textScaler：缩放文本大小，如：`textScaler: TextScaler.linear(1.5),`

* maxLines：文本最多显示的行数，（设置这个属性，softWrap将失效）

* semanticsLabel：开发者为可访问性目的提供额外的上下文信息。`SemanticsLabel` 的作用是为屏幕阅读器和其他辅助技术提供关于UI元素的描述

  ```dart
  IconButton(
    icon: Icon(Icons.add),
    onPressed: () {},
    semanticsLabel: 'Add item', // 为辅助技术提供描述
  ),
  ```

  在这个例子中，即使用户看不到图标，辅助技术也能读出"Add item"，帮助他们理解按钮的功能。

* textWidthBasis：用于控制文本的宽度计算方式。这个属性主要影响那些在有限宽度的容器中显示的文本，尤其是当文本需要自动换行时。

  * **longestLine**：文本的宽度基于最长的单独一行。这意味着即使在有限的宽度内，文本也不会强制换行到第二行，除非最长的那一行超出了可用空间。
  * **percent**：允许你指定一个百分比作为文本的宽度基础。这需要配合`widthFactor`属性一起使用，以计算出相对于给定百分比的宽度。

* textHeightBehavior：控制`Text` widget中字体的高度行为，允许你自定义文本行高（line height）的计算方式。默认情况下，Flutter会根据字体的内置行高信息来计算文本的行间距，但通过`textHeightBehavior`，你可以覆盖这个默认行为，以实现特定的行高需求。

* selectionColor：绘制被选中的文字的颜色

#### TextStyle

  `TextStyle`用于指定文本显示的样式如颜色、字体、粗细、背景等

```dart
(new) TextStyle TextStyle({
  bool inherit = true,
  Color? color,
  Color? backgroundColor,
  double? fontSize,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  double? letterSpacing,
  double? wordSpacing,
  TextBaseline? textBaseline,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  Locale? locale,
  Paint? foreground,
  Paint? background,
  List<Shadow>? shadows,
  List<FontFeature>? fontFeatures,
  List<FontVariation>? fontVariations,
  TextDecoration? decoration,
  Color? decorationColor,
  TextDecorationStyle? decorationStyle,
  double? decorationThickness,
  String? debugLabel,
  String? fontFamily,
  List<String>? fontFamilyFallback,
  String? package,
  TextOverflow? overflow,
})
```

  下面是一个例子：

```dart
Text("Hello world",
  style: TextStyle(
    color: Colors.blue,
    fontSize: 18.0,
    height: 1.2,  
    fontFamily: "Courier",
    background: Paint()..color=Colors.yellow,
    decoration:TextDecoration.underline,
    decorationStyle: TextDecorationStyle.dashed
  ),
);
```

  效果：

![3-3](data:image/png;base64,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)

- `height`：该属性用于指定行高，但它并不是一个绝对值，而是一个因子，具体的行高等于`fontSize` * `height`。（如果要设置行高为60px，字体大小为20px，那么 height 设置为 3）
- `fontFamily` ：由于不同平台默认支持的字体集不同，所以在手动指定字体时一定要先在不同平台测试一下。
- `inherit`：是否继承父 widget 的文本样式，默认为 true。

#### TextSpan

  不可变的文本。`TextSpan` 允许你在同一段文本中混合不同的样式，如颜色、字体大小、粗体、斜体、下划线等。

  如果我们需要对一个 Text 内容的不同部分按照不同的样式显示，这时就可以使用`TextSpan`，它代表文本的一个“片段”。

```dart
TextSpan TextSpan({
  String? text,
  List<InlineSpan>? children,
  TextStyle? style,
  GestureRecognizer? recognizer,
  MouseCursor? mouseCursor,
  void Function(PointerEnterEvent)? onEnter,
  void Function(PointerExitEvent)? onExit,
  String? semanticsLabel,
  Locale? locale,
  bool? spellOut,
})
```

* text：表示需要设置的文本
* children：嵌套的文本

  需要配合`Text.rich()`或者`TextRich`使用

```dart
Text.rich(TextSpan(
    children: [
     TextSpan(
       text: "Home: "
     ),
     TextSpan(
       text: "https://flutterchina.club",
       style: TextStyle(
         color: Colors.blue
       ),  
       recognizer: _tapRecognizer
     ),
    ]
))
```

- 上面代码中，我们通过 TextSpan 实现了一个基础文本片段和一个链接片段，然后通过`Text.rich` 方法将`TextSpan` 添加到 Text 中，之所以可以这样做，是因为 Text 其实就是 RichText 的一个包装，而RichText 是可以显示多种样式(富文本)的 widget。
- `_tapRecognizer`，它是点击链接后的一个处理器（代码已省略），关于手势识别的更多内容我们将在后面单独介绍

#### RichText

  `RichText` 是Flutter中的一个核心组件，用于显示富文本，即包含多种格式（如不同颜色、大小、样式）的文本。它允许你创建复杂的文本布局，其中每个部分可以有不同的样式

```dart
RichText RichText({
  Key? key,
  required InlineSpan text,
  TextAlign textAlign = TextAlign.start,
  TextDirection? textDirection,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  double textScaleFactor = 1.0,
  TextScaler textScaler = TextScaler.noScaling,
  int? maxLines,
  Locale? locale,
  StrutStyle? strutStyle,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  TextHeightBehavior? textHeightBehavior,
  SelectionRegistrar? selectionRegistrar,
  Color? selectionColor,
})
```

* text：需要显示的文本

```dart
RichText(
  text: TextSpan(
    children: [
      TextSpan(text: 'Hello, ', style: TextStyle(color: Colors.black)),
      TextSpan(text: 'world!', style: TextStyle(color: Colors.blue, fontWeight: FontWeight.bold)),
    ],
  ),
),
```

  在这个例子中，"Hello," 是黑色的，而 "world!" 是蓝色且加粗的。

#### DefaultTextStyle

  设置默认的文本样式。

```dart
(new) DefaultTextStyle DefaultTextStyle({
  Key? key,
  required TextStyle style,
  TextAlign? textAlign,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  int? maxLines,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  TextHeightBehavior? textHeightBehavior,
  required Widget child,
})
```

* style：设置 Widget 树中文本默认样式
* child：子代 Widget 

  在 Widget 树中，文本的样式默认是可以被继承的（子类文本类组件未指定具体样式时可以使用 Widget 树中父级设置的默认样式），因此，如果在 Widget 树的某一个节点处设置一个默认的文本样式，那么该节点的子树中所有文本都会默认使用这个样式，而`DefaultTextStyle`正是用于设置默认文本样式的。下面我们看一个例子：

```dart
DefaultTextStyle(
  //1.设置文本默认样式  
  style: TextStyle(
    color:Colors.red,
    fontSize: 20.0,
  ),
  textAlign: TextAlign.start,
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: <Widget>[
      Text("hello world"),
      Text("I am Jack"),
      Text("I am Jack",
        style: TextStyle(
          inherit: false, //2.不继承默认样式
          color: Colors.grey
        ),
      ),
    ],
  ),
);
```

  上面代码中，我们首先设置了一个默认的文本样式，即字体为20像素(逻辑像素)、颜色为红色。然后通过`DefaultTextStyle` 设置给了子树 Column 节点处，这样一来 Column 的所有子孙 Text 默认都会继承该样式，除非 Text 显示指定不继承样式，如代码中注释2。示例运行效果如图：

![3-5](https://book.flutterchina.club/assets/img/3-5.bb214e70.png)

#### 字体

  可以在 Flutter 应用程序中使用不同的字体。例如，我们可能会使用设计人员创建的自定义字体，或者其他第三方的字体，如 [Google Fonts (opens new window)](https://fonts.google.com/)中的字体。本节将介绍如何为 Flutter 应用配置字体，并在渲染文本时使用它们。

  在 Flutter 中使用字体分两步完成。首先在`pubspec.yaml`中声明它们，以确保它们会打包到应用程序中。然后通过[`TextStyle` (opens new window)](https://docs.flutter.io/flutter/painting/TextStyle-class.html)属性使用字体

**声明**

  要将字体文件打包到应用中，和使用其他资源一样，要先在`pubspec.yaml`中声明它。然后将字体文件复制到在`pubspec.yaml`中指定的位置，如：

```yaml
flutter:
  fonts:
    - family: Raleway
      fonts:
        - asset: assets/fonts/Raleway-Regular.ttf
        - asset: assets/fonts/Raleway-Medium.ttf
          weight: 500
        - asset: assets/fonts/Raleway-SemiBold.ttf
          weight: 600
    - family: AbrilFatface
      fonts:
        - asset: assets/fonts/abrilfatface/AbrilFatface-Regular.ttf
```

**使用**

```dart
// 声明文本样式
const textStyle = const TextStyle(
  fontFamily: 'Raleway',
);

// 使用文本样式
var buttonText = const Text(
  "Use the font for this text",
  style: textStyle,
);
```

#### ElevatedButton

  ElevatedButton` 即"漂浮"按钮，它默认带有阴影和灰色背景。按下后，阴影会变大

```dart
(new) ElevatedButton ElevatedButton({
  Key? key,
  required void Function()? onPressed,
  void Function()? onLongPress,
  void Function(bool)? onHover,
  void Function(bool)? onFocusChange,
  ButtonStyle? style,
  FocusNode? focusNode,
  bool autofocus = false,
  Clip? clipBehavior,
  WidgetStatesController? statesController,
  required Widget? child,
  IconAlignment iconAlignment = IconAlignment.start,
})
```

* onPressed：一个方法，当按下按钮，抬起时触发事件，传入 `null` 时，按钮将会被禁用。

* child：子组件

* style：定义按钮样式

  ```dart
  style: ElevatedButton.styleFrom(
    foregroundColor: Colors.white, // 按钮文字颜色
    backgroundColor: Colors.blue, // 按钮颜色
    shape: RoundedRectangleBorder(
      // 自定义按钮形状
      borderRadius: BorderRadius.circular(24.0), // 圆角半径
    ),
  ),
  ```

    还可以使用 ButtonStyle 定义

#### FilledButton

  填充按钮，

#### TextButton

  `TextButton`即文本按钮，默认背景透明并不带阴影。按下后，会有背景色

```dart
(new) TextButton TextButton({
  Key? key,
  required void Function()? onPressed,
  void Function()? onLongPress,
  void Function(bool)? onHover,
  void Function(bool)? onFocusChange,
  ButtonStyle? style,
  FocusNode? focusNode,
  bool autofocus = false,
  Clip? clipBehavior,
  WidgetStatesController? statesController,
  bool? isSemanticButton = true,
  required Widget child,
  IconAlignment iconAlignment = IconAlignment.start,
})
```

* onPressed：一个方法，当按下按钮，抬起时触发事件

* child：子组件

* style：定义按钮样式

  ```dart
  // TextButton ElevatedButton 都可以
  style: ElevatedButton.styleFrom(
    foregroundColor: Colors.white, // 按钮文字
    backgroundColor: Colors.blue, // 按钮颜色
    shape: RoundedRectangleBorder(
      // 自定义按钮形状
      borderRadius: BorderRadius.circular(24.0), // 圆角半径
    ),
  ),
  ```

    还可以使用 ButtonStyle 定义

  **示例：**

  ```dart
  TextButton(
      child: Text("normal"),
      autofocus: true,
      onPressed: () {
        print("按下按钮");
      },
      style: TextButton.styleFrom(
        foregroundColor: Colors.white,
        backgroundColor: Colors.red, // 按钮文本颜色
        shape: RoundedRectangleBorder(
          // 自定义按钮形状
          borderRadius: BorderRadius.circular(5.0), // 圆角半径
        ),
      ),
  ),
  ```

#### OutlinedButton

`OutlinedButton`默认有一个边框，不带阴影且背景透明。按下后，边框颜色会变亮、同时出现背景和阴影(较弱)

  ```dart
  (new) OutlinedButton OutlinedButton({
    Key? key,
    required void Function()? onPressed,
    void Function()? onLongPress,
    void Function(bool)? onHover,
    void Function(bool)? onFocusChange,
    ButtonStyle? style,
    FocusNode? focusNode,
    bool autofocus = false,
    Clip? clipBehavior,
    WidgetStatesController? statesController,
    required Widget? child,
    IconAlignment iconAlignment = IconAlignment.start,
  })
  ```

需要的参数和 TextButton 相同

示例：

```dart
OutlinedButton(
  child: Text("normal"),
  onPressed: () {},
)
```

#### IconButton

  `IconButton`是一个可点击的Icon，不包括文字，默认没有背景，点击后会出现背景

```dart
(new) IconButton IconButton({
  Key? key,
  double? iconSize,
  VisualDensity? visualDensity,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  double? splashRadius,
  Color? color,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  Color? splashColor,
  Color? disabledColor,
  required void Function()? onPressed,
  MouseCursor? mouseCursor,
  FocusNode? focusNode,
  bool autofocus = false,
  String? tooltip,
  bool? enableFeedback,
  BoxConstraints? constraints,
  ButtonStyle? style,
  bool? isSelected,
  Widget? selectedIcon,
  required Widget icon,
})
```

* icon：图标按钮的图标
* onPressed：按钮抬起事件
* iconSize：icon大小

**示例：**

```dart
IconButton(
  icon: Icon(Icons.thumb_up),
  onPressed: () {},
)
```

#### 带图标的按钮

  `ElevatedButton`、`TextButton`、`OutlinedButton`都有一个`icon` 构造函数，通过它可以轻松创建带图标的按钮

```dart
(new) ElevatedButton ElevatedButton.icon({
  Key? key,
  required void Function()? onPressed,
  void Function()? onLongPress,
  void Function(bool)? onHover,
  void Function(bool)? onFocusChange,
  ButtonStyle? style,
  FocusNode? focusNode,
  bool? autofocus,
  Clip? clipBehavior,
  WidgetStatesController? statesController,
  Widget? icon,
  required Widget label,
  IconAlignment iconAlignment = IconAlignment.start,
})

(new) TextButton TextButton.icon({
  Key? key,
  required void Function()? onPressed,
  void Function()? onLongPress,
  void Function(bool)? onHover,
  void Function(bool)? onFocusChange,
  ButtonStyle? style,
  FocusNode? focusNode,
  bool? autofocus,
  Clip? clipBehavior,
  WidgetStatesController? statesController,
  Widget? icon,
  required Widget label,
  IconAlignment iconAlignment = IconAlignment.start,
})
    
(new) OutlinedButton OutlinedButton.icon({
  Key? key,
  required void Function()? onPressed,
  void Function()? onLongPress,
  ButtonStyle? style,
  FocusNode? focusNode,
  bool? autofocus,
  Clip? clipBehavior,
  WidgetStatesController? statesController,
  Widget? icon,
  required Widget label,
  IconAlignment iconAlignment = IconAlignment.start,
})
```

**示例：**

```dart
ElevatedButton.icon(
  icon: Icon(Icons.send),
  label: Text("发送"),
  onPressed: _onPressed,
),
OutlinedButton.icon(
  icon: Icon(Icons.add),
  label: Text("添加"),
  onPressed: _onPressed,
),
TextButton.icon(
  icon: Icon(Icons.info),
  label: Text("详情"),
  onPressed: _onPressed,
),
```

#### 图片

  Flutter 中，我们可以通过`Image`组件来加载并显示图片，`Image`的数据源可以是asset、文件、内存以及网络。

##### ImageProvider

  `ImageProvider` 是一个抽象类，主要定义了图片数据获取的接口`load()`，从不同的数据源获取图片需要实现不同的`ImageProvider` ，如`AssetImage`是实现了从Asset中加载图片的 ImageProvider，而`NetworkImage` 实现了从网络加载图片的 ImageProvider。

**从网络加载图片**： 使用 `NetworkImage` 类，它继承自 `ImageProvider` 并加载来自 URL 的图片

```dart
Image.network(
 'https://example.com/image.jpg', // 图片URL
 imageProvider: NetworkImage('https://example.com/image.jpg'), // 使用 NetworkImage 提供器
)
```

**从资产目录加载图片**： 使用 `AssetImage` 类，它加载项目 assets 目录中的图片。

```dart
Image.asset(
 'assets/images/image.jpg', // 资产路径
)
```

**从内存中加载图片**： 使用 `MemoryImage` 类，它加载已存在于内存中的图片字节数组。

```dart
Image.memory(
 Uint8List imageData, // 图片的字节数组
)
```

**从文件加载图片**： 使用 `FileImage` 类，它加载本地文件系统的图片文件

```dart
Image.file(
 File('/path/to/image.jpg'), // 图片文件路径
)
```

**使用 `ImageProvider` 的缓存功能**： Flutter 会自动缓存 `ImageProvider` 加载的图片，以提高性能。如果图片已经加载过，它将从缓存中获取，而不是重新加载。**错误处理**： 可以使用 `ErrorWidget` 或自定义的错误小部件处理加载失败的情况。

```dart
Image(
  image: NetworkImage('https://example.com/image.jpg'),
  errorBuilder: (BuildContext context, Object error, StackTrace stackTrace) {
     return Text('Image could not be loaded');
  },
)
```

##### Image

  `Image` widget 有一个必选的`image`参数，它对应一个 ImageProvider。下面我们分别演示一下如何从 asset 和网络加载图片。

**从asset中加载图片**

  在工程根目录下创建一个`images目录`，并将图片 avatar.png 拷贝到该目录。

  在`pubspec.yaml`中的`flutter`部分添加如下内容：

```yaml
  assets:
    - images/avatar.png
```

  加载该图片

```dart
Image(
  image: AssetImage("images/avatar.png"),
  width: 100.0
);
```

  Image也提供了一个快捷的构造函数`Image.asset`用于从asset中加载、显示图片：

```dart
Image.asset("images/avatar.png",
  width: 100.0,
)
```

  **如果没有加载出来，可能需要重启**

**从网络加载图片**

`NetworkImage` 可以加载网络图片，例如：

```dart
Image(
  image: NetworkImage(
      // 有 cors 限制
 "https://i.pximg.net/img-original/img/2023/11/01/05/53/38/113035541_p0.png"),
  width: 100.0,
)
```

Image也提供了一个快捷的构造函数`Image.network`用于从网络加载、显示图片：

```dart
Image.network(
  "https://i.pximg.net/img-original/img/2023/11/01/05/53/38/113035541_p0.png",
  width: 100.0,
)
```

  加载网络图片需要某些限制：

* **网络权限**：确保应用拥有访问网络的权限。在AndroidManifest.xml（对于Android）或Info.plist（对于iOS）中，需要明确声明网络访问权限。
* **跨域资源共享（CORS）**：服务器需要正确配置CORS策略，允许你的应用域名或IP地址访问图片资源。否则，图片可能无法加载。
* **安全策略**：如果图片资源位于HTTPS服务器上，而你的应用也在HTTPS环境下运行，确保没有混合内容问题。现代浏览器和Flutter应用默认阻止非安全内容（HTTP）在安全页面（HTTPS）上加载。
* **超时与错误处理**：`NetworkImage` 默认有超时机制，如果图片加载时间过长，可能会失败。你应该提供错误处理逻辑，比如使用`Image`的`errorBuilder`属性。
* **图片大小限制**：虽然`NetworkImage`本身没有直接限制图片大小，但网络请求和加载过程中可能会受到设备或应用层面的限制。例如，Spring Boot应用默认限制上传文件大小为1MB，这可能间接影响大图片的加载。如果图片过大，可能需要在服务器端进行优化或调整客户端的接收限制。
* **性能考量**：加载大型图片或大量图片可能影响应用性能，特别是对于移动设备。考虑使用图片懒加载、图片压缩或适应不同屏幕尺寸的图片来优化性能。
* **HTTPS要求**：部分平台或政策可能要求所有网络请求必须通过HTTPS进行，确保你的图片URL是HTTPS开头。
* **代理与防火墙**：如果用户处于企业网络或使用了代理，可能需要特殊配置以允许图片加载。

**参数**

```dart
(new) Image Image({
  Key? key,
  required ImageProvider<Object> image,
  Widget Function(BuildContext, Widget, int?, bool)? frameBuilder,
  Widget Function(BuildContext, Widget, ImageChunkEvent?)? loadingBuilder,
  Widget Function(BuildContext, Object, StackTrace?)? errorBuilder,
  String? semanticLabel,
  bool excludeFromSemantics = false,
  double? width,
  double? height,
  Color? color,
  Animation<double>? opacity,
  BlendMode? colorBlendMode,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  Rect? centerSlice,
  bool matchTextDirection = false,
  bool gaplessPlayback = false,
  bool isAntiAlias = false,
  FilterQuality filterQuality = FilterQuality.low,
})
```



#### icon

  Flutter 中，可以像Web开发一样使用 iconfont，iconfont 即“字体图标”，它是将图标做成字体文件，然后通过指定不同的字符而显示不同的图片。

> 在字体文件中，每一个字符都对应一个位码，而每一个位码对应一个显示字形，不同的字体就是指字形不同，即字符对应的字形是不同的。而在iconfont中，只是将位码对应的字形做成了图标，所以不同的字符最终就会渲染成不同的图标。

在Flutter开发中，iconfont和图片相比有如下优势：

1. 体积小：可以减小安装包大小。
2. 矢量的：iconfont都是矢量图标，放大不会影响其清晰度。
3. 可以应用文本样式：可以像文本一样改变字体图标的颜色、大小对齐等。
4. 可以通过TextSpan和文本混用。

##### 使用Material Design字体图标

lutter默认包含了一套Material Design的字体图标，在`pubspec.yaml`文件中的配置如下

```yaml
flutter:
  uses-material-design: true
```

Material Design所有图标可以在其官网查看：https://material.io/tools/icons/

我们看一个简单的例子：

```dart
String icons = "";
// accessible: 0xe03e
icons += "\uE03e";
// error:  0xe237
icons += " \uE237";
// fingerprint: 0xe287
icons += " \uE287";

Text(
  icons,
  style: TextStyle(
    fontFamily: "MaterialIcons",
    fontSize: 24.0,
    color: Colors.green,
  ),
);
```

  通过这个示例可以看到，使用图标就像使用文本一样，但是这种方式需要我们提供每个图标的码点，这对开发者并不友好，所以，Flutter封装了`IconData`和`Icon`来专门显示字体图标，上面的例子也可以用如下方式实现：

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.center,
  children: <Widget>[
    Icon(Icons.accessible,color: Colors.green),
    Icon(Icons.error,color: Colors.green),
    Icon(Icons.fingerprint,color: Colors.green),
  ],
)
```

`Icons`类中包含了所有Material Design图标的`IconData`静态变量定义。

##### 使用自定义字体图标

  我们也可以使用自定义字体图标。iconfont.cn上有很多字体图标素材，我们可以选择自己需要的图标打包下载后，会生成一些不同格式的字体文件，在Flutter中，我们使用ttf格式即可。

假设我们项目中需要使用一个书籍图标和微信图标，我们打包下载后导入：

1. 导入字体图标文件；这一步和导入字体文件相同，假设我们的字体图标文件保存在项目根目录下，路径为"fonts/iconfont.ttf"：

   ```yaml
   fonts:
     - family: myIcon  #指定一个字体名
       fonts:
         - asset: fonts/iconfont.ttf
   ```

2. 为了使用方便，我们定义一个`MyIcons`类，功能和`Icons`类一样：将字体文件中的所有图标都定义成静态变量：

   ```dart
   class MyIcons{
     // book 图标
     static const IconData book = const IconData(
         0xe614, 
         fontFamily: 'myIcon', 
         matchTextDirection: true
     );
     // 微信图标
     static const IconData wechat = const IconData(
         0xec7d,  
         fontFamily: 'myIcon', 
         matchTextDirection: true
     );
   }
   ```

3. 使用

   ```dart
   Row(
     mainAxisAlignment: MainAxisAlignment.center,
     children: <Widget>[
       Icon(MyIcons.book,color: Colors.purple),
       Icon(MyIcons.wechat,color: Colors.green),
     ],
   )
   ```

#### Row

  `Row` 是 Flutter 中的一个布局小部件，用于在水平方向上组织其子小部件。它允许你在一个行内水平排列多个元素，就像 HTML 中的 `<div>` 标签一样。`Row` 适用于创建水平布局，如导航栏、工具栏、按钮组等。定义如下：

```dart
(new) Row Row({
  Key? key,
  MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
  MainAxisSize mainAxisSize = MainAxisSize.max,
  CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  TextBaseline? textBaseline,
  List<Widget> children = const <Widget>[],
})
```

- `textDirection`：表示水平方向子组件的布局顺序(是从左往右还是从右往左)，默认为系统当前Locale环境的文本方向(如中文、英语都是从左往右，而阿拉伯语是从右往左)。
- `mainAxisSize`：表示`Row`在主轴(水平)方向占用的空间，默认是`MainAxisSize.max`，表示尽可能多的占用水平方向的空间，此时无论子 widgets 实际占用多少水平空间，`Row`的宽度始终等于水平方向的最大宽度；而`MainAxisSize.min`表示尽可能少的占用水平空间，当子组件没有占满水平剩余空间，则`Row`的实际宽度等于所有子组件占用的水平空间；
- `mainAxisAlignment`：表示子组件在`Row`所占用的水平空间内对齐方式，如果`mainAxisSize`值为`MainAxisSize.min`，则此属性无意义，因为子组件的宽度等于`Row`的宽度。只有当`mainAxisSize`的值为`MainAxisSize.max`时，此属性才有意义，`MainAxisAlignment.start`表示沿`textDirection`的初始方向对齐，如`textDirection`取值为`TextDirection.ltr`时，则`MainAxisAlignment.start`表示左对齐，`textDirection`取值为`TextDirection.rtl`时表示从右对齐。而`MainAxisAlignment.end`和`MainAxisAlignment.start`正好相反；`MainAxisAlignment.center`表示居中对齐。读者可以这么理解：`textDirection`是`mainAxisAlignment`的参考系。
- `verticalDirection`：表示`Row`纵轴（垂直）的对齐方向，默认是`VerticalDirection.down`，表示从上到下。
- `crossAxisAlignment`：表示子组件在纵轴方向的对齐方式，`Row`的高度等于子组件中最高的子元素高度，它的取值和`MainAxisAlignment`一样(包含`start`、`end`、 `center`三个值)，不同的是`crossAxisAlignment`的参考系是`verticalDirection`，即`verticalDirection`值为`VerticalDirection.down`时`crossAxisAlignment.start`指顶部对齐，`verticalDirection`值为`VerticalDirection.up`时，`crossAxisAlignment.start`指底部对齐；而`crossAxisAlignment.end`和`crossAxisAlignment.start`正好相反；
- `children` ：子组件数组。

**示例：**

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween, // 子小部件平均分配空间，间距相等
  crossAxisAlignment: CrossAxisAlignment.center, // 子小部件居中对齐
  children: [
    Expanded( // 该子小部件占据剩余空间
      child: Text('First Column'),
    ),
    Text('Second Column'),
    Text('Third Column'),
  ],
)
```

另一个示例：

```dart
Column(
  //测试Row对齐方式，排除Column默认居中对齐的干扰
  crossAxisAlignment: CrossAxisAlignment.start,
  children: <Widget>[
    Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: <Widget>[
        Text(" hello world "),
        Text(" I am Jack "),
      ],
    ),
    Row(
      mainAxisSize: MainAxisSize.min,
      mainAxisAlignment: MainAxisAlignment.center,
      children: <Widget>[
        Text(" hello world "),
        Text(" I am Jack "),
      ],
    ),
    Row(
      mainAxisAlignment: MainAxisAlignment.end,
      textDirection: TextDirection.rtl,
      children: <Widget>[
        Text(" hello world "),
        Text(" I am Jack "),
      ],
    ),
    Row(
      crossAxisAlignment: CrossAxisAlignment.start,  
      verticalDirection: VerticalDirection.up,
      children: <Widget>[
        Text(" hello world ", style: TextStyle(fontSize: 30.0),),
        Text(" I am Jack "),
      ],
    ),
  ],
);
```

  第一个`Row`很简单，默认为居中对齐；

  第二个`Row`，由于`mainAxisSize`值为`MainAxisSize.min`，`Row`的宽度等于两个`Text`的宽度和，所以对齐是无意义的，所以会从左往右显示；

  第三个`Row`设置`textDirection`值为`TextDirection.rtl`，所以子组件会从右向左的顺序排列，而此时`MainAxisAlignment.end`表示左对齐，所以最终显示结果就是图中第三行的样子；

  第四个 Row 测试的是纵轴的对齐方式，由于两个子 Text 字体不一样，所以其高度也不同，我们指定了`verticalDirection`值为`VerticalDirection.up`，即从低向顶排列，而此时`crossAxisAlignment`值为`CrossAxisAlignment.start`表示底对齐。

#### Column

  `Column` 是 Flutter 中另一个布局小部件，用于在垂直方向上组织其子小部件。它与 `Row` 类似，但它的主轴是垂直的，即从上到下（在大多数语言中）。`Column` 通常用于创建垂直布局，如列表、表单或堆叠元素。定义如下：

```dart
(new) Column Column({
  Key? key,
  MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
  MainAxisSize mainAxisSize = MainAxisSize.max,
  CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  TextBaseline? textBaseline,
  List<Widget> children = const <Widget>[],
})
```

**示例：**

```dart
Column(
  crossAxisAlignment: CrossAxisAlignment.center,
  children: <Widget>[
    Text("hi"),
    Text("world"),
  ],
);
```

- 由于我们没有指定`Column`的`mainAxisSize`，所以使用默认值`MainAxisSize.max`，则`Column`会在垂直方向占用尽可能多的空间，此例中会占满整个屏幕高度。
- 由于我们指定了 `crossAxisAlignment` 属性为`CrossAxisAlignment.center`，那么子项在`Column`纵轴方向（此时为水平方向）会居中对齐。注意，在水平方向对齐是有边界的，总宽度为`Column`占用空间的实际宽度，而实际的宽度取决于子项中宽度最大的Widget。在本例中，`Column`有两个子Widget，而显示“world”的`Text`宽度最大，所以`Column`的实际宽度则为`Text("world")` 的宽度，所以居中对齐后`Text("hi")`会显示在`Text("world")`的中间部分。

**实际上，`Row`和`Column`都只会在主轴方向占用尽可能大的空间，而纵轴的长度则取决于他们最大子元素的长度**。如果我们想让本例中的两个文本控件在整个手机屏幕中间对齐，我们有两种方法：

- 将`Column`的宽度指定为屏幕宽度；这很简单，我们可以通过`ConstrainedBox`或`SizedBox`（我们将在后面章节中专门介绍这两个Widget）来强制更改宽度限制，例如：

  ```dart
  ConstrainedBox(
    constraints: BoxConstraints(minWidth: double.infinity), 
    child: Column(
      crossAxisAlignment: CrossAxisAlignment.center,
      children: <Widget>[
        Text("hi"),
        Text("world"),
      ],
    ),
  );
  ```

- 将`minWidth`设为`double.infinity`，可以使宽度占用尽可能多的空间。

- 使用`Center` 组件；

#### Flex

  `Flex` 是 Flutter 中一个灵活的布局小部件，它是 `Row` 和 `Column` 的通用版本，允许你创建既可以在水平方向也可以在垂直方向上布局的动态界面。`Flex` 通过其 `direction` 属性来确定布局是沿着水平轴（`Axis.horizontal`）还是垂直轴（`Axis.vertical`），从而实现类似 `Row` 或 `Column` 的功能。**因为`Row`和`Column`都继承自`Flex`**，参数基本相同，所以能使用Flex的地方基本上都可以使用`Row`或`Column`。`Flex`本身功能是很强大的，它也可以和`Expanded`组件配合实现弹性布局。

```dart
(new) Flex Flex({
  Key? key,
  required Axis direction,
  MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
  MainAxisSize mainAxisSize = MainAxisSize.max,
  CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  TextBaseline? textBaseline,
  Clip clipBehavior = Clip.none,
  List<Widget> children = const <Widget>[],
})
```

* direction：弹性布局的方向, Row默认为水平方向，Column默认为垂直方向

**示例：**

```dart
Flex(
  direction: Axis.vertical, // 设置为垂直布局，类似 Column
  mainAxisAlignment: MainAxisAlignment.center, // 主轴居中对齐
  crossAxisAlignment: CrossAxisAlignment.start, // 交叉轴靠左对齐
  children: [
    Text('Item 1'),
    Flexible( // 第二个子项占据剩余空间
      child: Container(height: 100, color: Colors.amber),
    ),
    Text('Item 2'),
  ],
)
```

#### Expanded

  `Expanded` 是 Flutter 中一个特殊的布局小部件，用于在 `Flex`（如 `Row` 或 `Column`）中占据剩余空间。它是一个轻量级的包装器，用于指定子小部件应该在主轴上扩展并占据尽可能多的空间。`Expanded` 只能在 `Flex` 的子列表中使用，并且只能有一个父 `Flex`。因为 `Row`和`Column` 都继承自 Flex，所以 Expanded 也可以作为它们的孩子。

```dart
(new) Expanded Expanded({
  Key? key,
  int flex = 1,
  required Widget child,
})
```

  `flex`参数为弹性系数，如果为 0 或`null`，则`child`是没有弹性的，即不会被扩伸占用的空间。如果大于0，所有的`Expanded`按照其 flex 的比例来分割主轴的全部空闲空间。下面我们看一个例子：

```dart
Row(
  children: [
    Expanded( // 占据一半空间
      child: Container(
        color: Colors.blue,
      ),
    ),
    Expanded( // 占据另一半空间
      flex: 2, // 这个会占据更多的空间，因为 flex 为2
      child: Container(
        color: Colors.red,
      ),
    ),
  ],
)
```

#### wrap

  `Wrap` 组件。`Wrap` 是 Flutter 中一个布局小部件，用于在需要时换行排列其子小部件。它类似于文本中的单词换行，当一行无法容纳所有子小部件时，它们会在下一行开始。`Wrap` 适用于创建可自适应的布局，尤其是当子小部件大小不固定或需要在有限空间内排列时。

```dart
(new) Wrap Wrap({
  Key? key,
  Axis direction = Axis.horizontal,
  WrapAlignment alignment = WrapAlignment.start,
  double spacing = 0.0,
  WrapAlignment runAlignment = WrapAlignment.start,
  double runSpacing = 0.0,
  WrapCrossAlignment crossAxisAlignment = WrapCrossAlignment.start,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  Clip clipBehavior = Clip.none,
  List<Widget> children = const <Widget>[],
})
```

  有些属性和 row 、 column 相似

- `spacing`：主轴方向子widget的间距
- `runSpacing`：纵轴方向的间距
- `runAlignment`：纵轴方向的对齐方式

**示例：**

```dart
Wrap(
  spacing: 8.0, // 子小部件之间的水平间距
  runSpacing: 4.0, // 每行之间的垂直间距
  direction: Axis.horizontal, // 水平排列
  alignment: WrapAlignment.center, // 子小部件在行内的居中对齐
  crossAxisAlignment: WrapCrossAlignment.center, // 子小部件在交叉轴上的居中对齐
  children: [
    Text('Item 1'),
    Text('Item 2'),
    Text('Item 3'),
    Text('Item 4'),
    Text('Item 5'),
  ],
)
```

#### Flow

  `Flow` 是 Flutter 中一个比较复杂的布局小部件，用于创建自定义的流式布局。与 `Wrap` 不同，`Flow` 提供了更大的灵活性，允许开发者自定义每个子小部件的位置。`Flow` 通常用于需要精确控制子小部件布局的场景，例如动画效果、复杂的图文布局等。

  我们一般很少会使用`Flow`，因为其过于复杂，需要自己实现子 widget 的位置转换，在很多场景下首先要考虑的是`Wrap`是否满足需求。`Flow`主要用于一些需要自定义布局策略或性能要求较高(如动画中)的场景。`Flow`有如下优点：

- 性能好；`Flow`是一个对子组件尺寸以及位置调整非常高效的控件，`Flow`用转换矩阵在对子组件进行位置调整的时候进行了优化：在`Flow`定位过后，如果子组件的尺寸或者位置发生了变化，在`FlowDelegate`中的`paintChildren()`方法中调用`context.paintChild` 进行重绘，而`context.paintChild`在重绘时使用了转换矩阵，并没有实际调整组件位置。
- 灵活；由于我们需要自己实现`FlowDelegate`的`paintChildren()`方法，所以我们需要自己计算每一个组件的位置，因此，可以自定义布局策略。

缺点：

- 使用复杂。
- Flow 不能自适应子组件大小，必须通过指定父容器大小或实现`TestFlowDelegate`的`getSize`返回固定大小。

**示例：**

我们对六个色块进行自定义流式布局：

```dart
Flow(
  delegate: TestFlowDelegate(margin: EdgeInsets.all(10.0)),
  children: <Widget>[
    Container(width: 80.0, height:80.0, color: Colors.red,),
    Container(width: 80.0, height:80.0, color: Colors.green,),
    Container(width: 80.0, height:80.0, color: Colors.blue,),
    Container(width: 80.0, height:80.0,  color: Colors.yellow,),
    Container(width: 80.0, height:80.0, color: Colors.brown,),
    Container(width: 80.0, height:80.0,  color: Colors.purple,),
  ],
)
```

  实现TestFlowDelegate:

```dart
class TestFlowDelegate extends FlowDelegate {
  EdgeInsets margin;

  TestFlowDelegate({this.margin = EdgeInsets.zero});

  double width = 0;
  double height = 0;

  @override
  void paintChildren(FlowPaintingContext context) {
    var x = margin.left;
    var y = margin.top;
    //计算每一个子widget的位置
    for (int i = 0; i < context.childCount; i++) {
      var w = context.getChildSize(i)!.width + x + margin.right;
      if (w < context.size.width) {
        context.paintChild(i, transform: Matrix4.translationValues(x, y, 0.0));
        x = w + margin.left;
      } else {
        x = margin.left;
        y += context.getChildSize(i)!.height + margin.top + margin.bottom;
        //绘制子widget(有优化)
        context.paintChild(i, transform: Matrix4.translationValues(x, y, 0.0));
        x += context.getChildSize(i)!.width + margin.left + margin.right;
      }
    }
  }

  @override
  Size getSize(BoxConstraints constraints) {
    // 指定Flow的大小，简单起见我们让宽度尽可能大，但高度指定为200，
    // 实际开发中我们需要根据子元素所占用的具体宽高来设置Flow大小
    return Size(double.infinity, 200.0);
  }

  @override
  bool shouldRepaint(FlowDelegate oldDelegate) {
    return oldDelegate != this;
  }
}
```

  可以看到我们主要的任务就是实现`paintChildren`，它的主要任务是确定每个子widget位置。由于Flow不能自适应子widget的大小，我们通过在`getSize`返回一个固定大小来指定Flow的大小。

**示例：**

```dart
class CustomFlowDelegate extends FlowDelegate {
  @override
  bool shouldRebuild(covariant CustomFlowDelegate oldDelegate) => false;

  @override
  List<ChildLayoutDelegate> buildChildren(FlowParentData parentData, List<Widget> children) {
    return children.map((child) {
      final index = children.indexOf(child);
      return ChildLayoutDelegate(
        child: child,
        layoutData: BoxConstraints.tightFor(width: 50.0, height: 50.0),
        paintOffset: Offset(index * 50, 0.0),
      );
    }).toList();
  }
}

class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Flow(
      delegate: CustomFlowDelegate(),
      children: [
        Container(color: Colors.red),
        Container(color: Colors.green),
        Container(color: Colors.blue),
      ],
    );
  }
}
```

  在这个例子中，我们创建了一个 `CustomFlowDelegate`，它将每个子小部件定位在水平方向上，每个之间有50像素的间距。`Flow` 使用这个委托来决定子小部件的位置。请注意，这只是一个基本示例，实际使用时，`buildChildren` 方法可能会更复杂，以适应各种布局需求。

#### stack

  `Stack` 是 Flutter 中一个非常强大的布局小部件，它允许你将多个子小部件堆叠在一起，形成一种层叠的布局效果。`Stack` 的子小部件可以相互重叠，这对于创建覆盖效果、实现复杂的界面布局或者实现动画效果非常有用。

```dart
(new) Stack Stack({
  Key? key,
  AlignmentGeometry alignment = AlignmentDirectional.topStart,
  TextDirection? textDirection,
  StackFit fit = StackFit.loose,
  Clip clipBehavior = Clip.hardEdge,
  List<Widget> children = const <Widget>[],
})
```

- `alignment`：此参数决定如何去对齐没有定位（没有使用`Positioned`）或部分定位的子组件。所谓部分定位，在这里**特指没有在某一个轴上定位：**`left`、`right`为横轴，`top`、`bottom`为纵轴，只要包含某个轴上的一个定位属性就算在该轴上有定位。
- `textDirection`：和`Row`、`Wrap`的`textDirection`功能一样，都用于确定`alignment`对齐的参考系，即：`textDirection`的值为`TextDirection.ltr`，则`alignment`的`start`代表左，`end`代表右，即`从左往右`的顺序；`textDirection`的值为`TextDirection.rtl`，则alignment的`start`代表右，`end`代表左，即`从右往左`的顺序。
- `fit`：此参数用于确定**没有定位**的子组件如何去适应`Stack`的大小。`StackFit.loose`表示使用子组件的大小，`StackFit.expand`表示扩伸到`Stack`的大小。
- `clipBehavior`：此属性决定对超出`Stack`显示空间的部分如何剪裁，Clip枚举类中定义了剪裁的方式，Clip.hardEdge 表示直接剪裁，不应用抗锯齿，更多信息可以查看源码注释。

**实例：**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Center(
          child: Stack(
            alignment: Alignment.center, // 默认居中对齐
            overflow: Overflow.visible, // 默认裁剪溢出内容，可根据需要调整
            children: <Widget>[
              // 背景图
              Container(
                width: 200.0,
                height: 200.0,
                color: Colors.blueGrey,
              ),
              // 前景圆形图标，使用 Positioned 定位
              Positioned(
                top: 50.0,
                right: 50.0,
                child: CircleAvatar(
                  backgroundColor: Colors.amber,
                  radius: 30.0,
                  child: Icon(Icons.favorite, color: Colors.black),
                ),
              ),
            ],
          ),
        ),
      ),
    ),
  }
}
```

  在这个例子中，我们创建了一个 `Stack`，其中包含一个蓝色灰色的背景 `Container` 和一个位于右上方的黄色圆形图标（`CircleAvatar`）。通过 `Positioned`，我们精确地设置了圆形图标的坐标位置。`Stack` 的灵活性使得这种叠加布局变得简单易行。

#### Positioned

  `Positioned` 是 Flutter 中用于在 `Stack` 内定位子小部件的小部件。它允许你精确地设置子小部件相对于 `Stack` 边界的相对位置。`Positioned` 小部件只能作为 `Stack` 的直接子小部件，且在 `Stack` 中只能有一个 `Positioned` 或 `Positioned.fill` 的子小部件，因为它们会覆盖 `Stack` 的默认布局行为。

```dart
(new) Positioned Positioned({
  Key? key,
  double? left,
  double? top,
  double? right,
  double? bottom,
  double? width,
  double? height,
  required Widget child,
})
```

  `left`、`top` 、`right`、 `bottom`分别代表离`Stack`左、上、右、底四边的距离。`width`和`height`用于指定需要定位元素的宽度和高度。注意，`Positioned`的`width`、`height` 和其他地方的意义稍微有点区别，此处用于配合`left`、`top` 、`right`、 `bottom`来定位组件，举个例子，在水平方向时，你只能指定`left`、`right`、`width`三个属性中的两个，如指定`left`和`width`后，`right`会自动算出(`left`+`width`)，如果同时指定三个属性则会报错，垂直方向同理

#### Padding

  `Padding` 是 Flutter 中一个简单的小部件，用于在小部件周围添加内边距（padding）。它接受一个 `EdgeInsets` 参数，用于定义四个边缘（上、下、左、右）的内边距值。`Padding` 通常用于增加小部件与周围元素之间的空间，或者在设计中提供视觉缓冲。

```dart
(new) Padding Padding({
  Key? key,
  required EdgeInsetsGeometry padding,
  Widget? child,
})
```

  `EdgeInsetsGeometry`是一个抽象类，开发中，我们一般都使用`EdgeInsets`类，它是`EdgeInsetsGeometry`的一个子类，定义了一些设置填充的便捷方法。

#### EdgeInsets

  `EdgeInsets` 是 Flutter 中一个用于描述四边边距的对象，它可以用来定义 `Padding`、`BoxDecoration` 等小部件的内边距。`EdgeInsets` 提供了几种构造方法，可以根据需要创建不同的内边距样式。

- `fromLTRB(double left, double top, double right, double bottom)`：分别指定四个方向的填充。
- `all(double value)` : 所有方向均使用相同数值的填充。
- `only({left, top, right ,bottom })`：可以设置具体某个方向的填充(可以同时指定多个方向)。
- `symmetric({ vertical, horizontal })`：用于设置对称方向的填充，`vertical`指`top`和`bottom`，`horizontal`指`left`和`right`

```dart
Padding(
  //上下左右各添加16像素补白
  padding: const EdgeInsets.all(16),
  child: Column(
    //显式指定对齐方式为左对齐，排除对齐干扰
    crossAxisAlignment: CrossAxisAlignment.start,
    mainAxisSize: MainAxisSize.min,
    children: const <Widget>[
      Padding(
        //左边添加8像素补白
        padding: EdgeInsets.only(left: 8),
        child: Text("Hello world"),
      ),
      Padding(
        //上下各添加8像素补白
        padding: EdgeInsets.symmetric(vertical: 8),
        child: Text("I am Jack"),
      ),
      Padding(
        // 分别指定四个方向的补白
        padding: EdgeInsets.fromLTRB(20, 0, 20, 20),
        child: Text("Your friend"),
      )
    ],
  ),
);
```

#### DecoratedBox

  `DecoratedBox` 是 Flutter 中的一个小部件，用于装饰其子小部件的外观，比如背景颜色、边框或者阴影效果。它提供了一种简便的方式来改变小部件的视觉风格，而不影响其布局或功能。

```dart
(new) DecoratedBox DecoratedBox({
  Key? key,
  required Decoration decoration,
  DecorationPosition position = DecorationPosition.background,
  Widget? child,
})
```

- `decoration`：代表将要绘制的装饰，它的类型为`Decoration`。`Decoration`是一个抽象类，它定义了一个接口 `createBoxPainter()`，子类的主要职责是需要通过实现它来创建一个画笔，该画笔用于绘制装饰.`Decoration` 定义了如何绘制背景，包括颜色、渐变、图片、边框、圆角等。
- `position`：此属性决定在哪里绘制`Decoration`，它接收`DecorationPosition`的枚举类型，该枚举类有两个值：
  - `background`：在子组件之后绘制，即背景装饰。
  - `foreground`：在子组件之上绘制，即前景。

**示例：**

```dart
DecoratedBox(
  decoration: BoxDecoration( // 使用 BoxDecoration 作为 Decoration
    color: Colors.blue.shade100,
    border: Border.all(color: Colors.blue, width: 2.0),
    borderRadius: BorderRadius.circular(10.0),
  ),
  child: Container(
    padding: EdgeInsets.all(16.0),
    child: Text('Hello, World!', style: TextStyle(fontSize: 24.0)),
  ),
),
```

#### BoxDecoration

  我们通常会直接使用`BoxDecoration`类，它是一个Decoration的子类，实现了常用的装饰元素的绘制。

```dart
(new) BoxDecoration BoxDecoration({
  Color? color,
  DecorationImage? image,
  BoxBorder? border,
  BorderRadiusGeometry? borderRadius,
  List<BoxShadow>? boxShadow,
  Gradient? gradient,
  BlendMode? backgroundBlendMode,
  BoxShape shape = BoxShape.rectangle,
})
```

* color：用于设置背景颜色，可以是 `Color` 类型的值。
* image：用于设置背景图像，可以是 `ImageProvider`，如 `AssetImage` 或 `NetworkImage`。
* border：边框
* borderRadius：圆角
* boxShadow：阴影
* gradient：用于设置背景渐变，可以是 `LinearGradient`、`RadialGradient` 或 `SweepGradient`。
* backgroundBlendMode：背景混合模式
* shape：用于设置形状，如 `BoxShape.rectangle`（矩形）或 `BoxShape.circle`（圆形）。

**示例：**

```dart
DecoratedBox(
  decoration: BoxDecoration(
    gradient: LinearGradient(
      colors: [Colors.pink.shade400, Colors.purple.shade400],
      begin: Alignment.topLeft,
      end: Alignment.bottomRight,
    ),
    border: Border.all(
      color: Colors.black,
      width: 2.0,
    ),
    borderRadius: BorderRadius.circular(10.0),
  ),
  child: Text('Hello, World!', style: TextStyle(fontSize: 24.0)),
)
```

#### transform

 `Transform` 是 Flutter 中用于在屏幕上对子小部件执行 2D 变换的小部件。它允许你旋转、缩放、平移或倾斜子小部件，以创建各种动态效果。

```dart
(new) Transform Transform({
  Key? key,
  required Matrix4 transform,
  Offset? origin,
  AlignmentGeometry? alignment,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

1. **transform**:
   - 必需的属性，它是一个 `Matrix4` 对象，用于定义变换。`Matrix4` 是一个 4x4 的矩阵，用于表示 3D 空间中的几何变换。在 2D 变换中，通常只使用前两行和前三列。
2. **alignment**:
   - （可选）用于指定变换的原点，默认值是 `Alignment.center`，意味着变换中心点是子小部件的中心。你可以通过 `Alignment` 或 `FractionalOffset` 来设置其他位置。
3. **origin**:
   - （可选）与 `alignment` 类似，但接受 `Offset` 对象，用于指定变换的原点。
4. **child**:
   - 必需的属性，它是被变换的子小部件。
5. **transformAlignment**:
   - （可选）用于指定变换后的子小部件的对齐方式。

**示例：**

```dart
Container(
  color: Colors.black,
  child: Transform(
    alignment: Alignment.topRight, //相对于坐标系原点的对齐方式
    transform: Matrix4.skewY(0.3), //沿Y轴倾斜0.3弧度
    child: Container(
      padding: const EdgeInsets.all(8.0),
      color: Colors.deepOrange,
      child: const Text('Apartment for rent!'),
    ),
  ),
)
```

##### 平移

  `Transform.translate`接收一个`offset`参数，可以在绘制时沿`x`、`y`轴对子组件平移指定的距离。

```dart
(new) Transform Transform.translate({
  Key? key,
  required Offset offset,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

**示例：**

```dart
DecoratedBox(
  decoration:BoxDecoration(color: Colors.red),
  //默认原点为左上角，左移20像素，向上平移5像素  
  child: Transform.translate(
    offset: Offset(-20.0, -5.0),
    child: Text("Hello world"),
  ),
)
```

##### 旋转

  `Transform.rotate`可以对子组件进行旋转变换

```dart
(new) Transform Transform.rotate({
  Key? key,
  required double angle,
  Offset? origin,
  AlignmentGeometry? alignment = Alignment.center,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

**示例：**

```dart
DecoratedBox(
  decoration:BoxDecoration(color: Colors.red),
  child: Transform.rotate(
    //旋转90度
    angle:math.pi/2 ,
    child: Text("Hello world"),
  ),
)
```

##### 缩放

  `Transform.scale`可以对子组件进行缩小或放大

```dart
(new) Transform Transform.scale({
  Key? key,
  double? scale,
  double? scaleX,
  double? scaleY,
  Offset? origin,
  AlignmentGeometry? alignment = Alignment.center,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

**示例：**

```dart
DecoratedBox(
  decoration:BoxDecoration(color: Colors.red),
  child: Transform.scale(
    scale: 1.5, //放大到1.5倍
    child: Text("Hello world")
  )
);
```

##### 翻转（镜像）

  `Transform.flip`可以实现水平翻转，或者垂直翻转效果

```dart
(new) Transform Transform.flip({
  Key? key,
  bool flipX = false,
  bool flipY = false,
  Offset? origin,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

* flipX：是否水平翻转，默认为false
* flipY：是否垂直翻转，默认为false

**示例：**

```dart
Container(
    width: 200,
    height: 200,
    color: Colors.red[200],
    child: Transform.flip(
      flipX: true,
      child: Text('Hello, World!', style: TextStyle(fontSize: 24.0)),
    ),
),
```

