# android.kotlin

AndroidⅠ、AndroidⅡの授業で使う補助資料のリポジトリです。

## 資料一覧

### 環境構築

| ファイル | 内容 |
| --- | --- |
| [setup.md](setup.md) | Android Studio・IntelliJ IDEAのインストールとエミュレータのセットアップ |

### Kotlin

| ファイル | 内容 |
| --- | --- |
| [kotlin.md](kotlin.md) | Kotlinの文法解説（基本、関数とクラス、コレクション、Null安全性と例外処理、高度な機能） |
| [kotlin.review.md](kotlin.review.md) | Kotlinの復習問題（章ごとの練習用コード） |

### Androidアプリ開発

| ファイル | 内容 |
| --- | --- |
| [checklist.md](checklist.md) | 各章で作成するアプリの動作確認チェックリスト |
| [error.md](error.md) | よくあるエラーと対処方法 |
| [room.md](room.md) | Room（データベース）を使うための Gradle 設定 |
| [google.books.api.md](google.books.api.md) | Google Books API の認証情報（APIキー）の作成手順 |
| [wikipedia.md](wikipedia.md) | Wikipedia API の検索URLの例 |
| [kimatus.md](kimatus.md) | 期末課題「集中学習タイマー」アプリの仕様 |

## その他のファイル

| ファイル・フォルダ | 内容 |
| --- | --- |
| [add_toc.py](add_toc.py) | Markdownに目次（`##`・`###` 見出し）を自動挿入するスクリプト |
| [images/](images/) | 動作確認用の画像（[error.md](error.md) から参照） |
| [jpg/](jpg/) | [setup.md](setup.md) で使用する画像 |

### 目次の更新方法

`<!-- TOC -->` と `<!-- /TOC -->` の間が目次に置き換わります。

```bash
python3 add_toc.py kotlin.md --inplace
```
