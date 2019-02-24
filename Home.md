# 『はじめての PHP プロフェッショナル開発』
書籍『はじめての PHP プロフェッショナル開発』のサポートリポジトリです。

## サンプルコード
このリポジトリでは書籍で使用するサンプルコードを公開しています。
サンプルコードは章ごとにブランチを分けて用意しています。

### 章とブランチの対応表
| ブランチ名                                                     | **章**                                | 内容                                      |
| ------------------------------------------------------------ | ------------------------------------- | ----------------------------------------- |
| [chapter-05](https://github.com/php-book/php-qa-plaza/tree/chapter-05) | Chapter 05 チームのための開発環境構築 | CakePHPのインストール。初期データの登録。<br>phpunit/phpunitのインストール。テスト用DBの設定を追加。 |
| [chapter-07](https://github.com/php-book/php-qa-plaza/tree/chapter-07) | Chapter 07 CakePHPを使ってみよう      | Layoutの設定を追加。<br>[chapter-05との差分](https://github.com/php-book/php-qa-plaza/commit/5d8a79d423d86f50faff051b1e2bf3d710ef2561)                      |
| [chapter-08](https://github.com/php-book/php-qa-plaza/tree/chapter-08) | Chapter 08 質問と回答機能の実装       | 質問と回答機能を追加。<br>[chapter-07との差分](https://github.com/php-book/php-qa-plaza/commit/469191db6c104a3c800fff1b0c2b32b9c574ba2f)                    |
| [chapter-09](https://github.com/php-book/php-qa-plaza/tree/chapter-09) | Chapter 09 ユーザー管理機能の実装     | ユーザー管理機能を追加。<br>[chapter-08との差分](https://github.com/php-book/php-qa-plaza/commit/48cc9c5cdd14ea53e5a01be7fb4b09ec7658341f)                  |
| [chapter-10](https://github.com/php-book/php-qa-plaza/tree/chapter-10) | Chapter 10 テストコードを書く         | テストを追加。<br>[chapter-09との差分](https://github.com/php-book/php-qa-plaza/commit/6e035d3b095000d77ee7843d4f65d2361e9dac6f)                            |
| [master](https://github.com/php-book/php-qa-plaza/tree/master) | なし（書籍では扱っていない内容を含むブランチ）         | [TravisCIの設定とphpcsの実行](https://github.com/php-book/php-qa-plaza/pull/1)<br>[書籍で扱っていないテストを追加](https://github.com/php-book/php-qa-plaza/pull/2)                            |

### サンプルコードの利用方法
利用したいブランチのサンプルコードを`git clone`、またはGitHubの「Download」ボタンからダウンロードして下さい。
ダウンロードしたフォルダを開き、`docker-compose up -d`コマンドでアプリケーションを起動することができます。
起動したアプリケーションには http://localhost:5000/ でアクセスできます。

```
$ git clone git@github.com:php-book/php-qa-plaza.git -b 利用したいブランチ名(ex. `chapter-07`)
$ cd php-qa-plaza
$ docker-compose up -d
```

## 書籍について
### 出版社サポートページ
https://www.shuwasystem.co.jp/book/9784798047492.html