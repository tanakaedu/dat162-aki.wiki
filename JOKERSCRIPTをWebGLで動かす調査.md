# 問題１：MessageFrameの子供のTextが表示されていない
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





  - message_areaをMessageFrameから外に出す
    - 表示されるが、MessageFrameの奥になる

- 原因の仮説
  - UI間の優先順位が指定されておらず、テキストの描画がキャンセルされるか、奥に隠れた
- 解決策の仮説
  - UI間の優先順位を調整する
- 調査
  - 上記の方法をWebで検索
    - 「unity3d UI 優先順位」で検索
    - http://albatrus.com/main/unity/7402 を読むと、Hierarchy内の並び順で優先順位が変えられることがわかった。Hierarchyビューで下に位置しているオブジェクトが、上に重ねて描画される

- 解決手順
  - [Hierarchy]ビューから[Wide]>[Canvas]>[MessageFrame]を開く
  - [message_area]をドラッグして、[Canvas]の上にドロップ
  - [message_area]をドラッグして、[MessageFrame]の下に移動

以上。



