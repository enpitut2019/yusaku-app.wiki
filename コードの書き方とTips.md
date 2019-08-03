## 最も大事なこと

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

## ブランチ名

**ブランチ名は作業単位で区切りましょう。** 
具体的には次のような感じです。作業名には、`add`(新機能), `update`(既存のものの見た目の更新), `fix`(既存のもののバグ修正) をつけよう。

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
function SomeClass(hoge, fuga) { // クラス SomeClass （のコンストラクタ関数と考えることができる）
  // ...
}
```

困ったら[Felix's Node.js Style Guide](http://popkirby.github.io/contents/nodeguide/style.html) に従いましょう。  

### JavaScriptにおけるクラス定義について
C++, Javaなどのオブジェクト指向型に慣れている人は、 `function`文でクラスを定義するのに違和感を覚えるかもしれません。  
JavaScriptはオブジェクト指向型言語ですが、プロトタイプベースのオブジェクト指向型言語であることに注意しましょう。  
大まかに言えば、**（クラスベースの言語であるC++, Javaなどとは異なり）** クラスオブジェクトからインスタンスオブジェクトを生成する **のではなく** 、 **すべてのオブジェクトはインスタンスであり** 新しいインスタンスを生成するときはインスタンスのコピーを作る形になります。  
`function`文で「クラス」を定義しているのは、実はインスタンスオブジェクトの複製を生成する関数を定義しています。  

ECMAScript2015 からはクラスベースの言語のクラス定義に **似た** クラス定義記法として `class` 文が追加されています。`class` 文は **糖衣構文である**ことに注意してください。

```
function SomeClass(hoge, fuga) { // クラス SomeClass
  // ...
}

// 上の定義はほとんど下の定義と同じです

class SomeClass() { // クラス SomeClass
  constructor(hoge, fuga) {
    // ...
  }
}
```

`function`文によるクラス宣言と`class`文によるクラス宣言の違いは、Hoistingの有無にあります。`class`文によるクラス宣言はHoisting **されない** ため、あるクラスを利用する行より前にそのクラスが宣言されている必要があります。

```
function SomeClass(hoge, fuga) { // クラス SomeClass
  // ...
}

// 上の宣言はほとんど下の宣言と同じです

class SomeClass() { // クラス SomeClass
  constructor(hoge, fuga) {
    // ...
  }
}
```

この辺の話は僕(yaplus)も間違えているかもしれないので、 次のサイトを参考にしてください：  
https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/function
https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Classes
https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Functions/Method_definitions
https://qiita.com/niisan-tokyo/items/83582bc0646239cf6cb8
https://qiita.com/uhyo/items/ab8e273e1eb71d02e29a

## HTML/JSX(XML部分)

クラス・ID名はUCCを使いましょう。