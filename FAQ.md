## 環境構築編
### Q. questions, answersテーブルにデータがありません
アプリケーションの実装前にレコードを追加したい場合は以下のSQLを実行してください。

```sql
INSERT INTO questions (user_id, body, created, modified)
VALUES
  (1, '普段PHPのフレームワークって何使ってますか？', now(), now()),
  (1, 'PHPにあったらいいなと思う機能ってありますか？', now(), now()),
  (1, 'みなさんはいつからPHPを書いてますか？', now(), now());

INSERT INTO answers (question_id, user_id, body, created, modified)
VALUES
  (3, 1, '私はLaravelです！あとたまにYiiを使っています！', now(), now()),
  (3, 1, '僕はCakePHP！', now(), now());
```

mysqlコマンドやmysqlのクライアント(Sequel Pro, MySQL Workbenchなど)で実行する方法の他に、 [initialize.sql](https://github.com/php-book/php-qa-plaza/blob/master/Docker/mysql/sqls/initialize.sql) に追加してコンテナの初回起動時に実行する方法があります。