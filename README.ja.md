Here is the translation of the English markdown chunk to Japanese:

# QRリーダー
The English README is here: [README.md](README.md)

シンプルなQRコードリーダーWebアプリケーションです。

## デモ
https://code4fukui.github.io/qrreader/

## 説明
QRコードリーダーのWebアプリケーションです。カメラへのアクセス権限を要求し、QRコードを読み取ります。読み取った内容はクリップボードにコピーされます。

## 使用方法
1. アプリケーションを開きます。
2. カメラへのアクセス許可を求められたら、許可してください。
3. QRコードを画面内に表示してください。
4. QRコードの内容がクリップボードにコピーされます。

## 開発者向け情報
このプロジェクトはJavaScriptで開発されており、[WebAssembly](https://webassembly.org/)を使用しています。

コードはGitHubで公開されています:
https://github.com/code4fukui/qrreader

## 機能
- デバイスのカメラから実時間でQRコードを検出して表示する
- 検出したURLを自動的にブラウザーで開く

## 要件
このアプリケーションには、デバイスのカメラにアクセスできるウェブブラウザが必要です。

## 使用方法
1. [QR Reader デモ](https://code4fukui.github.io/qrreader/)をウェブブラウザで開きます。
2. プロンプトが表示されたら、ブラウザがデバイスのカメラにアクセスすることを許可します。
3. カメラをQRコードに向けると、アプリケーションが自動的にコードを検出し、その内容を表示します。
4. QRコードがURLを含んでいる場合、アプリケーションはそのURLをブラウザで開きます。

## データ / API
このアプリケーションは、QRコード検出のために[jsQR](https://github.com/cozmo/jsQR)ライブラリを使用しています。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
