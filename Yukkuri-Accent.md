# ゆっくりボイス AquesTalk MeCab UniDic 抑揚 アクセント

YMM ゆっくりムービーメーカーに実装されているような抑揚記号の自動付与を実現したい。

- [ゆっくりの誤読率を減らしたい・発音を自動付与したい | 饅頭遣いのおもちゃ箱](https://manjubox.net/ymm3/faq/editing/h201479121321539/)


## AquesTalk

- [AquesTalk 音声記号列仕様書 Version 1.8](https://www.a-quest.com/archive/manual/siyo_onseikigou.pdf)


## 抑揚・アクセント処理の実装例

- PHP : [ゆっくりボイスをしゃべらせるためのPHPプログラム「YukkuriTalk」を作成してみました｜技術ブログ｜北海道札幌市・宮城県仙台市のVR・ゲーム・システム開発 インフィニットループ](https://www.infiniteloop.co.jp/tech-blog/2013/02/yukkuritalk/)
    - [ketaiorg/YukkuriTalk: ゆっくりが指定した文字をしゃべってくれるプログラムです](https://github.com/ketaiorg/YukkuriTalk)
    - mingw32・wine を使って Windows 版 DLL を利用している
        - [Wineでもゆっくりしていってね！！！ - ⊥=⊥](https://xanxys.hatenablog.jp/entry/20100116/1263608651)
    - [ketaiorg/YukkuriTalkServer: 受け取った文字列をゆっくり声で喋らせ、wavファイルの形でダウンロードさせるサーバプログラムです。](https://github.com/ketaiorg/YukkuriTalkServer)
    - [ketaiorg/YukkuriTalkClient: YukkuriTalkClientは引数に与えた文字列をゆっくり声で喋らせるというプログラムです。YukkuriTalkServerとセットで使うことを前提としています。](https://github.com/ketaiorg/YukkuriTalkClient)
- Ruby : [ゆっくりにアクセントをつけてみた - masarakki's blog](https://masarakki.github.io/blog/2012/10/07/make-yukkuri-to-use-accent/)
    - [masarakki/yukkurid: yukkuri daemon](https://github.com/masarakki/yukkurid)
- Python : [さらにUnidicを使って、日本語にアクセントをつけてみる: takayanの雑記帳](https://neu101.seesaa.net/article/142867723.html)
    - [mmtts091.zip](https://neu101.up.seesaa.net/image/mmtts091.zip) : [PythonでMBROLAを使って日本語をしゃべらせる: takayanの雑記帳](https://neu101.seesaa.net/article/142356830.html)
    - [mmtts092.zip](https://neu101.up.seesaa.net/etc/mmtts092.zip)
    - [mmtts093.zip](https://neu101.up.seesaa.net/etc/mmtts093.zip) : [そして、Ubuntuに対応してみた。: takayanの雑記帳](https://neu101.seesaa.net/article/143032205.html)
    - [mmtts094.zip](https://neu101.up.seesaa.net/etc/mmtts094.zip) : [最終的に mbrola.exe を使うことにする: takayanの雑記帳](https://neu101.seesaa.net/article/143115175.html)
    - [mmtts095.zip](https://neu101.up.seesaa.net/etc/mbtts-0.95.zip) : [日本語音声合成 Python パッケージ mbtts: takayanの雑記帳](https://neu101.seesaa.net/article/144567374.html)
    - [mbtts-0.97.3.zip](https://neu101.up.seesaa.net/etc/mbtts-0.97.3.zip) : [AquesTalk2 も GNOME Orca で 使えるようにしてみた: takayanの雑記帳](https://neu101.seesaa.net/article/160388126.html)
    - [mbtts-0.97.6.zip](https://neu101.up.seesaa.net/etc/mbtts-0.97.6.zip) : [GNOME Orca で MBROLA と mecab を使って日本語をしゃべらせる方法: takayanの雑記帳](https://neu101.seesaa.net/article/159684939.html)
    - [mbtts-0.97.9.zip](https://neu101.up.seesaa.net/etc/mbtts-0.97.9.zip) : [mbtts を Open JTalk 1.03 に対応させるときに困ったこと: takayanの雑記帳](https://neu101.seesaa.net/article/199428693.html)
- Rust + C++ : [3c1u/YukkuriTool: ゆっくり実況支援ツール](https://github.com/3c1u/YukkuriTool)

### その他実装

- Java + AquesTalk Pi : [mizo0203/timeline-yukkuri-talker: Raspberry Pi でゆっくり達に Twitter タイムラインを読み上げてもらう](https://github.com/mizo0203/timeline-yukkuri-talker)
- Python + AquesTalk Pi : [yymm/yukkuri_server: ゆっくりに喋らせるPythonサーバ](https://github.com/yymm/yukkuri_server)
- Ruby + AquesTalk Pi : [felinebabies/osc_yukkuri: oscでゆっくり声を再生するサーバ](https://github.com/felinebabies/osc_yukkuri)
    - [felinebabies/yukkuri_osc: ゆっくりニュースを読み上げる機をOSCで操作するサーバ](https://github.com/felinebabies/yukkuri_osc)
- Python + SayKana (Mac) : [shikajiro/yukkuri-voice-tweet: ツイートをゆっくりボイスが読み上げてくれるスクリプトです。](https://github.com/shikajiro/yukkuri-voice-tweet)
    - [SayKana - Mac用音声合成プログラム](https://www.a-quest.com/quickware/saykana/)
        - (Archive.org) [SayKanaの詳細情報 : Vector ソフトを探す！](http://web.archive.org/web/20210801063751/https://www.vector.co.jp/soft/dl/mac/art/se475878.html)
- Python + SayKana (Mac) : [MSZ006AEUG/yukkuri-j: ゆっくり実況J](https://github.com/MSZ006AEUG/yukkuri-j)
- Java : [umjammer/vavi-speech: 🗣 Java Text to Speech (JSAPI) engines (google cloud, cocoa, aquestalk(ゆっくり))](https://github.com/umjammer/vavi-speech)
    - [umjammer/vavi-speech2: 🗣 Java Text to Speech (JSAPI2) engines (google cloud, cocoa, open jtalk, aquestalk(ゆっくり), voicevox(ずんだもん))](https://github.com/umjammer/vavi-speech2)
- C# : [Hashibutogarasu/YukkuriCli: C#でゆっくりボイスを出せるクラス](https://github.com/Hashibutogarasu/YukkuriCli)
- Node.js (For Mac) : [aquestalk-mac - npm](https://www.npmjs.com/package/aquestalk-mac)
    - [taku-o/aquestalk-mac: AquesTalk javascript library for Mac.](https://github.com/taku-o/aquestalk-mac)
- Node.js (For Mac) : [yukkuri-hukikae-on-mac/ at main · shinshin86/yukkuri-hukikae-on-mac · GitHub](https://github.com/shinshin86/yukkuri-hukikae-on-mac/tree/main)


## フリーソフト

- [ボイトレ先生とは](http://www.maplesoft.jp/voice/index.html)
    - [Download mecab-0.98.exe (MeCab)](https://sourceforge.net/projects/mecab/files/mecab-win32/0.98/mecab-0.98.exe/download)
        - 32Bit 版・Shift-JIS でインストールする
    - 「記号ファイル作成」で AquesTalk 向け音声記号のテキストファイルが出力できる
- Node.js (Electron For Mac) : [MYukkuriVoice | 動画作成用ゆっくりボイス App for Mac OSX.](https://taku-o.github.io/myukkurivoice/)
    - [taku-o/myukkurivoice: 動画作成用ゆっくりボイス App for Mac OSX.](https://github.com/taku-o/myukkurivoice)


## MeCab

- [Releases · ikegami-yukino/mecab](https://github.com/ikegami-yukino/mecab/releases)
    - 野良ビルドの 64Bit 版 MeCab
    - UTF-8 でインストールする


## UniDic

- [「UniDic」国語研短単位自動解析用辞書](https://clrd.ninjal.ac.jp/unidic/)
    - [現代書き言葉UniDic cwj v3.1.1](https://clrd.ninjal.ac.jp/unidic_archive/cwj/3.1.1/unidic-cwj-3.1.1.zip)
    - [現代話し言葉UniDic csj v3.1.1](https://clrd.ninjal.ac.jp/unidic_archive/csj/3.1.1/unidic-csj-3.1.1.zip)
- [mecab-unidic-neologd/README.ja.md at master · neologd/mecab-unidic-neologd · GitHub](https://github.com/neologd/mecab-unidic-neologd/blob/master/README.ja.md)