## 概要
[CookingRecipe](https://github.com/YakohACT/CookingRecipe)をアンドロイドで動作させるために作成(つまりYakohはアンドロイドユーザー)\

元のプログラムがJavaなので、UI以外の動作は同じです。ただ、CookingRecipeのアプデをここに反映するのは気分次第のため、前バージョンの仕様かもしれないです。

アンドロイドの仕様にあわせるのが面倒なため、Claude Opusくんに全投げしてます。\
そのため、なんかやらかしても基本気づかないため、バグがあったらごめん。

想定してる使い方はPCで作ったレシピをエクスポートして、スマホにインポートする感じだけど、スマホ単体でもできます。

## スマホに入れる方法
まずAndroidを用意！少なくともサポート切れてないやつにしてね。タブレットは動作確認してないからやってみて(投げやり)

### スマホ側
1.設定 -> 端末情報 -> ビルド番号をめっっっちゃタップすると開発者向けオプションがでてくる。\
2.開発者オプションのUSBデバッグをON(設定の検索窓にUSBデバッグで入力しても出るはず)\
3.USBケーブルでPCと接続し、「USBデバッグを許可しますか？」で許可する。\
**USBデバックはリスクもあるため、自己責任で**

### PC側
コマンドプロンプトやターミナルでCookingRecipe_Androidのフォルダに移動し、\
Windowsは
```
gradlew.bat installDebug
```
MacOSとLinuxは
```
gradlew installDebug
```
を実行するとビルドからインストールまで全部やります。\
それは嫌だ！！！！って人は頑張ってAPKを作ってadbするか、Android StudioでRunしてね。

## 使い方
[CookingRecipe](https://github.com/YakohACT/CookingRecipe)とほとんど同じ

## 関連URL
[アイコン引用元](https://iconbu.com/illust/9579)
