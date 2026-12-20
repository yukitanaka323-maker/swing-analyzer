# スイング分析（PWA）

ゴルフのスイング動画を端末の中だけで読み込み、スロー・コマ送り・描き込み・2画面比較・骨格検出・自動診断を行う個人用ツールです。動画はどこにも送信・保存されません。

## 使い方
- ブラウザで公開URLを開き、「動画を選ぶ」から端末の動画を読み込みます。
- iPhone（Safari）: 共有ボタン →「ホーム画面に追加」
- Android（Chrome）: メニュー →「アプリをインストール」/「ホーム画面に追加」
- Windows（Chrome / Edge）: アドレスバー右の「インストール」アイコン

一度開くと解析用ファイル（約28MB）が端末に保存され、以後はオフラインでも動きます。

## 構成
- `index.html` … アプリ本体
- `vision_bundle.mjs`, `wasm/` … MediaPipe Tasks Vision 0.10.21（Apache-2.0）
- `pose_landmarker_full.task` … MediaPipe Pose Landmarker (full, float16)（Apache-2.0）
- `manifest.webmanifest`, `icons/`, `sw.js` … PWA用

## 更新するとき
ファイルを変えたら `sw.js` の `VERSION` を上げてください。端末側は次に開いたとき新しい版に入れ替わります。
