# ゆっくりボイス AquesTalk MeCab UniDic 抑揚 アクセント

YMM ゆっくりムービーメーカーに実装されているような抑揚記号の自動付与を実現したい。

- [ゆっくりの誤読率を減らしたい・発音を自動付与したい | 饅頭遣いのおもちゃ箱](https://manjubox.net/ymm3/faq/editing/h201479121321539/)

## AquesTalk

- [AquesTalk 音声記号列仕様書 Version 1.8](https://www.a-quest.com/archive/manual/siyo_onseikigou.pdf)

## 実装

- [ゆっくりボイスをしゃべらせるためのPHPプログラム「YukkuriTalk」を作成してみました｜技術ブログ｜北海道札幌市・宮城県仙台市のVR・ゲーム・システム開発 インフィニットループ](https://www.infiniteloop.co.jp/tech-blog/2013/02/yukkuritalk/)
    - [ketaiorg/YukkuriTalk: ゆっくりが指定した文字をしゃべってくれるプログラムです](https://github.com/ketaiorg/YukkuriTalk)
    - mingw32・wine を使って Windows 版 DLL を利用している

## フリーソフト

- [ボイトレ先生とは](http://www.maplesoft.jp/voice/index.html)
    - [Download mecab-0.98.exe (MeCab)](https://sourceforge.net/projects/mecab/files/mecab-win32/0.98/mecab-0.98.exe/download)
        - 32Bit 版・Shift-JIS でインストールする
    - 「記号ファイル作成」で AquesTalk 向け音声記号のテキストファイルが出力できる

## MeCab

- [Releases · ikegami-yukino/mecab](https://github.com/ikegami-yukino/mecab/releases)
    - 野良ビルドの 64Bit 版 MeCab
    - UTF-8 でインストールする

## UniDic

- [「UniDic」国語研短単位自動解析用辞書](https://clrd.ninjal.ac.jp/unidic/)
    - [現代書き言葉UniDic cwj v3.1.1](https://clrd.ninjal.ac.jp/unidic_archive/cwj/3.1.1/unidic-cwj-3.1.1.zip)
    - [現代話し言葉UniDic csj v3.1.1](https://clrd.ninjal.ac.jp/unidic_archive/csj/3.1.1/unidic-csj-3.1.1.zip)
- [mecab-unidic-neologd/README.ja.md at master · neologd/mecab-unidic-neologd · GitHub](https://github.com/neologd/mecab-unidic-neologd/blob/master/README.ja.md)