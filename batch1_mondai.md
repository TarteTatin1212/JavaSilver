# Java Silver 模試 バッチ1（問1〜20）問題

実戦形式。各問の選択数（1つ/2つ/3つ選択）に注意。解答・解説は別ファイル。
レベル感：総仕上げ同等〜やや上。選択肢の各肢の真偽を1つずつ吟味すること。

---

## 問1（2つ選択）

```java
// ファイル1
package base;
public class Account {
    protected double balance;
    public Account(double b) { balance = b; }
    public void deposit(double a) { balance += a; }
    double rate() { return 0.01; }
}
```
```java
// ファイル2（別パッケージ）
package sub;
import base.Account;
public class Savings extends Account {
    public Savings(double b) { super(b); }
    @Override public void deposit(double a) { super.deposit(a * 2); }
}
```
この2クラスについて、正しい説明を2つ選びなさい。
- A. Savingsクラス内から、継承したbalanceフィールドにアクセスできる
- B. Savingsクラスでrateメソッドをオーバーライドできる
- C. `new Savings(100).deposit(50)` を実行するとbalanceは200になる
- D. Savingsのコンストラクタで `super(b)` を省略してもコンパイルできる
- E. depositはオーバーライドされているが、Account型変数から呼ぶとAccountのdepositが動く
- F. balanceはprotectedなので、別パッケージの継承していないクラスからもアクセスできる

---

## 問2（1つ選択）

```java
public class Main {
    public static void main(String[] args) {
        String s = "Hello";
        String r = s.replace('l', 'L').substring(0, 3);
        s.toUpperCase();
        System.out.println(s + "," + r);
    }
}
```
出力は？
- A. `Hello,HeL`
- B. `HELLO,HeL`
- C. `Hello,HeLLo`
- D. `HeL,HeL`

---

## 問3（1つ選択）

```java
public class Main {
    public static void main(String[] args) {
        int a = 3, b = 4;
        int c = a += b++;
        System.out.println(a + "," + b + "," + c + "," + (++a + b--));
    }
}
```
出力は？
- A. `7,5,7,13`
- B. `8,5,7,13`
- C. `7,5,7,12`
- D. `8,4,8,12`

---

## 問4（1つ選択）

```java
class AppException extends Exception {}
class DataException extends AppException {}

public class Main {
    static void risky(int n) throws AppException {
        try {
            if (n == 0) throw new DataException();
            throw new RuntimeException("rt");
        } finally {
            System.out.print("F ");
        }
    }
    public static void main(String[] args) {
        try {
            risky(0);
        } catch (AppException e) {
            System.out.print("A ");
        } catch (RuntimeException e) {
            System.out.print("R ");
        }
    }
}
```
正しい説明を1つ選びなさい。
- A. 「F A 」と表示される
- B. 「F R 」と表示される
- C. catchの順序をRuntimeException→AppExceptionに入れ替えるとコンパイルエラーになる
- D. riskyメソッドの `throws AppException` を削除してもコンパイルできる

---

## 問5（1つ選択）

```java
class Counter {
    static int total = 0;
    int id;
    Counter() { id = ++total; }
}
public class Main {
    public static void main(String[] args) {
        Counter a = new Counter();
        Counter b = new Counter();
        Counter c = new Counter();
        System.out.println(a.id + "," + b.id + "," + c.id + "," + Counter.total);
    }
}
```
出力は？
- A. `1,2,3,3`
- B. `3,3,3,3`
- C. `1,1,1,3`
- D. `0,1,2,3`

---

## 問6（2つ選択）

```java
int[][] a = {{1, 2}, {3, 4}};
int[][] b = a.clone();
b[0][0] = 9;
b[1] = new int[]{7, 8};
```
このコードの実行後について、正しい説明を2つ選びなさい。
- A. `a[0][0]` は 9 になる
- B. `a[1]` は {7, 8} になる
- C. a と b は同じ配列インスタンスである
- D. `b[1][0]` は 7 である
- E. `a.clone()` はディープコピー（深いコピー）を行う

---

## 問7（2つ選択）

```java
Function<String, Integer> f = ［空欄］
System.out.println(f.apply("hello"));  // 5 を表示したい
```
空欄に入れて「5」が表示されるものを2つ選びなさい。
- A. `s -> s.length();`
- B. `String::length;`
- C. `s -> { s.length(); };`
- D. `(String s) -> return s.length();`
- E. `s -> s.size();`

---

## 問8（1つ選択）

```java
interface X {
    default void m() { System.out.println("X"); }
}
interface Y {
    default void m() { System.out.println("Y"); }
}
public class Main implements X, Y {
    public static void main(String[] args) {
        new Main().m();
    }
}
```
コンパイル・実行の結果は？
- A. 「X」と表示される
- B. 「Y」と表示される
- C. Mainクラスでコンパイルエラーになる
- D. 実行時に例外がスローされる

---

## 問9（1つ選択）

次のプログラムを、以下のコマンドで実行する。
```
> java Run "p q" r\"s t
```
```java
public class Run {
    public static void main(String[] args) {
        System.out.println(args.length + ":" + args[1]);
    }
}
```
出力は？
- A. `3:r"s`
- B. `4:r`
- C. `3:rs`
- D. `5:s`

---

## 問10（2つ選択）

```java
class P {
    void f(Object o) { System.out.println("Obj"); }
    void f(int i) { System.out.println("int"); }
}
```
このクラスのインスタンス `p` に対する呼び出しについて、正しい説明を2つ選びなさい。
- A. `p.f(5)` は f(int) を呼ぶ
- B. `p.f((Object)5)` は f(Object) を呼ぶ
- C. `p.f('a')` は f(Object) を呼ぶ
- D. `p.f(5L)` は f(int) を呼ぶ

---

## 問11（2つ選択）

```java
import java.util.Arrays;
import java.util.List;

List<Integer> list = Arrays.asList(1, 2, 3);
```
このlistに対する操作について、正しい説明を2つ選びなさい。
- A. `list.replaceAll(n -> n * 10)` は成功し、listは [10, 20, 30] になる
- B. `list.add(4)` は UnsupportedOperationException をスローする
- C. Arrays.asList は java.util.ArrayList のインスタンスを返す
- D. `list.set(0, 99)` は UnsupportedOperationException をスローする

---

## 問12（2つ選択）

```java
abstract class Shape {
    abstract double area();
    void describe() { System.out.println("Shape"); }
}
```
次のうち、正しくコンパイルできるものを2つ選びなさい。
- A. `abstract class Circle extends Shape {}`
- B. `class Square extends Shape { double area() { return 1.0; } }`
- C. `class Triangle extends Shape {}`
- D. `Shape s = new Shape();`

---

## 問13（1つ選択）

```java
public class Main {
    public static void main(String[] args) {
        int x = 2;
        switch (x) {
            case 1:
            case 2:
                System.out.print("A");
            case 3:
                System.out.print("B");
                break;
            case 4:
                System.out.print("C");
        }
    }
}
```
出力は？
- A. `AB`
- B. `A`
- C. `ABC`
- D. `ABABC`

---

## 問14（3つ選択）

次のうち、コンパイルエラーになるものを3つ選びなさい。
- A. `byte b = 10; int i = b;`
- B. `int i = 10; byte b = i;`
- C. `byte b = 127;`
- D. `byte b = 128;`
- E. `long l = 10; int i = l;`

---

## 問15（2つ選択）

次のうち、コンパイルできるものを2つ選びなさい。
- A. `var x = 10;`
- B. `var y;`
- C. `var z = new int[]{1, 2, 3};`
- D. `var w = {1, 2, 3};`
- E. `var v = null;`

---

## 問16（1つ選択）

```java
class Base {
    int x = 10;
    int getX() { return x; }
}
class Derived extends Base {
    int x = 20;
    int getX() { return x; }
}
public class Main {
    public static void main(String[] args) {
        Base b = new Derived();
        System.out.println(b.x + ", " + b.getX());
    }
}
```
正しい説明を1つ選びなさい。
- A. 「10, 20」と表示される
- B. 「20, 20」と表示される
- C. 「10, 10」と表示される
- D. フィールドxの重複定義によりコンパイルエラーになる

---

## 問17（1つ選択）

```java
class Item {
    private String name;
    void setName(String name) { name = name; }
    String getName() { return name; }
}
public class Main {
    public static void main(String[] args) {
        Item item = new Item();
        item.setName("Apple");
        System.out.println(item.getName());
    }
}
```
出力は？
- A. `null`
- B. `Apple`
- C. （空文字列が表示される）
- D. コンパイルエラー

---

## 問18（1つ選択）

```java
class Res implements AutoCloseable {
    public void close() { System.out.print("C "); }
}
public class Main {
    public static void main(String[] args) {
        try (Res r = new Res()) {
            System.out.print("T ");
            throw new RuntimeException();
        } catch (Exception e) {
            System.out.print("X ");
        } finally {
            System.out.print("F ");
        }
    }
}
```
出力は？
- A. `T C X F`
- B. `T X C F`
- C. `T X F C`
- D. `T C F X`

---

## 問19（2つ選択）

モジュールシステムについて、正しい説明を2つ選びなさい。
- A. exportsで公開していないパッケージは、publicクラスであっても他モジュールのコードからアクセスできない
- B. `requires transitive` を使うと、それを宣言したモジュールに依存する側が、依存先のモジュールも推移的に利用できる
- C. module-info.java はモジュールのソースのどこに配置してもよい
- D. java.baseモジュールは requires で明示的に宣言しないと使えない

---

## 問20（2つ選択）

次のうち、コンパイルエラーになるものを2つ選びなさい。
- A. `int[] a = new int[]{1, 2, 3};`
- B. `int[] b = {1, 2, 3};`
- C. `int[] c; c = {1, 2, 3};`
- D. `int[] d = new int[3]{1, 2, 3};`
- E. `int[] e = new int[3];`

---

（全20問・終わり）
