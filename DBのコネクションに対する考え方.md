# TL; DR

これは @takuya032 氏の実験結果をまとめたものです。Thank you!!!!! @takuya032


- コネクションプーリングは必須か？
  - ref. [コネクションプーリングは実際必要なのか（PostgreSQL） | TECHSCORE BLOG](https://www.techscore.com/blog/2019/09/19/%E3%82%B3%E3%83%8D%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%97%E3%83%BC%E3%83%AA%E3%83%B3%E3%82%B0%E3%81%AF%E5%AE%9F%E9%9A%9B%E5%BF%85%E8%A6%81%E3%81%AA%E3%81%AE%E3%81%8B%EF%BC%88postgresql%EF%BC%89/)
  - "コネクションプーリングなしと比べて約10倍速いです。コネクションプーリングは有効"
  - 必須ではないが、あると早くなる
- 懸念というか考察(by aiharaさん)
  - cp(connection pooling)を使うととsharedRDBへのロードバランシングが偏る
    - 寿命の長い負荷分散は難しい
     - cf. websocket, grpcの接続の例
  - cpを使うと急激なスケールアウトが起きるとRDBへのコネクションがサチる
    - サチる=saturation=飽和する、限界に達してしまう、のような意味
  - 毎回のDB接続の際にDNSに毎回アクセスすることなり、名前解決の結果をlinuxはデフォルトだとキャッシュしてくれないから、つらみがあるかも
    - cpするってことは常にコネクションを用意しておくことになるので、この懸念がある?ってことなのかな
  - note
    - ProxySQLというミドルウェアが良い

# BackGround

- API作るときに、1回コネクションを繋いで、そのコネクションを使い回すほうがよいのか
- それとも、リクエスト毎に毎回コネクションを繋いだほうが良いのか、ということで議論がはっせいした

# Problem

- DBに対して並列でくるリクエストをさばくとき、1コネクションを使い回すべきか、それともリクエストごとにコネクション繋いだほうがいいのか、わからない

# Approach

下記のテストケースを用意し実験する。なおこの実験ケースはminami氏のものを参考にした。

DBはmysql, リクエストにはgormを使う。

|case|num of connection|num of request|note|
|----|----|----|----|
|1|1|3000||
|2|10|3000|手動connection poolする感じ|
|3|100|3000||

repo: https://github.com/sakaba-project/DBConnetionExperiment

# Result

nリクエストにたいしてnコネクションがよい。