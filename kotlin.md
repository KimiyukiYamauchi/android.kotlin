<!-- TOC -->

# 目次

- [第１章 Kotlin の基本](#第１章-kotlin-の基本)
  - [1.1 変数と定数](#11-変数と定数)
  - [1.2 データ型と Null 安全性](#12-データ型と-null-安全性)
  - [1.3 演算子とスマートキャスト](#13-演算子とスマートキャスト)
  - [1.4 制御構文](#14-制御構文)
  - [1.5 サンプルコード: 簡単な計算機アプリ](#15-サンプルコード-簡単な計算機アプリ)
- [第２章 関数とクラス](#第２章-関数とクラス)
  - [2.1 関数の定義と呼び出し](#21-関数の定義と呼び出し)
  - [2.2 クラスとオブジェクト](#22-クラスとオブジェクト)
  - [2.3 プロパティとゲッター・セッター](#23-プロパティとゲッターセッター)
  - [2.4 データクラスとオブジェクトの比較](#24-データクラスとオブジェクトの比較)
  - [2.5 サンプルコード: 動物シミュレーション](#25-サンプルコード-動物シミュレーション)
- [第３章 Kotlinの特徴的な機能](#第３章-kotlinの特徴的な機能)
  - [3.1 配列とリスト](#31-配列とリスト)
  - [3.2 セットとマップ](#32-セットとマップ)
  - [3.3 ラムダ式と高階関数](#33-ラムダ式と高階関数)
  - [3.4 コレクションの操作とスコープ関数](#34-コレクションの操作とスコープ関数)
  - [3.5 サンプルコード: タスク管理アプリケーション](#35-サンプルコード-タスク管理アプリケーション)
- [第４章 Null安全性と例外処理](#第４章-null安全性と例外処理)
  - [4.1 Null安全性とNullableタイプ](#41-null安全性とnullableタイプ)
  - [4.2 例外処理とtry-catch式](#42-例外処理とtry-catch式)
  - [4.3 エルビス演算子と安全呼び出し](#43-エルビス演算子と安全呼び出し)
  - [4.4 letとrunを使った安全なNull処理](#44-letとrunを使った安全なnull処理)
  - [4.5 サンプルコード: ユーザ情報管理システム](#45-サンプルコード-ユーザ情報管理システム)
- [第５章 高度な機能](#第５章-高度な機能)
  - [5.1 拡張関数とプロパティ](#51-拡張関数とプロパティ)
  - [5.2 ジェネリクスと型パラメータ](#52-ジェネリクスと型パラメータ)
  - [5.3 オブジェクト式とオブジェクト宣言](#53-オブジェクト式とオブジェクト宣言)
  - [5.4 委譲プロパティ](#54-委譲プロパティ)
  - [5.5 シールドクラス(Sealed Classes)](#55-シールドクラスsealed-classes)
  - [5.6 型エイリアス](#56-型エイリアス)
  - [5.7 インライン関数](#57-インライン関数)

<!-- /TOC -->

## 第１章 Kotlin の基本

### 1.1 変数と定数

#### 変数の宣言

変数を使用するには、宣言が必要。変数の宣言には var キーワードを使用。

```kotlin
var age: Int = 25
var name: String = "John"
var height: Double = 175.5
```

変数の型を明示的に指定することもできるが、初期値から型を推論できるので、型の指定を省略することができる。

```kotlin
var count = 0 // Int型として推論される
var message = "Hello, World!" // String型として推論される
```

#### 定数の宣言

定数は、val キーワードを使用して宣言。定数は、一度値を割り当てると変更できない。

```kotlin
val PI: Double = 3.14159
val MAX_SIZE: Int = 100
```

### 1.2 データ型と Null 安全性

#### 基本的なデータ型

- 整数型: Byte, Short, Int, Long
- 浮動小数点数型: Float, Double
- 文字型: Char
- 真偽値型: Boolean

Java のプリミティブ型に対応。コード上はすべてオブジェクトとして扱えるが、コンパイル時に可能な限りプリミティブ型に最適化される。

#### Null 安全性

デフォルトではすべての型が NonNullable。Null を代入可能にするには、型の末尾に?をつける。

```kotlin
val name: String = "John" // NonNullable
val nullableName: String? = null // Nullable
```

Nullable な変数を使用する際には、特別な表記を使用

```kotlin
val length = nullableName?.length // 安全呼び出し
val upperCaseName = nullableName?.uppercase() ?: "UNKNOWN" // エルビス演算子(?:)
val nonNullName = nullableName!! // 非nullアサーション(nullの場合はNullPointerException。多用は非推奨)
```

### 1.3 演算子とスマートキャスト

#### 算術演算子

Kotlin の算術演算子は、Java とほぼ同じ。

```kotlin
val a = 10
val b = 3
val sum = a + b // 13
val difference = a - b // 7
val product = a * b // 30
val quotient = a / b // 3
val remainder = a % b // 1
```

演算子をオーバーロードすることもできる。

#### 比較演算子

Kotlin の比較演算子は、Java とほぼ同じ。

```kotlin
val a = 5
val b = 3
val isEqual = a == b // false
val isNotEqual = a != b // true
val isGreater = a > b // true
```

==演算子は参照の比較ではなく、 **値** の比較。参照の比較は===演算子。

#### 論理演算子

Kotlin の論理演算子は、Java と同じ。

```kotlin
val x = true
val y = false
val and = x && y // false
val or = x || y // true
val not = !x // false
```

#### スマートキャスト

スマートキャストは、型チェックとその後の自動的な型変換を組み合わせた機能。

```kotlin
fun printLength(obj: Any) {
  if (obj is String) { // 型チェック
    print(obj.length)  // objは自動的にString型として扱われる(スマートキャスト)
  }
}
```

### 1.4 制御構文

#### if 式

if 式の結果を変数に代入することができる。

```kotlin
val a = 5
val b = 3
val max = if (a > b) a else b
println(max)  // max = 5

val message = if (a > b) {
  "aはbより大きい"
} else {
  "aはbより小さいか等しい"
}
print(message)  // message = "aはbより大きい"
```

#### when 式

Java の switch 文より柔軟な条件分岐が可能。

```kotlin
val x = 2
when (x) {
  1 -> println("xは1")
  2 -> println("xは2")
  else -> {
    println("xは1でも2でもない")
  }
}

val y = 10
when {
  y < 0 -> println("yは負の数")
  y in 1..10 -> println("yは1以上10以下")
  else -> println("yは11以上")
}
```

#### for 文

Java の拡張 for 文に相当。

```kotlin
val numbers = listOf(1, 2, 3, 4, 5)
for (number in numbers) {
  println(number)
}

for (i in 1..5) {
  println(i)
}

for (i in 5 downTo 1) {
  println(i)
}

for (i in 1..10 step 2) {
  println(i)
}
```

#### while 文とdo-while文

Javaとほぼ同じ。

```kotlin
var i = 0
while (i < 5) {
  println(i)
  i++
}

var j = 0
do {
  println(j)
  j++
} while (j < 5)
```

#### ラベル付きbreak・continue

```kotlin
// breakの例
outerLoop@ for (i in 1..3) {
  innerLoop@ for (j in 1..3) {
    if (i == 2 && j == 2) {
      break@outerLoop
    }
    println("break例 - i: $i, j: $j")
  }
}

// continueの例
outerLoop@ for (i in 1..3) {
  innerLoop@ for (j in 1..3) {
    if (i == 2 && j == 2) {
      continue@outerLoop
    }
    println("continue例 - i: $i, j: $j")
  }
}
```

### 1.5 サンプルコード: 簡単な計算機アプリ

```kotlin

// CalculatorApp.kt

private fun printMenu() {
    println("1. 足し算")
    println("2. 引き算")
    println("3. 掛け算")
    println("4. 割り算")
    println("5. 終了")
}

private fun readInt(prompt: String): Int? {
    print(prompt)
    return readLine()?.trim()?.toIntOrNull()
}

private fun calculate(choice: Int, num1: Int, num2: Int): Int? {
    return when (choice) {
        1 -> num1 + num2
        2 -> num1 - num2
        3 -> num1 * num2
        4 -> {
            if (num2 == 0) null else num1 / num2
        }
        else -> null
    }
}

fun main() {
    println("簡単な計算機アプリへようこそ！")

    while (true) {
        printMenu()
        val choice = readInt("実行したい操作の番号を入力してください: ")

        if (choice == null || choice !in 1..5) {
            println("無効な選択肢です。1から5までの数字を入力してください")
            continue
        }

        if (choice == 5) {
            println("アプリを終了します。")
            break
        }

        val num1 = readInt("1つ目の数字を入力してください: ")
        if (num1 == null) {
            println("無効な入力です。数字を入力してください。")
            continue
        }

        val num2 = readInt("2つ目の数字を入力してください: ")
        if (num2 == null) {
            println("無効な入力です。数字を入力してください。")
            continue
        }

        val result = calculate(choice, num1, num2)
        if (result == null) {
            println("0で割ることはできません。")
            continue
        }

        println("結果: $result")
        println()
    }
}
```

## 第２章 関数とクラス

### 2.1 関数の定義と呼び出し

#### 関数の定義

```kotlin
// 引数と戻り値を持つ関数
fun add(a: Int, b: Int): Int {
    return a + b
}

// 引数を持たず、戻り値もない関数
fun printHello() {
    println("Hello, World!")
}
```

#### 関数の呼び出し

```kotlin
val result = add(3, 5)
println(result) // 8

printHello() // "Hello, World!"
```

#### デフォルト引数

```kotlin
fun greet(name: String = "Guest") {
    println("Hello, $name!")
}

greet("Alice") // "Hello, Alice!"
greet() // "Hello, Guest!"
```

#### 名前付き引数

```kotlin
fun introduce(name: String, age: Int) {
    println("My name is $name, and I am $age years old.")
}

introduce(age = 25, name = "Bob") // "My name is Bob, and I am 25 years old."
```

#### 拡張関数

```kotlin
fun String.reverse(): String {
  return this.reversed()
}

val str = "Hello, World!"
println(str.reverse()) // "!dlroW ,olleH"
```

### 2.2 クラスとオブジェクト

#### クラスの定義

```kotlin
class Person {
    var name: String = ""
    var age: Int = 0

    fun introduce() {
        println("My name is $name, and I am $age years old.")
    }
}
```

#### オブジェクトの作成

```kotlin
val person = Person()
person.name = "Alice"
person.age = 12
person.introduce() // "My name is Alice, and I am 12 years old."
```

#### プライマリコンストラクタ

```kotlin
class Person(var name: String, var age: Int) {
    fun introduce() {
        println("My name is $name, and I am $age years old.")
    }
}

fun main() {
    val person = Person("Bob", 30)
    person.introduce() // "My name is Bob, and I am 30 years old."
}
```

#### initブロック

```kotlin
class Person(var name: String, var age: Int) {
    init {
        println("Creating a new Person object with $name and age $age")
    }
    fun introduce() {
        println("My name is $name, and I am $age years old.")
    }
}

fun main() {
    val person = Person("Smith", 40) // "Creating a new Person object with Smith and age 40"
    person.introduce() // "My name is Smith, and I am 40 years old."
}
```

#### セカンダリコンストラクタ

```kotlin
class Person(var name: String, var age: Int) {
    constructor(name: String) : this(name, 0)

    fun introduce() {
        println("My name is $name, and I am $age years old.")
    }
}

fun main() {
    val person1 = Person("Smith", 40)
    val person2 = Person("Taro") // セカンダリコンストラクタが呼ばれ、ageは0になる

    person1.introduce() // "My name is Smith, and I am 40 years old."
    person2.introduce() // "My name is Taro, and I am 0 years old."
}
```

### 2.3 プロパティとゲッター・セッター

#### プロパティの定義

```kotlin
class Person() {
    var name: String = ""     // 読み書き可能なプロパティ
    val birthYear: Int = 1990 // 読み取り専用のプロパティ
}
```

#### ゲッターとセッター

```kotlin
class Person() {
    var name: String = ""
        get() = field.uppercase()
        set(value) {
            field = value.trim()
        }
}

fun main() {
    val person = Person()
    person.name = "   Alice    "
    println(person.name) // "ALICE"
}
```

#### バッキングフィールド

```kotlin
class Person() {
    var age: Int = 0
        set(value) {
            field = if (value >= 0) value else 0 // field がバッキングフィールド
        }
}

fun main() {
    val person = Person()
    person.age = -5
    println(person.age) // 0
}
```

### 2.4 データクラスとオブジェクトの比較

#### データクラス

```kotlin
data class Person(val name: String, val age: Int)

fun main() {
    val person1 = Person("Alice", 29)
    val person2 = Person("Alice", 29)
    val person3 = Person("Bob", 30)

    println(person1 == person2) // true
    println(person1 == person3) // false
}
```

#### オブジェクトの比較

```kotlin
class Person(val name: String, val age: Int) {
    override fun equals(other: Any?): Boolean {
        if (other !is Person) return false
        return name == other.name && age == other.age
    }
}

fun main() {
    val person1 = Person("Alice", 29)
    val person2 = Person("Alice", 29)
    val person3 = Person("Bob", 30)

    println(person1 == person2) // true
    println(person1 === person2) // false
    println(person1 == person3) // false
}
```

#### copy()メソッド

データクラスには、一部のプロパティだけを変更したコピーを作成する copy() メソッドが自動で用意される。

```kotlin
data class Person(val name: String, val age: Int)

fun main() {
    val person1 = Person("Alice", 29)
    val person2 = person1.copy(age = 30)

    println(person1) // Person(name=Alice, age=29)
    println(person2) // Person(name=Alice, age=30)
    println(person1 == person2) // false
}
```

### 2.5 サンプルコード: 動物シミュレーション

```kotlin
open class Animal(val name: String, val age: Int) {
    open fun makeSound() {
        println("The animal makes a sound")
    }
}

class Dog(name: String, age: Int, var breed: String) : Animal(name, age) {
    override fun makeSound() {
        println("The dog barks")
    }

    override fun equals(other: Any?): Boolean {
        if (other !is Dog) return false
        return name == other.name && age == other.age && breed == other.breed
    }

    fun fetch() {
        println("The dog fetches a ball")
    }
}

class Cat(name: String, age: Int, color: String) : Animal(name, age) {
    override fun makeSound() {
        println("The cat meows")
    }

    fun sleep() {
        println("The cat Sleeps")
    }
}

data class Person(val name: String, val age: Int) {
    fun greet() {
        println("Hello, my name is $name and I am $age years old")
    }
}

fun main() {
    val dog = Dog("Gon", 3, "Labrador Retriever")
    val cat = Cat("Cyberd", 3, "Black")
    val person = Person("Alice", 35)

    dog.makeSound() // "The dog barks"
    dog.fetch() // "The dog fetches a ball"

    cat.makeSound() // "The cat meows"
    cat.sleep() // "The cat Sleeps"

    person.greet() // "Hello, my name is Alice and I am 35 years old"

    val dog2 = Dog("Gon", 3, "Labrador Retriever")
    val cat2 = Cat("Cyberd", 3, "Orange")

    println(dog == dog2) // true (equalsをオーバーライドしているため)
    println(cat == cat2) // false (equalsをオーバーライドしていないため参照の比較になる)

    val person2 = Person("Alice", 35)
    println(person == person2) // true
}
```

## 第３章 Kotlinの特徴的な機能

### 3.1 配列とリスト

#### 配列

```kotlin
fun main() {
    val numbers = arrayOf(1, 2, 3, 4, 5)
    println(numbers[0]) // 1
    println(numbers[2]) // 3

    numbers[3] = 10
    println(numbers[3]) // 10

    val size = numbers.size
    println(size) // 5
}
```

#### リスト

```kotlin
fun main() {
    val fruits = listOf("apple", "banana", "orange")
    println(fruits[1]) // "banana"

//    fruits[2] = "grape" // コンパイルエラー(読み取り専用リスト)

    val mutableFruits = mutableListOf("apple", "banana", "orange")
    mutableFruits[2] = "grape"
    mutableFruits.add("pineapple")
    println(mutableFruits) // [apple, banana, grape, pineapple]
}
```

#### リストの操作

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 4, 5)

    val evenNumbers = numbers.filter { it % 2 == 0 }
    println(evenNumbers) // [2, 4]

    val squaredNums = numbers.map { it * it }
    println(squaredNums) // [1, 4, 9, 16, 25]

    val sum = numbers.reduce { acc, i -> acc + i }
    println(sum) // 15

    val firstEvenNumber = numbers.find { it % 2 == 0 }
    println(firstEvenNumber) // 2
}
```

#### arrayOf、listOf、mutableListOfの使い分け

| 目的                             | 使うもの          |
| -------------------------------- | ----------------- |
| 要素の値を変更したい（サイズは固定） | `arrayOf`（配列） |
| **読み取り専用**で安全に扱いたい | `listOf`          |
| 追加・削除・更新したい           | `mutableListOf`   |
| Java配列互換・高速・固定長       | `arrayOf`         |

- **基本は** listOf
- 変更が必要 → mutableListOf
- 配列は **特別な理由があるときだけ**
- Kotlinは「変更できない設計」を推奨する言語

### 3.2 セットとマップ

#### セット

```kotlin
fun main() {
    val fruits = setOf<String>("apple", "banana", "orange", "banana")
    println(fruits) // [apple, banana, orange]

    val numbers = mutableSetOf<Int>(1, 2, 3, 4, 5)
    numbers.add(6)
    numbers.add(3)
    println(numbers) // [1, 2, 3, 4, 5, 6]
}
```

#### マップ

```kotlin
fun main() {
    val ages = mapOf("Alice" to 25, "Bob" to 30)
    println(ages["Alice"]) // 25
    println(ages["Carol"]) // null

    val mutableAges = mutableMapOf("Alice" to 25, "Bob" to 30)
    mutableAges["Charlie"] = 45 // 追加
    mutableAges["Alice"] = 26   // 更新
    mutableAges.remove("Bob")   // 削除
    println(mutableAges) // {Alice=26, Charlie=45}
}
```

#### セットとマップの操作

```kotlin
fun main() {
    val numbers = setOf(1, 2, 3, 4, 5)
    println(numbers.contains(3)) // true
    println(numbers.isEmpty()) // false
    println(numbers.size) // 5

    val ages = mapOf<String, Int>("Alice" to 25, "Bob" to 30, "Charlie" to 45)
    println(ages.containsKey("Alice")) // true
    println(ages.containsValue(45)) // true
    println(ages.keys) // [Alice, Bob, Charlie]
    println(ages.values) // [25, 30, 45]
}
```

### 3.3 ラムダ式と高階関数

#### ラムダ式

```kotlin
fun main() {
    val sum = { x: Int, y: Int -> x + y }
    println(sum(1, 2)) // 3

    val square: (Int) -> Int = { x -> x * x }
    println(square(3)) // 9
}
```

#### 高階関数

```kotlin
fun main() {
    fun applyOperation(x: Int, y: Int, operation: (Int, Int) -> Int): Int {
        return operation(x, y)
    }

    val result1 = applyOperation(10, 20, { x, y -> x + y })
    println(result1) // 30

    // 最後の引数がラムダ式の場合は、括弧の外に出せる(トレイリングラムダ)
    val result2 = applyOperation(10, 20) { x, y -> x * y }
    println(result2) // 200
}
```

#### スコープ関数

```kotlin
data class Person(var name: String, var age: Int, var address: String)

fun main() {
    val person = Person("Alice", 28, "").apply {
        address = "New York City"
        age++
    }

    println(person) // Person(name=Alice, age=29, address=New York City)
}
```

##### スコープ関数の特徴

- let: オブジェクトを"it"として参照、結果を返す
- run: オブジェクトを"this"として参照、結果を返す
- with: オブジェクトを"this"として参照、結果を返す(拡張関数ではない)
- apply: オブジェクトを"this"として参照、オブジェクト自体を返す
- also: オブジェクトを"it"として参照、オブジェクト自体を返す

### 3.4 コレクションの操作とスコープ関数

#### コレクションの操作関数

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 4, 5)

    val evenNumbers = numbers.filter { it % 2 == 0 }
    println(evenNumbers) // [2, 4]

    val squaredNumbers = numbers.map { it * it }
    println(squaredNumbers) // [1, 4, 9, 16, 25]

    val sum = numbers.reduce{ acc, i -> acc + i}
    println(sum) // 15

    val firstEvenNumber = numbers.find { it % 2 == 0 }
    println(firstEvenNumber) // 2

    val sortedNumbers = numbers.sorted()
    println(sortedNumbers)  // [1, 2, 3, 4, 5]
}
```

#### スコープ関数とコレクションの操作

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 4, 5)

    val result = numbers.filter { it % 2 == 0 }
        .map{it * it}
        .reduce{acc, i -> acc + i}
    println(result) // 20
}
```

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 4, 5)

    val result = numbers.let { list ->
        list.filter { it % 2 == 0 }
            .map{it * it}
            .reduce { acc, i -> acc + i }
    }

    println(result) // 20
}
```

### 3.5 サンプルコード: タスク管理アプリケーション

```kotlin
data class Task(val name: String, var isCompleted: Boolean = false)

fun main() {
    val tasks = mutableListOf<Task>()

    fun addTask(name: String) {
        tasks.add(Task(name))
        println("Task added: $name")
    }

    fun completeTask(index: Int) {
        if (index in tasks.indices) {
            tasks[index].isCompleted = true
            println("Task completed: ${tasks[index].name}")
        } else {
            println("Invalid task index")
        }
    }

    fun printTasks() {
        if (tasks.isEmpty()) {
            println("No tasks found")
        } else {
            tasks.forEachIndexed { index, task ->
                val status = if (task.isCompleted) "Completed" else "Pending"
                println("${index + 1}. ${task.name} - $status")
            }
        }
    }

    fun printCompletedTasks() {
        val completedTasks = tasks.filter { it.isCompleted }
        if (completedTasks.isEmpty()) {
            println("No completed tasks found")
        } else {
            println("Completed tasks")
            completedTasks.forEach { println("- ${it.name}") }
        }
    }

    fun countPendingTasks(): Int {
        return tasks.count { !it.isCompleted}
    }

    addTask("Buy groceries")
    addTask("Finish project report")
    addTask("Check out")

    printTasks()
    // 1. Buy groceries - Pending
    // 2. Finish project report - Pending
    // 3. Check out - Pending

    completeTask(1)
    // Task completed: Finish project report

    printTasks()
    // 1. Buy groceries - Pending
    // 2. Finish project report - Completed
    // 3. Check out - Pending

    printCompletedTasks()
    // Completed tasks
    // - Finish project report

    val pendingTasksCount = countPendingTasks()
    println("Pending tasks count: $pendingTasksCount")
    // Pending tasks count: 2
}
```

## 第４章 Null安全性と例外処理

### 4.1 Null安全性とNullableタイプ

#### Nullableタイプ

```kotlin
fun main() {
    val str1: String = "Hello"  // non-null
    val str2: String? = null    // Nullable

    println(str1.length)    // 5
//    println(str2.length)    // コンパイルエラー
}
```

```kotlin
fun main() {
    val str1: String = "Hello"  // non-null
    val str2: String? = null    // Nullable

    println(str1.length)    // 5
    println(str2?.length)    // null (安全呼び出し演算子 ?.)
}
```

#### エルビス演算子

```kotlin
fun main() {
    val str: String? = null
    val length = str?.length ?: -1

    println(length)    // -1
}
```

#### 非nullアサーション演算子(!!)

値がnullの場合は NullPointerException が発生するため、使用は最小限にする。

```kotlin
fun main() {
    val str: String? = "Hello"
    val length = str!!.length

    println(length)    // 5
}
```

### 4.2 例外処理とtry-catch式

#### try-catch式の基本構文

```kotlin
try {
    // 例外が発生する可能性のあるコード
} catch (e: ExceptionType1) {
    // ExceptionType1の例外が発生した場合の処理
} catch (e: ExceptionType2) {
    // ExceptionType2の例外が発生した場合の処理
} finally {
    // 例外の発生に関係なく実行されるコード
}
```

#### 例外のスロー

```kotlin
fun divide(a: Int, b: Int): Int {
    if (b == 0) {
        throw IllegalArgumentException("Division by zero")
    }
    return a / b
}
```

#### 例外のキャッチ

```kotlin
fun main() {
    try {
        val result = divide(10, 0)
        println(result)
    } catch (e: IllegalArgumentException) {
        println("Error: ${e.message}")
    }
}
```

#### 複数の例外のキャッチ

```kotlin
try {
    // 例外が発生する可能性のあるコード
} catch (e: ExceptionType1) {
    // ExceptionType1の例外が発生した場合の処理
} catch (e: ExceptionType2) {
    // ExceptionType2の例外が発生した場合の処理
}
```

```kotlin
fun divide(a: Int, b: Int): Int {
    if (b == 0) {
        throw IllegalArgumentException("Division by zero is not allowed")
    }
    return a / b
}

fun main() {
    try {
        print("Enter first number: ")
        val a = readLine()!!.toInt()

        print("Enter second number: ")
        val b = readLine()!!.toInt()

        val result = divide(a, b)
        println("Result: $result")

    } catch (e: IllegalArgumentException) {
        println("Calculation error: ${e.message}")

    } catch (e: NumberFormatException) {
        println("Input error: Please enter a valid integer")

    } catch (e: Exception) {
        println("Unexpected error: ${e.message}")

    }
}
```

#### finallyブロック

```kotlin
try {
    // 例外が発生する可能性のあるコード
} catch (e: Exception) {
    // 例外が発生した場合の処理
} finally {
    // 例外の発生に関係なく実行されるコード
}
```

```kotlin
fun divide(a: Int, b: Int): Int {
    if (b == 0) {
        throw IllegalArgumentException("Division by zero is not allowed")
    }
    return a / b
}

fun main() {
    try {
        print("Enter first number: ")
        val a = readLine()!!.toInt()

        print("Enter second number: ")
        val b = readLine()!!.toInt()

        val result = divide(a, b)
        println("Result: $result")

    } catch (e: IllegalArgumentException) {
        println("Calculation error: ${e.message}")

    } catch (e: NumberFormatException) {
        println("Input error: Please enter a valid integer")

    } catch (e: Exception) {
        println("Unexpected error: ${e.message}")

    } finally {
        println("Execution finished")
    }
}
```

### 4.3 エルビス演算子と安全呼び出し

#### エルビス演算子とif-else式

```kotlin
fun main() {
    val str: String? = null
    val length = str?.length ?: -1

    println(length)    // -1
}
```

```kotlin
fun main() {
    val str: String? = null
    val length = if (str != null) str.length else -1

    println(length)    // -1
}
```

#### 安全呼び出し

```kotlin
fun main() {
    val str: String? = "Hello"  // Nullable
    println(str?.length)    // 5

    val nullStr: String? = null // Nullable
    println(nullStr?.length)    // null
}
```

#### 安全呼び出しとエルビス演算子の組み合わせ

```kotlin
fun main() {
    val str: String? = null  // Nullable
    println(str?.length ?: "Empty")    // Empty
}
```

#### let関数との組み合わせ

```kotlin
fun main() {
    val str: String? = "Hello"
    str?.let {
        println("length: ${it.length}")      // length: 5
        println("Uppercase: ${it.uppercase()}") // Uppercase: HELLO
    }
}
```

### 4.4 letとrunを使った安全なNull処理

#### let関数

```kotlin
fun main() {
    val str: String? = "Hello"
    str?.let {
        println("length: ${it.length}")      // length: 5
        println("Uppercase: ${it.uppercase()}") // Uppercase: HELLO
    }
}
```

#### let関数とエルビス演算子の組み合わせ

```kotlin
fun main() {
    val str: String? = null
    val length = str?.let {  it.length } ?: 0

    println(length) // 0
}
```

#### run関数

```kotlin
fun main() {
    val str: String? = "Hello"
    val length = str?.run {
        println("Uppercase: ${uppercase()}") // Uppercase: HELLO
        length // 最後の式が戻り値になる
    }

    println(length) // 5
}
```

#### run関数とエルビス演算子の組み合わせ

```kotlin
fun main() {
    val str: String? = null
    val length = str?.run { length } ?: -1

    println(length) // -1
}
```

#### letとrunの使い分け

- let: 対象オブジェクトを `it`（または任意の名前）で参照する。別の変数名で扱いたい場合や、引数として他の関数に渡す場合に向いている。
- run: 対象オブジェクトを `this` で参照する（`this` は省略可能）。対象オブジェクトのプロパティやメソッドを続けて使う場合に向いている。
- どちらもラムダ式の最後の式の値を戻り値として返す。

### 4.5 サンプルコード: ユーザ情報管理システム

```kotlin
data class User(val id: Int, var name: String, var age: Int?, var email: String?)

fun main() {
    val users = mutableListOf<User>()

    fun addUser(id: Int, name: String, age: Int? = null, email: String? = null) {
        users.add(User(id, name, age, email))
        println("User added: $name")
    }

    fun findUserById(id: Int): User? {
        return users.find { it.id == id }
    }

    fun updateUserEmail(id: Int, email: String) {
        val user = findUserById(id)
        user?.let {
            it.email = email
            println("Email updated for user: ${it.name}")
        } ?: run {
            println("User not found with id: $id")
        }
    }

    fun printUser(user: User?) {
        user?.let {
            println("User: ${it.name}")
            println("Age: ${it.age ?: "N/A"}")
            println("Email: ${it.email ?: "N/A"}")
        } ?: run {
            println("User not found")
        }
    }

    try {
        addUser(1, "John Doe", 30, "John@example.com")
        addUser(2, "Jane Smith", 25)
        addUser(3, "Mike Johnson")
        // User added: John Doe
        // User added: Jane Smith
        // User added: Mike Johnson

        val user = findUserById(2)
        printUser(user)
        // User: Jane Smith
        // Age: 25
        // Email: N/A

        updateUserEmail(2, "Jane@example.com")
        // Email updated for user: Jane Smith

        updateUserEmail(4, "invalid@example.com")
        // User not found with id: 4

        printUser(findUserById(1))
        // User: John Doe
        // Age: 30
        // Email: John@example.com

        printUser(findUserById(5))
        // User not found

    } catch (e: Exception) {
        println("An error occurred: ${e.message}")
    }
}
```

## 第５章 高度な機能

### 5.1 拡張関数とプロパティ

#### 拡張関数

```kotlin
fun main() {
    fun String.removeWhitespace(): String {
        return this.replace("\\s+".toRegex(), "")
    }

    val str = "   Hello,    World!   "
    val trimmedStr = str.removeWhitespace()
    println(trimmedStr) // Hello,World!
}
```

#### 拡張関数のスコープ

```kotlin
fun main() {
    class Person(val name: String) {
        fun introduce() {
            println("My name is $name")
        }
    }

    fun Person.sayHello() {
        println("Hello, I'm ${this.name}")
    }

    val person = Person("Dmitry")
    person.introduce() // My name is Dmitry
    person.sayHello() // Hello, I'm Dmitry
}
```

#### 拡張プロパティ

```kotlin
val String.wordCount: Int
    get() = this.split("\\s+".toRegex()).size

fun main() {
    val str = "Hello, World! How are you?"
   println(str.wordCount) // 5
}
```

#### 拡張関数とプロパティの注意点

- 拡張関数とプロパティは、クラスの private / protected メンバーにアクセスすることはできません。
- 拡張関数とプロパティは、オーバーライドすることはできません(静的に解決されます)。
- 同名・同シグネチャのメンバー関数やプロパティがクラスに既に存在する場合、メンバーが優先され、拡張関数やプロパティは呼ばれません。
- 拡張プロパティはバッキングフィールドを持てないため、初期化子は使えず、ゲッター(とセッター)で定義します。

### 5.2 ジェネリクスと型パラメータ

#### ジェネリックなクラス

```kotlin
fun main() {
    class Box<T> (private var value: T) {
        fun getValue(): T = value
        fun setValue(newValue: T) {
            value = newValue
        }
    }

    val intBox = Box<Int>(10)
    println(intBox.getValue()) // 10

    val stringBox = Box<String>("Hello World")
    println(stringBox.getValue()) // Hello World
}
```

#### ジェネリックな関数

```kotlin
fun main() {
    fun <T> printValue(value: T){
        println(value)
    }

    printValue<Int>(10)
    printValue<String>("Hello")
    printValue<Boolean>(true)
}
```

#### 型パラメータの制約

```kotlin
fun main() {
    fun <T : Comparable<T>> findMax(a: T, b: T): T {
        return if (a > b) a else b
    }

    val maxInt = findMax(10, 20)
    println(maxInt) // 20

    val maxString = findMax("Hello", "World")
    println(maxString) // World
}
```

#### スター投影

```kotlin
fun main() {
    fun printValues(list: List<*>) {
        for (value in list) {
            println(value.toString())
        }
    }

    val intList = listOf(1, 2, 3)
    val stringList = listOf("Hello", "World")

    printValues(intList)    // 1 2 3 (1行ずつ)
    printValues(stringList) // Hello World (1行ずつ)
}
```

### 5.3 オブジェクト式とオブジェクト宣言

#### オブジェクト宣言

- クラス定義と同時にそのインスタンスが生成される
- 別途インスタンス化する必要がない
- スレッドセーフなシングルトンを簡単に実装

```kotlin
object DataManager {
    private val data = mutableListOf<String>()

    fun addData(item: String) {
        data.add(item)
    }

    fun getData(): List<String> = data
}

fun main() {
    DataManager.addData("Item 1")
    DataManager.addData("Item 2")
    println(DataManager.getData()) // [Item 1, Item 2]
}
```

#### オブジェクト式

- インターフェースの即時実装や既存クラスの一時的な拡張
- 複数のインターフェース実装やクラス拡張が可能
- ローカルスコープでの変数アクセス
- コードの再利用性向上
- 複雑な処理の構造化

※ 以下はAndroidアプリ内でのコード例(`button` は画面上のButton)

```kotlin
// View.OnClickListener インターフェースを実装する無名オブジェクトを作成
val clickListener = object : View.OnClickListener {
    // ボタンがクリックされたときに呼び出されるメソッド
    override fun onClick(v: View?) {
        println("Button clicked")
        // v はクリックされたビュー。必要に応じて使用可能
    }
}

// ボタンにクリックリスナーを設定
button.setOnClickListener(clickListener)

// 注: 以下のような簡潔な書き方も可能
button.setOnClickListener { println("Button clicked") }
```

#### コンパニオンオブジェクト

- クラス名を通じて直接アクセスできます。
- Javaの静的メンバーに相当する機能を提供します。
- ファクトリーメソッドの実装などに適しています。

```kotlin
class MyClass {
    companion object {
        fun create(): MyClass = MyClass()
    }
}

fun main() {
    val instance = MyClass.create() // クラス名から直接呼び出せる
}
```

### 5.4 委譲プロパティ

#### 基本的な委譲プロパティ

- `by` の後ろに指定したオブジェクトに、プロパティのget/setの処理を任せる。
- Delegate()クラスはgetValue()とsetValue()メソッド(operator関数)を実装している必要がある(valの場合はgetValue()のみ)。

```kotlin
class Example {
    var p: String by Delegate()
}
```

#### lazy初期化

- 初期化は最初のアクセス時にのみ行われます。
- デフォルトでスレッドセーフです。
- `val` プロパティでのみ使用できます。
- リソースを効率的に使用できます。

```kotlin
class Person {
    val name: String by lazy { // lazyはvalでのみ使用可能
        println("Initializing name")
        "John Doe"
    }
}

fun main() {
    val person = Person()
    println(person.name) // "Initializing name"が出力された後、"John Doe"が出力されます

    println(person.name) // 2回目以降は"John Doe"のみが出力されます
}
```

#### Observableプロパティ

Observableの特徴

- プロパティの変更を簡単に追跡できます。
- 変更前後の値にアクセスできます。
- UIの更新やログ記録などに有用です。

```kotlin
import kotlin.properties.Delegates

class User {
    var name: String by Delegates.observable("initial value") { prop, old, new ->
        println("${prop.name} changed from $old to $new")
    }
}

fun main() {
    val user = User()
    user.name = "Alice" // name changed from initial value to Alice

    user.name = "Bob" // name changed from Alice to Bob
}
```

#### カスタム委譲

- プロパティのアクセスと変更に特別なロジックを追加できます。
- コードの再利用性が向上します。
- 複雑なプロパティの動作をカプセル化できます。

```kotlin
import kotlin.reflect.KProperty

class StringDelegate {
    private var value: String = ""

    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        return value
    }

    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        this.value = value.trim()
    }
}

class User {
    var name: String by StringDelegate()
}

fun main() {
    val user = User()
    user.name = "  Alice  "
    println("[${user.name}]") // [Alice] (前後の空白が除去される)

    user.name = "Bob"
    println("[${user.name}]") // [Bob]
}
```

### 5.5 シールドクラス(Sealed Classes)

#### シールドクラスの基本

- サブクラスは同じモジュール・同じパッケージ内でのみ定義できます(Kotlin 1.5より前は同じファイル内のみ)。
- コンパイラはシールドクラスのすべてのサブクラスを把握しているため、when式で else を省略できます。

```kotlin
sealed class Result<out T> {
    data class Success<T>(val value: T) : Result<T>()
    data class Failure(val error: String) : Result<Nothing>()
    object Loading : Result<Nothing>()
}
```

#### when式との組み合わせ

```kotlin
sealed class Result<out T> {
    data class Success<out T>(val data: T) : Result<T>()
    data class Error(val message: String) : Result<Nothing>()
    object Loading : Result<Nothing>()
}

fun handleResult(result: Result<Any>) = when (result) {
    is Result.Success -> println("Success: ${result.data}")
    is Result.Error -> println("Error: ${result.message}")
    is Result.Loading -> println("Loading...")
}
fun main() {
    val success = Result.Success<String>("Data loaded")
    val error = Result.Error("Network Error")
    val loading = Result.Loading

    handleResult(success)   // Success: Data loaded
    handleResult(error)     // Error: Network Error
    handleResult(loading)   // Loading...
}
```

#### シールドクラスの使用例

1. APIレスポンスの表現

```kotlin
sealed class ApiResponse<out T> {
    data class Success<out T>(val data: T) : ApiResponse<T>()
    data class Error(val message: String) : ApiResponse<Nothing>()
    object Loading : ApiResponse<Nothing>()
}
```

2. 状態管理

```kotlin
sealed class UiState<out T> {
    object Idle : UiState<Nothing>()
    object Loading : UiState<Nothing>()
    data class Success<out T>(val data: T) : UiState<T>()
    data class Error(val message: String) : UiState<Nothing>()
}
```

#### シールドクラスとデータクラス

```kotlin
sealed class Shape {
    data class Circle(val radius: Double) : Shape()
    data class Rectangle(val width: Double, val height: Double) : Shape()
    object Point : Shape()
}


fun describe(shape: Shape): String = when (shape) {
    is Shape.Circle -> "Circle radius = ${shape.radius}"
    is Shape.Rectangle -> "Rectangle ${shape.width} x ${shape.height}"
    is Shape.Point -> "Point"
}

fun calculateArea(shape: Shape): Double = when (shape) {
    is Shape.Circle -> Math.PI * shape.radius * shape.radius
    is Shape.Rectangle -> shape.width * shape.height
    is Shape.Point -> 0.0
}

fun main() {
    val shapes = listOf(
        Shape.Circle(2.0),
        Shape.Rectangle(3.0, 4.0),
        Shape.Point
    )

    for (shape in shapes) {
        val description = describe(shape)
        val area = calculateArea(shape)

        println(description)
        println("Area = $area")
        println("------")
    }
}
```

### 5.6 型エイリアス

#### 基本的な型エイリアス

```kotlin
typealias Name = String

class Person(val name: Name)

fun greet(name: Name) {
    println("Hello, $name!")
}

fun main() {
    val personName: Name = "Alice"
    val person = Person(personName)
    greet(person.name) // Hello, Alice!
}
```

#### 複雑な型

```kotlin
// 複雑な型(Resultは5.5で定義したシールドクラス)
typealias NetworkResult<T> = Result<Pair<T, Map<String, String>>>

// 簡略化された使用
fun fetchData(): NetworkResult<String> = Result.Loading
```

#### 関数型への名前つけ

```kotlin
// ViewはAndroidのandroid.view.View
typealias ClickHandler = (View) -> Unit

class Button {
    fun setOnClickListener(handler: ClickHandler) {
        // 実装
    }
}

fun main() {
    val button = Button()
    button.setOnClickListener { view ->
        println("Button clicked")
    }
}
```

#### ジェネリクス型エイリアス

```kotlin
typealias NodeList<T> = List<Node<T>>
class Node<T> (val value: T, val children: NodeList<T>)
```

#### 型エイリアスの利点

1. コードの可読性の向上
1. コードの保守性の向上
1. ドメイン固有の型の表現
1. 既存のコードの移行

```kotlin
data class User(var name: String)

typealias LegacyUser = String
typealias NewUser = User

fun processUser(user: LegacyUser) {
    val newUser = NewUser(user)
    // 新しい処理
}
```

### 5.7 インライン関数

#### インライン関数の基本

- コンパイル時に関数呼び出しがインライン展開されます。
- ラムダ式のオーバーヘッドを削減します。
- 関数オブジェクトの生成を避けることができます。

```kotlin
inline fun measureTime(block: () -> Unit) {
    val start = System.currentTimeMillis()
    block()
    val end = System.currentTimeMillis()
    println("Execution time: ${end - start} ms")
}

fun main() {
    // 使用例
    measureTime {
        // 時間を計測したい処理
        Thread.sleep(1000)
    }
}
```

#### インライン関数の利点

1. パフォーマンスの向上
1. ラムダのオーバーヘッド削減
1. 非ローカルリターンの可能性

#### reified型パラメータ

- 実行時に型情報にアクセスできる
- 通常のジェネリック関数では不可能な型チェックが可能

```kotlin
inline fun <reified T> isType(value: Any) = value is T

fun main() {
    val result1 = isType<String>("test")
    println(result1) // true
    val result2 = isType<Int>("test")
    println(result2) // false
}
```

#### インライン関数の注意点

1. コードサイズの増大(大きな関数をインライン化すると、呼び出し箇所ごとにコードが複製される)
1. 再帰関数はインライン化できない
1. public なインライン関数からは、private / internal な宣言を参照できない

#### インライン関数の適切な使用

1. 高階関数のパフォーマンス最適化
1. ユーティリティ関数(例: ログ記録、計測)
1. DSL(ドメイン特化言語)の構築

```kotlin
// Databaseは beginTransaction()/commit()/rollback() を持つ架空のクラス
inline fun transaction(db: Database, block: () -> Unit) {
    db.beginTransaction()
    try {
        block()
        db.commit()
    } catch (e: Exception) {
        db.rollback()
        throw e
    }
}
```
