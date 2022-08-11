# 準備

- HDDのルートにARSを全部コピーする（demoディスクも全部）(`hdd10m.hdi`)
   - demoディスクのコピーは最後にすると，config.sysとかも編集しなくていいと思う（多分）
- 空っぽのセーブ用FDDを作成(`ARS_save.xdf`)
- 以下の .cmdファイルを作成

[魔導物語ＡＲＳ.cmd] .cmdファイルからの相対パスを書く
```
np2kai madouars/hdd10m.hdi madouars/ARS_save.xdf
```

＜問題発生＞　上記ファイル内の順番は起動順に関係ないので，FDDから起動しようとしてくる  
＜解決策＞ PC98のディップスイッチを切り替えて，起動順を変える  
  
np2kai起動時に，Endキーを押すとディップスイッチ切替画面に入れる．  
Macbookの場合には，「fn + →」で入れる．  
  
■ディップスイッチ切替画面  
<img width="400" alt="スクリーンショット 2022-08-10 16 17 28" src="https://user-images.githubusercontent.com/16011609/183839351-1e890614-9195-4c35-a3a1-43cf3b06f4ef.png">  
  
■メモリスイッチの設定画面  
<img width="400" alt="スクリーンショット 2022-08-10 16 17 37" src="https://user-images.githubusercontent.com/16011609/183839527-4caf8871-c733-4739-9d6b-3f596ca825c0.png">  
  
■立ち上げ装置の設定画面  
<img width="400" alt="スクリーンショット 2022-08-10 16 18 03" src="https://user-images.githubusercontent.com/16011609/183839695-ae834dd2-e53e-4542-9ad1-f5bcc2240e99.png">  
  
左右キーで項目内切り替え，上下キーで項目切り替え  
- 立ち上げ装置： `BOOT on hard disk 1`
- 固定ディスク優先割付： `指定する： hard disk -> floppy disk`
  
これで起動前設定終わり  
  
# 起動
- コア：np2kai 選択
- コンテンツ：魔導物語ＡＲＳ．cmd を選択

これで，セーブ・ロード時に，何も聞かれずに，そのままセーブ・ロードができる！！！  
便利．