# 目的

初学者で、ginのroutingのテストをテストコードを書いていくイメージを持てるようにする

# 手短に説明したバージョン

- githubでのginでのテスト手法をパクるだけ
  - https://github.com/gin-gonic/examples/blob/master/basic/main_test.go
- 2020-06-07現在、`"/"`のレスポンスがhtmlを返すようになっているため、イメージがわかりにくいかもしれないが、
実際はjsonが返ってくるので、テストデータはjsonでベタ書きすることになると思う。

# 詳細に説明したバージョン

golangにおけるテスト手法として、今回はginの公式ドキュメントに示されていたテスト手法を実装した。
* cf. https://github.com/sakaba-project/sakaba/pull/24

この手法の例として解説を行う。

## 課題感

* golangでのテストの書き方がわからない
* golangでのテストの実行の仕方がわからない

## 意識したこと

* とりあえずかける部分でテストを書いた。
* 単体テストすべきものが存在しないと判断し、結合テストをとりあえず記述した。
* アドバイスからドキュメント不足を受け、自分でも共感したため、そのギャップ補うためドキュメントを書きたい。

## あると良い知識

* sakabaにて`go run`などでプログラムを実行できる
* `tour of go`などでのgolangの文法をある程度知っていること

## アプローチ

### 調査

まず、テストを書くにあたって調査を行った。
第一に、golangでのテストをどのように書くことができるのか、を調査をした。
Qiitaの記事で下記を発見した

* ref. [はじめてのgo test - Qiita](https://qiita.com/marnie_ms4/items/e51cc6d879cc9ad07af3)

また、golangの公式ページも確認するとテストの書き方が書いてあった。

* ref. testing - The Go Programming Language - https://golang.org/pkg/testing/

公式ページを翻訳をかけると以下のように書いてあることがわかった。

> 新しいテストスイートを作成するには、ここで説明するTestXxx関数を含む、名前が_test.goで終わるファイルを作成します。テストするパッケージと同じパッケージにファイルを置きます。このファイルは通常のパッケージビルドから除外されますが、...

よって下記のことがわかった。

* テストを書くには **ファイル名はテスト対象のファイル名に`_test.go`を加えたファイルを作成する必要** があること
* **内部の関数は`TestXxx`という命名にする** 必要があること
* ビルド時には無視されること

これらのことがわかった状態で、ginにおけるテストをどのように行うかわからなったため、
ginの公式ページを見に行った。

* ref. gin-gonic/gin - https://github.com/gin-gonic/gin

リポジトリを見ていると、`examples`というディレクトリがあるのが目についた。
これをみていくことにした。追っていくと、`examples`は別リポジトリに切り分けておいてあることがわかった。

* ref. gin-gonic/examples - https://github.com/gin-gonic/examples

様々な例があったが、とりあえず基本っぽそうな`basic`ディレクトリを見に行った。

* ref. examples/basic at master · gin-gonic/examples - https://github.com/gin-gonic/examples/tree/master/basic

内部を見ると`main.go`と`main_test.go`があり、先程の

> テストを書くには **ファイル名はテスト対象のファイル名に`_test.go`を加えたファイルを作成する必要** があること

ということの具体例として改めて記憶した。次にテストコードの実装を見に行った

* ref. examples/main_test.go at master · gin-gonic/examples - https://github.com/gin-gonic/examples/blob/master/basic/main_test.go

ここで、この中に定義されいている関数として、`TestPingRoute`があることがわかり、先程の

> **内部の関数は`TestXxx`という命名にする** 必要があること

ということの具体例として改めて記憶した。

### 実際に実装してみる

先程からの見ていた **テストコードではrouterのテストをして** おり、これが現状のsakabaのコードと見比べて明らかに利用しやすい形だったため、**この手法を同じように行う** ことを考え、下記のように実装した。

* ref. add; routing test for main.go by shamisonn · Pull Request #24 · sakaba-project/sakaba - https://github.com/sakaba-project/sakaba/pull/24/commits/afe2d02653eab1b7049491aaaa850e71109fc384

実装時に考慮したのは、まずテスト時に使う`testing`というパッケージの使い方を記憶から思い出すようにして実装した。
なんとなく記憶から書いてしまったが、 **公式ドキュメントを添える** とすれば下記のリンクが参考になりそうである。

* ref. testing - The Go Programming Language - https://golang.org/pkg/testing/#pkg-examples
  * (翻訳するとわかりやすいかもしれない)

公式のドキュメントでは、絶対値を算出する関数`Abs`に対してテストを行っている

```golang
func TestAbs(t *testing.T) {
    got := Abs(-1)
    if got != 1 {
        t.Errorf("Abs(-1) = %d; want 1", got)
    }
}
```

上記コードにおけるポイントは下記であると思う

* **テスト関数には`t *tesing.T`というものが引数** として定義されている
* `if got != 1 { ...` という形で、 **期待値との比較は`if`を利用して書いている**
  * rspecなどのテストフレームワークによくある`assert`などは存在しないため。
* **`t.Errorf`によってテスト失敗時にエラーとして出力** している
  * ちなみにここが`t.Errorf`のドキュメント: testing - The Go Programming Language - https://golang.org/pkg/testing/#B.Errorf
  * Errorf is equivalent to Logf followed by Fail. と説明があるので、テスト失敗時に指定の通りログを出してエラーを出すようする関数ということがわかる

---

これらを踏まえて改めて、gin公式のexamplesを見てみると、
golangの公式ドキュメントとは違い、 **`assert`を利用している** 箇所があることがわかる

* ref. https://github.com/gin-gonic/examples/blob/63ea058ad3edfab27f5fade9a57e1b7e0958174d/basic/main_test.go#L18-L19

これは、`"github.com/stretchr/testify/assert"`をimportしていることから、外部ライブラリであることがわかる。
参照しているライブラリは下記である。

* ref. stretchr/testify: A toolkit with common assertions and mocks that plays nicely with the standard library - https://github.com/stretchr/testify

そこで、

* (1). golangの公式ドキュメントに沿う形、つまり、比較を`if`を利用する形でテストを書く
* (2). ginの公式ドキュメントに沿う形、つまり、assertを利用するように外部のテストライブラリを導入する

という2点でどちらが適切か、という考察を行った。考察にはメリットとデメリットを列挙することで考察とした。

#### (1)の場合

**メリット**
* テストライブラリに依存することがなくなり、外部要因でテストできなくなるリスクがない
* golang流のテストの書き方を強制され、良い意味でgolangに慣れる

**デメリット**
* `if`文を大量に書くことになったとき、効率化を目指し、結局自作assert関数をつくることになる
  * このようにした場合、便利なassert関数をつくることに終始することになり、本来やりたいことができないリスクがある
* 自作assert関数を作らない場合、コードが冗長になり辛さを感じそう（これは個人的な感想）

#### (2)の場合

**メリット**

* 簡潔にテストが記述できる
* 自分でテストフレームワークを記述する必要性が消える

**デメリット**

* テストのカスタマイズ性が下がる
  * go好きな人からすると、ここの点で嫌がる人は多そう
* 万が一テストライブラリのメンテナーがいなくなった場合、めんどい

#### result

上記のメリデメを踏まえたとき、

> 自作assert関数をつくること

の面倒くささを強く感じたため、外部ライブラリをあえて採用するようにした。

### testifyの使い方

下記のドキュメントを参考にした。

* assert - GoDoc - https://godoc.org/github.com/stretchr/testify/assert


### 実際にテストを実行してみる

幸いにもmakeコマンドにてすでにテストを実施するコマンドを記述済みなため、

* `make test`

とすればテストが実施できる。実際にテストすると、下記のようなログが出る

##### 成功時
```
~/g/s/g/s/sakaba > make test
go test -v -covermode=count
=== RUN   TestIndexRoute
--- PASS: TestIndexRoute (0.00s)
PASS
coverage: 80.0% of statements
ok  	github.com/sakaba-project/sakaba	0.014s
```
`TestIndexRoute`という自分で定義した関数が実施されている事がわかる。

次にあえて失敗させてみて、エラー時の挙動を説明する。

もともと
```
assert.Contains(t, w.Body.String(), "Hello")
```
となっていた部分を
```
assert.Contains(t, w.Body.String(), "Hllo")
```
とすることで、テストを失敗させてみる。

##### 失敗時
```
~/g/s/g/s/sakaba > make test
go test -v -covermode=count
=== RUN   TestIndexRoute
    TestIndexRoute: main_test.go:22:
        	Error Trace:	main_test.go:22
        	Error:      	"<!DOCTYPE html>
        	            	<html lang="ja">
        	            	<head>
        	            	    <meta charset="UTF-8">
        	            	    <title>Sample App</title>
        	            	</head>
        	            	<body>
        	            	    <h1>Hello World!!!</h1>
        	            	</body>
        	            	</html>
        	            	" does not contain "Hllo"
        	Test:       	TestIndexRoute
--- FAIL: TestIndexRoute (0.00s)
FAIL
coverage: 80.0% of statements
exit status 1
FAIL	github.com/sakaba-project/sakaba	0.014s
make: *** [Makefile:31: test] Error 1
```

エラーとして失敗している事がわかる。特に、
```
Error:      	"<!DOCTYPE html>..." does not contain "Hllo"
```
となっているところは、いい感じに **メッセージの出力をテストフレームワークであるtestifyがやってくれている**事がわかる部分である。


# 参考リンク

* [A Tour of Go](https://go-tour-jp.appspot.com/welcome/1)
* [はじめてのgo test - Qiita](https://qiita.com/marnie_ms4/items/e51cc6d879cc9ad07af3)
* [testing - The Go Programming Language](https://golang.org/pkg/testing/)
* [gin-gonic/gin](https://github.com/gin-gonic/gin)
  * [gin-gonic/examples](https://github.com/gin-gonic/examples)
* [stretchr/testify](https://github.com/stretchr/testify)
  * [assert - GoDoc](https://godoc.org/github.com/stretchr/testify/assert)
