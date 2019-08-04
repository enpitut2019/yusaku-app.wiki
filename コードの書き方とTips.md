## コードを書く上での作法

- **コードの意図が伝わるようにしよう**
  - まともな変数・クラス・関数名があれば一目でその処理がわかるはず
  - ある変数の意味をコメントで説明する必要があれば、その変数名が良くないかもしれない
  - マジックナンバー（変化しない数値や文字列）は定数として定義しよう
  - **変数の命名にヒントになるサイト：** [Codic](https://codic.jp/engine)
- **視覚的にその構造が分かりやすいコードを書こう**
  - コードゴルフのようなコードを書くのはやめよう
- **再利用性の高いコードを書こう**
  - 同じような処理があるときはコピペをせずに関数化しよう
  - コードのシルエットが似ているときは関数化できるチャンスだと考えよう
- **一度に一つの処理をするようにしよう**
  - 計算結果を一旦変数に代入したり、処理を複数の関数に分けるなど、コードを分割しよう

## gitのブランチ

**ブランチ名は作業単位で区切りましょう。** 
具体的には次のような感じです。作業名には、`add`(新機能), `update`(既存のものの見た目の更新), `fix`(既存のもののバグ修正) をつけましょう。

```
feature/<作業日>/<自分の名前>/<作業名>

# 例 （新機能 some-good-feature を追加したとき）
feature/20190803/yaplus/add-some-good-feature
```

## コミットメッセージ

短く簡潔な日本語で書きましょう。他の人に作業内容がわかるようにしましょう。  
長文になると一目でわかりづらい、というか長文になるような作業配分が誤りかもしれません。

## JavaScript

```
// インデントはスペース2個にしましょう

// 中括弧は文と同じ行に書きます
if (true) {
  // ...
}

// 定数（再代入が不要）はconstを使いましょう（ブロックスコープ）
// 特にパラメータ定数があればすべて大文字のスネークケースを使いましょう
const FUGA_HOGE

// 変数はなるべくletを使いましょう（ブロックスコープ）
// 変数名は最初が小文字からはじまるキャメルケース（LCC）を使いましょう
let fooBar;
var barFoo;
function someFunction(x) { // 関数someFunction()
  // ...
}

// クラス名は最初が大文字からはじまるキャメルケース（UCC）を使いましょう
function SomeClass(hoge, fuga) { // クラス SomeClass （のコンストラクタ）
  // ...
}
```

困ったら[Felix's Node.js Style Guide](http://popkirby.github.io/contents/nodeguide/style.html) に従いましょう。  

### クラスについて

#### 結論：class文を使いましょう

JavaScriptはオブジェクト指向型言語ですが、**プロトタイプベース**のオブジェクト指向型言語です。  
大まかに言えば、**（クラスベースの言語であるC++, Javaなどとは異なり）** クラスオブジェクトからインスタンスオブジェクトを生成する **のではなく** 、 **すべてのオブジェクトがインスタンス（のようなもの）であり** 新しいオブジェクトを生成するときはあるオブジェクトの原型（プロトタイプ）のコピーを作る形になります。  
以降の説明では、クラスベースの言語に慣れていると仮定して、**便宜上**クラスケースの言語における「クラス」や「インスタンス」をJavaScriptに当てはめていると考えてください。

JavaScriptにはクラスの定義（実際にはオブジェクトの生成）の手段がいくつかあります。1つは上のように`function`でクラスを定義する方法です （これをオブジェクトの**コンストラクタ関数**といいます）。C++, Javaなどに慣れている人は、 `function`文でクラスを定義するのに違和感を覚えるかもしれません。`function`文で「クラス」を定義しているのは、実はオブジェクトを生成するコンストラクタ関数を定義しています。  
```
// コンストラクタ
function Car (name) {
  this.name = name; // オブジェクトの持つ変数
  this.brake = function() { // インスタンスメソッド
    console.log('キキーッ');
  };
}

// prototypeを用いてインスタンスメソッドを追加することもできる
Car.prototype.drive = function () {
  console.log('ブーン');
};

// クラスメソッドを追加することもできる
Car.isCar = function (obj) {
  return Car.prototype.isPrototypeOf(obj);
};

// Carを継承したSedanを追加
function Sedan () {
  /* 略 */
}
Sedan.prototype = new Car(); // SedanのprototypeチェーンにCarを追加（＝継承）
// Object.setPrototypeOf(Sedan.prototype, Car.prototype); と書くこともできる

// 下の2つは同じprototype(Car)をチェーン上に持つ
let car = new Car('カローラ');
let sedan = new Sedan('クラウン');
```

クラスベースの言語における継承チェーンにあたるものは、JavaScriptにおいては同じクラス同士て共有される`prototype`チェーンとして考えることができます。たとえば、上の例での`car`と`sedan`は同じ`prototype`を共有しています。  

ECMAScript2015 からはクラスベースの言語のクラス定義に **似た** クラス定義記法として `class` 文が追加されています。`class` 文は上のコンストラクタ関数の **糖衣構文である**ことに注意してください。

```
// class
class Car {
  constructor(name) {
    this.name = name; // オブジェクトの持つ変数
  }

  brake() { // インスタンスメソッド
    console.log('キキーッ');
  };
  
  static isCar(obj) { // クラスメソッド
    return Car.prototype.isPrototypeOf(obj);
  };
}

// 継承の書き方もクラスベースの言語に似ている
class Sedan extends Car {
  constructor(name) {
    super(name);
    /* 略 */
  }

}
```
あくまでJavaScriptの本質を隠蔽して、クラスベースの言語「らしく」しているコードであることから、`class`文の利用は好まれない場合があります。( https://postd.cc/javascript-inheritance-patterns/ )

`function`文によるクラス宣言と`class`文によるクラス宣言の違いは、Hoistingの有無にあります。`class`文によるクラス宣言はHoisting **されない** ため、あるクラスを利用する行より前にそのクラスが宣言されている必要があります。

```
const x = new SomeClass(); // クラス定義より前に書かれているのでエラーとなる

class SomeClass {}
```

** ここでは、Reactのcomponentの記法の慣例や、みなさんがクラスベースの言語に慣れていることから、class文を使うことにしましょう。**

このほかにもオブジェクトをreturnする関数（ファクトリ関数）によるオブジェクトの生成方法がありますが、ここでは扱いません。  
この辺の話は僕(yaplus)も間違えているかもしれないので、 次のサイトを参考にしてください：  
https://medium.com/javascript-scene/javascript-factory-functions-vs-constructor-functions-vs-classes-2f22ceddf33e
https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/function
https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Classes
https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Functions/Method_definitions
https://qiita.com/niisan-tokyo/items/83582bc0646239cf6cb8
https://qiita.com/uhyo/items/ab8e273e1eb71d02e29a

## HTML/JSX(XML部分)

クラス・ID名はUCCを使いましょう。

## CSS

表示が上にあるものから順にスタイルを記述しましょう。