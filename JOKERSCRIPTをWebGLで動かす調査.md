# 問題１：文字が描画されない
## 調査1
- Canvas直下のTextが表示されるかチェック
  - 半角英数は表示されるが、日本語は不可

## 調査2
- FontのArialは日本語フォントではない。日本語フォントを設定する
  - 表示成功

## 解決策
http://d.hatena.ne.jp/nakamura001/20110615/1308153980 を参考に、日本語フォントを作成する。
- [みかちゃんフォント](http://www001.upp.so-net.ne.jp/mikachan/)のページを開く
- [Download]をクリック
- [Windows]用をクリック
- 使いたいフォントの[LZH版はこちら]をクリック
- ファイルを保存したらダブルクリックする
- みかちゃん.ttf をデスクトップなどにドラッグ＆ドロップして解凍
- ファイル名を[mikachan.ttf]など、半角英数に変更する
- Unityの[Project]ビューの[JOKER_GAME]>[Resources]>[novel]>[data]>images]フォルダーにドラッグ＆ドロップする
- [Hierarchy]ビューから[Wide]>[Canvas]>[MessageFrame]を開いて、[message_area]を選択
- [Inspector]ビューの[Font]欄の右の◎をクリック
- [mikachan]フォントを選択
- [Project]ビューから[JOKER_GAME]>[Resources]>[novel]>[data]>[prefab]フォルダーを開く
- [Text]を選択
- [Inspector]ビューの[Font]欄の右の◎をクリック
- [mikachan]フォントを選択
以上で、WebGLでビルドしても、文字が表示されるようになる。


# 問題２：途中でエラーが表示される
## 調査
エラー表示をして、内容を確認する。
- [File]>[Build Settings]を選択
- [Development Build]にチェックを入れる
- [Player Settings]をクリック
- [Inspector]ビューの[Publishing Settings]欄を開く
- [Enable Exceptions]欄を[Explicitly Thrown Exceptions Only]に変更
以上で、[Build And Run]をして動作を確認する。

### 結果
メモリ不足のエラーが発生していた。

## 解決策
メモリ割り当てを増やす。

- [File]>[Build Settings]を選択
- [Player Settings]をクリック
- [Inspector]ビューの[Publishing Settings]欄を開く
- [WebGL Memory Size]を増やす(512など)
- [Build And Run]でリビルドして、動作を再確認。エラーがなくなるまで、容量を増やす

以上で動作したが、他のページを開いていたりすると、WebGLに割る当てる容量が足りない、というエラーが発生する場合がある。メモリ割り当ては、作品が動作する最低限に調整する。

動作を確認したら、以下でデバッグ設定をはずしておく(動作が不安定な場合は、チェックしたまましばらく配信して、ユーザーからの報告をしてもらったほうがいいかもしれない。)
- [File]>[Build Settings]を選択
- [Development Build]のチェックを外す
- [Player Settings]をクリック
- [Inspector]ビューの[Publishing Settings]欄を開く
- [Enable Exceptions]欄を[None]に戻す

以上で、[Build]でリビルドする。

以上。
