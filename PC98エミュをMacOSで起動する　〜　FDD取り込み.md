# はじめに
目的

# 環境
- MacBook Air (M1, 2020) メモリ 16GB
- OS: macOS Big Sur (バージョン 11.4)

# RetroArch インストール

# np2kai インストール
`.dylib` が `buildbot.libretro.com` に存在するなら， RetroArch のコア一覧からインストールすれば良い．  
https://buildbot.libretro.com/

存在しない場合は，自分でコンパイルして作成する必要がある． Github のリポジトリからソースをダウンロードして，readme.mdの `Build and Install > libretro core > for Windows/Linux/macOS` を参考にコンパイルすれば，問題なく簡単にコンパイルできる．

https://github.com/AZO234/NP2kai

```shell
$ cd NP2kai/sdl
$ make
```

# PC98ソフトの準備
## PC98用FDDを吸い出す
ddコマンドで吸い出せばOK.フロッピードライブは，3モード対応(1.25MB対応)のUSBドライブをMacに繋げば，そのまま読める．

注意点
- ddコマンドで吸い出す際には，unmountしてください．
- PC98エミュでのバイナリ形式ファイルの拡張子は，`.xdf`が用いられます．

```shell
$ diskutil list                    # FDDドライブ名を調べる
$ diskutil unmount /dev/disk2      # FDDドライブを指定してアンマウント
$ dd if=/dev/disk2 of=イメージ名.xdf  # FDDの内容をダンプ
```



## ダウンロードしたソフトを使う



## ディスクイメージの中身をいじる
[DiskExplorer](https://hp.vector.co.jp/authors/VA013937/editdisk/index.html) を用いる.
Windows 用ソフトなので，動かすためには， [Wine](https://github.com/Gcenx/homebrew-wine) を導入する必要がある．


## 空のFDDイメージを作成する
```shell
$ dd if/dev/zero of=イメージ名.xdf bs=xxxxxxx count=1
```

# リンク
RetroArch: [https://www.retroarch.com/](https://www.retroarch.com/)  
Neko Project II (NP2) 改変: [https://domisan.sakura.ne.jp/article/np2kai/np2kai.html](https://domisan.sakura.ne.jp/article/np2kai/np2kai.html)  
NP2kai (github): [https://github.com/AZO234/NP2kai](https://github.com/AZO234/NP2kai)  
homebrew-wine: [https://github.com/Gcenx/homebrew-wine](https://github.com/Gcenx/homebrew-wine)  
Disk Explorer: [https://hp.vector.co.jp/authors/VA013937/editdisk/index.html](https://hp.vector.co.jp/authors/VA013937/editdisk/index.html)  