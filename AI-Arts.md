テキストから画像生成ができる AI サービスなどを列挙。無料で使えるヤツとか、個人のマシン内で実行できるようなヤツとか探してる。


## [Stability.Ai](https://stability.ai/) : [StableDiffusion](https://github.com/CompVis/stable-diffusion)

Stable Diffusion v1.4 面白そうなんだけどなかなか実際に手つけられなくてとりあえず読んだ有益そうな記事をリンクしています。

- [Stable Diffusion - a Hugging Face Space by stabilityai](https://huggingface.co/spaces/stabilityai/stable-diffusion) … 無料 Playground
    - [Stable Diffusion Public Release — Stability.Ai](https://stability.ai/blog/stable-diffusion-public-release)
    - [アーティストの権利侵害やポルノ生成などの問題も浮上する画像生成AI「Stable Diffusion」の仕組みとは？ - GIGAZINE](https://gigazine.net/news/20220831-stable-diffusion-process-performance/)
    - [23億枚もの画像で構成された画像生成AI「Stable Diffusion」のデータセットのうち1200万枚がどこから入手した画像かを調査した結果が公開される - GIGAZINE](https://gigazine.net/news/20220831-exploring-stable-diffusions/)
    - [高性能画像生成AI「Stable Diffusion」無料リリース。「kawaii」までも理解し創造する画像生成AI - AUTOMATON](https://automaton-media.com/articles/newsjp/20220824-216074/)
    - [キーワードに沿ってまるで人間が描いたような絵や写真を生み出すAI「Stable Diffusion」が一般公開されたので使ってみた - GIGAZINE](https://gigazine.net/news/20220823-stable-diffusion-public-release/)
    - [やばすぎるAI画像生成サービス「Stable Diffusion」始まる。 【簡単解説 & 応用 & Prompt付生成事例集】｜やまかず｜note](https://note.com/yamkaz/n/n9fd522bb012e)
- [DreamStudio](https://beta.dreamstudio.ai/dream) … ユーザ登録で無料版アリ
    - [DreamStudio(stable diffusion)で遊んでみた：(Text To Image)｜KIYO｜note](https://note.com/kiyo_ai_note/n/n91092059aa95)
    - [MidjourneyやDreamStudioなどの画像生成AIで思い通りの画像を出すヒント｜shi3z｜note](https://note.com/shi3zblog/n/nc9a0d759abf7)
- [Diffuse The Rest - a Hugging Face Space by huggingface](https://huggingface.co/spaces/huggingface/diffuse-the-rest) … img2img Playground
    - [お絵かきと文字列で写真やイラストを自動生成してくれる「Stable Diffusion」の「img2img」モードを試してみる - GIGAZINE](https://gigazine.net/news/20220829-diffuse-the-rest/)
    - [methexis-inc/img2prompt – Run with an API on Replicate](https://replicate.com/methexis-inc/img2prompt)
        - [pharmapsychotic/clip-interrogator](https://github.com/pharmapsychotic/clip-interrogator)
- [ブラウザから今すぐ試せるStable Diffusionを用いた自動GIF生成モデルが登場 - GIGAZINE](https://gigazine.net/news/20220901-stable-diffusion-animation/)
- [画像生成AI「Stable Diffusion」をスマホでサクッと使える「AIピカソ」の使い方まとめ、「img2img」にも対応 - GIGAZINE](https://gigazine.net/news/20220901-ai-picasso-stable-diffusion/)
- [AIが画像を生成してくれる、りんな「キラキラやフワフワも理解する」日本語向けAI画像生成モデル「Japanese Stable Diffusion」を試してみた - ロボスタ](https://robotstart.info/2022/09/09/rinna-japanese-stable-diffusion.html)
- [簡単なスケッチとその説明を入れるだけで画像生成AI「Stable Diffusion」が画像を作ってくれる「Draw Anything」 - GIGAZINE](https://gigazine.net/news/20220906-draw-anything/)
- [StableDiffusion、早速アニメ化に対応｜shi3z｜note](https://note.com/shi3zblog/n/n1d3698dcb8b9)

### Stable Diffusion 環境構築

- Google Colaboratory
    - [画像生成AI「Stable Diffusion」をGoogle ColaboratoryでWebアプリ的に簡単に動かすノートブックを作りました - karaage. からあげ](https://karaage.hatenadiary.jp/entry/2022/08/29/073000)
        - [karaage0703/stable-diffusion-colab-tools: Stable diffusion very easy and useful tools on Google Colaboratory(Google Colab)](https://github.com/karaage0703/stable-diffusion-colab-tools)
    - [Stable Diffusionのimg2imgをGoogle Colabでやってみる | cedro-blog](http://cedro3.com/ai/image2image/)
        - [others2/Stable_Diffusion2.ipynb at main · cedro3/others2](https://github.com/cedro3/others2/blob/main/Stable_Diffusion2.ipynb)
    - [stable-diffusion-seeds.ipynb - Colaboratory](https://colab.research.google.com/github/pcuenca/diffusers-examples/blob/main/notebooks/stable-diffusion-seeds.ipynb)
    - [【AI画像生成+ラフ清書】Stable Diffusionの使い方 | しぐにゃもブログ](https://signyamo.blog/stable-diffusion/)
    - [画像生成AI「Stable Diffusion」をGoogle Colaboratoryで動かして画像の保存先をGoogleドライブにする方法 - GIGAZINE](https://gigazine.net/news/20220827-stable-diffusion-google-drive-mount/)
    - [画像生成AI「Stable Diffusion」を低スペックPCでも無料かつ待ち時間なしで使う方法まとめ - GIGAZINE](https://gigazine.net/news/20220824-stable-diffusion-google-colaboratory/)
    - [画像生成AI「Stable Diffusion」をGoogle Colabで動かしたメモ - ただいま村](https://ima.hatenablog.jp/entry/2022/08/24/234500)
    - [Get Started With Stable Diffusion in Google Colab for AI Generated Art](https://bytexd.com/get-started-with-stable-diffusion-google-colab-for-ai-generated-art/)
    - [Stable Diffusionのサンプルコード(text2img/img2img)をGoogle Colabで動かす方法](https://zenn.dev/karaage0703/articles/22ee47b71fab9c)
    - [Stable Diffusion AIでテキストから画像を生成する Python - TeDokology](https://www.12-technology.com/2022/08/stable-diffusion-aipython.html)
    - [Stable Diffusionによる画像生成をGoogle Colaboratoryで実行する - Qiita](https://qiita.com/masaka_programming/items/65e3e05e7d4ab38f8a64)
    - [Google Colab で はじめる Stable Diffusion v1.4｜npaka｜note](https://note.com/npaka/n/ndd549d2ce556)
- Local
    - [Stable DiffusionをVSCode + Jupyter Notebookで動かす](https://zenn.dev/thetalemon/articles/ecd01b2f9552e6)
    - [hlky/stable-diffusion-webui: Stable Diffusion web UI](https://github.com/hlky/stable-diffusion-webui)
    - [cmdr2/stable-diffusion-ui: A simple way to install and use Stable Diffusion on your own computer. Provides a browser UI for generating images from text prompts and images. Just enter your text prompt, and see the generated image.](https://github.com/cmdr2/stable-diffusion-ui)
    - [【簡単】ローカル環境でStable Diffusionを実行する方法 | ジコログ](https://self-development.info/%E3%80%90%E7%B0%A1%E5%8D%98%E3%80%91%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E7%92%B0%E5%A2%83%E3%81%A7stable-diffusion%E3%81%A7%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/)
    - [話題のStable Diffusionがオープンソース化されたのでローカルで動かしてみる](https://zenn.dev/koyoarai_/articles/02f3ed864c6127bb2049)
    - [midjourneyより高性能だけど入口の敷居が高すぎるStable Diffusionについて、かわなえさんによる導入方法解説まとめ＋他の人の補足など - Togetter](https://togetter.com/li/1934571)
        - [かわなえ@イラストさんはTwitterを使っています: 「Stable Diffusionが一般公開されて自分のPCで動かせるようになったので、全く知識がないけど環境を構築してみました。ちょっと忘れないように簡単にまとめてみる。(1)」 / Twitter](https://twitter.com/kawai_nae/status/1561843126842851328)
    - [Stable Diffusionをローカルマシンで実行する(VSCodeとDevcontainerを使用)](https://zenn.dev/hayatok/articles/6141a9a46e4f48)
    - [--K-DIFFUSION RETARD GUIDE (GUI)--](https://rentry.org/kretard)
    - [Step 1: Download the NEW 1.4 model from https://drive.yerf.org/wl/?id=EBfTrmcCCUAGaQBXVIj5lJmEhjo...](https://rentry.org/retardsguide)
- Local : Docker
    - **[Stable Diffusion web UI (AUTOMATIC1111) の使い方｜npaka｜note](https://note.com/npaka/n/nc8b0e9a91d97)**
    - [AbdBarho/stable-diffusion-webui-docker: Easy Docker setup for Stable Diffusion with user-friendly UI](https://github.com/AbdBarho/stable-diffusion-webui-docker)
    - [basujindal/stable-diffusion](https://github.com/basujindal/stable-diffusion)
    - [話題のStable DiffusionをDockerImageにしました - Qiita](https://qiita.com/skta/items/092f31eb60215b806e9c)
        - [skta3569/docker-sd: Stable Diffusionを動かすDockerImage](https://github.com/skta3569/docker-sd)
    - [Stable DiffusionをDockerで動かす](https://zenn.dev/choshicure/scraps/14bca2492bf49f)
- Local : float16 Version
    - [basujindal/stable-diffusion](https://github.com/basujindal/stable-diffusion)
- Local : CPU Version
    - [bes-dev/stable_diffusion.openvino](https://github.com/bes-dev/stable_diffusion.openvino)
        - [Intel製CPUでも画像生成AI「Stable Diffusion」を動かせる「stable_diffusion.openvino」が登場、誰でもダウンロード可能に - GIGAZINE](https://gigazine.net/news/20220831-stable-diffusion-openvino/)
        - [Stable DiffusionをローカルのGPU無しのWindows PC(Intel CPU)で動かす方法](https://zenn.dev/karaage0703/articles/4901bf68536907)
- Local : GUI
    - **[NMKD Stable Diffusion GUIの使い方 | しぐにゃもブログ](https://signyamo.blog/stable-diffusion-gui/)**
    - [画像生成AI「Stable Diffusion」を4GBのGPUでも動作OK＆自分の絵柄を学習させるなどいろいろな機能を簡単にGoogle ColaboやWindowsで動かせる決定版「Stable Diffusion web UI(AUTOMATIC1111版)」インストール方法まとめ - GIGAZINE](https://gigazine.net/news/20220907-automatic1111-stable-diffusion-webui/)
    - [CPUだけで画像生成AI「Stable Diffusion」を動かせる環境をWindowsへ簡単にインストールできる「Stable Diffusion UI」を使ってみた - GIGAZINE](https://gigazine.net/news/20220905-stable-diffusion-ui/)
    - [画像生成AI「Stable Diffusion」の実行環境を無料でWindows上に構築できる「Stable Diffusion web UI」の導入方法まとめ - GIGAZINE](https://gigazine.net/news/20220904-stable-diffusion-webui/)
    - [無料で画像生成AI「Stable Diffusion」をWindowsに初心者でも簡単にインストールして使える＆img2imgにも対応した「Artroom Stable Diffusion」使い方まとめ - GIGAZINE](https://gigazine.net/news/20220902-artroom-stable-diffusion/)
    - [無料で画像生成AI「Stable Diffusion」をWindowsに簡単インストールできる「NMKD Stable Diffusion GUI」の使い方まとめ、呪文の設定や画像生成のコツがすぐわかる - GIGAZINE](https://gigazine.net/news/20220902-nmkd-stable-diffusion-gui-usage/)
    - [画像生成AI「Stable Diffusion」をWindows環境にボタン1つでインストール可能＆GUIで操作できる「NMKD Stable Diffusion GUI」がついに登場 - GIGAZINE](https://gigazine.net/news/20220831-stable-diffusion-windows-gui/)
    - [superbigfoot/stablediffusionGUI](https://github.com/superbigfoot/stablediffusionGUI)
    - [--ULTIMATE GUI RETARD GUIDE--](https://rentry.org/GUItard)
    - [Stable Diffusion GRisk GUI 0.1 by GRisk](https://grisk.itch.io/stable-diffusion-gui)
- Local : M1 Mac
    - [好みの画像を生成できるAI「Stable Diffusion」をmacOS環境で超簡単に実行できる「Diffusion Bee」が登場したので使ってみた - GIGAZINE](https://gigazine.net/news/20220912-stable-diffusion-macos/)
    - [画像生成AI「Stable Diffusion」をM1搭載Macのローカル上で実行する方法 - GIGAZINE](https://gigazine.net/news/20220902-run-stable-diffusion-m1-macs-gpu/)
    - [M1 MacBook Proで Stable Diffusion を実行して KAWAII を生成しよう！](https://zenn.dev/ch3cooh/scraps/3b88e700a8077d)
    - [例のコードじゃMacbook(M1 pro) + stable diffusion の環境構築ができなかったので、修正点メモ](https://zenn.dev/hellohazime/articles/543fcaf862008b)
    - [stable diffusionをM1 Macで動かしてみる](https://zenn.dev/yuichkun/scraps/90f07177ced70f)
    - [M1 MacBook ProでStable Diffusionを動かすまでのメモ](https://zenn.dev/ktakayama/articles/6c627e0956f32c)
- [Stable Diffusionのインストール手順書(GCP版)](https://zenn.dev/tfutada/articles/717b60a6e7961a)

### Stable Diffusion 検証・発展

- [sd-concepts-library/yukkuri · Hugging Face](https://huggingface.co/sd-concepts-library/yukkuri)
- [Stable Diffusion メモ(3): 絵の描けない人が顔ガチャを敢行する - jt_noSke's diary](https://jtnoske.hateblo.jp/entry/2022/08/30/215845)
- [Stable Diffusion AIで指定範囲をテキストで指示して画像修復 inpainting - TeDokology](https://www.12-technology.com/2022/08/stable-diffusion-ai-inpainting.html?m=1)
- [「この画像っぽい○○を生成」を画像生成AI「Stable Diffusion」で実現する技術が登場 - GIGAZINE](https://gigazine.net/news/20220830-stable-diffusion-textual-inversion/)
    - [rinongal/textual_inversion](https://github.com/rinongal/textual_inversion)
    - [An Image is Worth One Word: Personalizing Text-to-Image Generation using Textual Inversion](https://textual-inversion.github.io/)
- [文章から画像を生成するAI「Stable Diffusion」をPhotoshopで動かすプラグイン「alpaca」が登場 - GIGAZINE](https://gigazine.net/news/20220830-stable-diffusion-photoshop-alpaca/)
- [Memeplex.app](https://memeplex.app/)
- [Stable Diffusionをいらすとやでファインチューニングする - ほげほげ](https://birdmanikioishota.blog.fc2.com/blog-entry-8.html)
    - [DreamBooth](https://dreambooth.github.io/)
- [ImageMart | material texture for free](https://imagemart.net/)
    - [画像生成AIで無料の画像素材サイトを作ってみた【Stable Diffusion】 - ニートの言葉](https://blog.takuya-andou.com/entry/imagemart1)
- Prompt
    - [Lexica](https://lexica.art/)
    - [Prompt 呪文詠唱 完全入門 ~ Midjourney , StableDiffusion ~](https://zenn.dev/silverbirder/scraps/7fa03e90779cdd)
    - [Stable Diffusion のプロンプトで意味の足し算・引き算をする](https://zenn.dev/td2sk/articles/eb772103a3a8ff)
- Kawaii
    - [StableDiffusionでのkawaii生成のための指針｜chili｜note](https://note.com/diff_momot/n/n527e73dc73b6)
    - [Stable Diffusionでkawaiiを出力しようと奮闘したまとめ](https://zenn.dev/kuluna/articles/1c005c9b7475ec)
- img2img
    - [Stable Diffusion の img2img で seed を固定した場合、同じ絵が生成されるのか試してみた #stablediffusion - 酢ろぐ！](https://blog.ch3cooh.jp/entry/2022/09/01/074137)
    - [Stable Diffusion AIでテキストと画像から新たな画像を生成する img2img - TeDokology](https://www.12-technology.com/2022/08/stable-diffusion-ai-img2img.html)
    - [Stable Diffusionのimg2imgで好みの絵を作成するまでの過程](https://zenn.dev/mosku/articles/78a457bf12d925)
    - [Stable Diffusion メモ(2): 絵の描けない人がimg2imgでいろいろやる - jt_noSke's diary](https://jtnoske.hateblo.jp/entry/2022/08/28/180000)
- [Stable Diffusion with 🧨 Diffusers](https://huggingface.co/blog/stable_diffusion)
- [Stable Diffusion メモ: キャンバスの縦横比は構図にどれくらい影響するか - jt_noSke's diary](https://jtnoske.hateblo.jp/entry/2022/08/27/143640?utm_source=pocket_mylist)
- [hacky stablediffusion code for generating videos](https://gist.github.com/karpathy/00103b0037c5aaea32fe1da1af553355) … 動画生成
- [NishinoさんはTwitterを使っています: 「【Stable DiffusionをLINEで遊べるbotをリリースしました！☀️】 LINEに文章を送ると爆速でAIが画像生成してくれます！！ 日本語対応もしてるので、気軽に今話題のAIがLINEで試せます！ ぜひお登録して拡散してください〜〜！！ 友だち追加はこちらから👉https://t.co/OrB4KVilwm #StableDiffusion https://t.co/1em0cDzPfn」 / Twitter](https://mobile.twitter.com/nishino_0719/status/1563739424617549824)
    - [LINE Add Friend](https://line.me/R/ti/p/@877ieiqs)

### Unstable Diffusion

- [画像生成AI「Stable Diffusion」の18禁セーフティフィルターを解除する方法 - GIGAZINE](https://gigazine.net/news/20220903-stable-diffusion-safety-filter/)
- [HなStable Diffusion](https://anond.hatelabo.jp/20220823205005)
- [AIにえっちな絵を描いて欲しい→謎のお兄さんの画像に差し替えられてしまう→Twitter民がソースを確認し解明 - Togetter](https://togetter.com/li/1935019)
- [NSFWフィルターを回避して肌色成分多めの画像をStable Diffusionで作成するColab](https://zenn.dev/hellohazime/articles/8ae3e6ccd698d3)
    - [StableDiffusionColaboratory_NoForbiddenStrings/Stable_Diffusion_with_🧨_diffusers_のコピー.ipynb at main · sysopjp/StableDiffusionColaboratory_NoForbiddenStrings](https://github.com/sysopjp/StableDiffusionColaboratory_NoForbiddenStrings/blob/main/Stable_Diffusion_with_%F0%9F%A7%A8_diffusers_%E3%81%AE%E3%82%B3%E3%83%94%E3%83%BC.ipynb)


---


## Craiyon = DALL-E mini

- [Craiyon, formerly DALL-E mini](https://www.craiyon.com/) … 無料 Playground
- [DALL·E mini by craiyon.com on Hugging Face](https://huggingface.co/spaces/dalle-mini/dalle-mini) … 無料 Playground


## ERNIE-ViLG

- [中国製画像生成AI「ERNIE-ViLG」でブラウザからイラストを簡単に作れる「GUI Tool ERNIE-ViLG version」をGoogle Colabにインストールして動かす方法まとめ - GIGAZINE](https://gigazine.net/news/20220906-ernie-vilg-on-google-colab/)
- [中国産の画像AI「ERNIE-ViLG」が“二次元キャラ”に強いと話題　新しいデモページ公開 - ITmedia NEWS](https://www.itmedia.co.jp/news/articles/2209/01/news140.html)

---


## Others

- [tsukumijima/Real-ESRGAN-GUI: Lovely Real-ESRGAN GUI Wrapper](https://github.com/tsukumijima/Real-ESRGAN-GUI)
- [Midjourney](https://www.midjourney.com/home/) … 無料版アリ。Discord 上で生成する
- LatentDiffusion … StableDiffusion のベースとなったモノらしい・ローカルで動かせそう
    - [Latent Diffusion AIでテキストから画像を生成する - TeDokology](https://www.12-technology.com/2022/04/latent-diffusion-ai.html)
    - [LatentDiffusion_demo.ipynb - Colaboratory](https://colab.research.google.com/github/kaz12tech/ai_demos/blob/master/LatentDiffusion_demo.ipynb)
    - [ai_demos/LatentDiffusion_demo.ipynb at main · kaz12tech/ai_demos](https://github.com/kaz12tech/ai_demos/blob/main/LatentDiffusion_demo.ipynb)
    - [styler00dollar/Colab-latent-diffusion: High-Resolution Image Synthesis with Latent Diffusion Models](https://github.com/styler00dollar/Colab-latent-diffusion)
    - [テキストからの画像生成をローカルで動かしてみる - Qiita](https://qiita.com/RyoWakabayashi/items/9d9d4759353f206814c4)
- DiscoDiffusion
    - [お絵描きAIのDiscoDiffusionをWindowsローカルPCで実行させてみる – soy-software](https://soysoftware.sakura.ne.jp/archives/3499)
    - [MohamadZeina/Disco_Diffusion_Local: Getting the latest versions of Disco Diffusion to work locally, instead of colab. Including how I run this on Windows, despite some Linux only dependencies ;)](https://github.com/MohamadZeina/Disco_Diffusion_Local)
- [DALL·E 2](https://openai.com/dall-e-2/) … OpenAI が開発。招待制・有料
    - [DALL·E: Introducing Outpainting](https://openai.com/blog/dall-e-introducing-outpainting/) … 与えた画像の「範囲外の絵」を描けるようになったみたい
        - [画像生成AI「DALL・E 2」で絵柄はそのままに背景や続きを追加する新機能「アウトペインティング」が登場 - GIGAZINE](https://gigazine.net/news/20220901-dall-e-introducing-outpainting/)
    - [DALL·E 2が公開利用可能になったので早速使ってみた - Qiita](https://qiita.com/leolui2013/items/fb53a6d52dc38ab2c565)
    - DALL-E In Pytorch … Python 実装 アリ
        - [lucidrains/DALLE2-pytorch: Implementation of DALL-E 2, OpenAI's updated text-to-image synthesis neural network, in Pytorch](https://github.com/lucidrains/DALLE2-pytorch)
        - [DALL-E in Pytorch の使い方｜npaka｜note](https://note.com/npaka/n/n6ee9b102db4b)
    - [文字列から画像を生成するAI「DALL・E 2」でイメージ通りの画像を生成するまで試行錯誤してみた記録 - GIGAZINE](https://gigazine.net/news/20220825-try-to-generate-image-by-dall-e/)
- [Text To Image - AI Image Generator API | DeepAI](https://deepai.org/machine-learning-model/text2img) … API コールで実装可能
- [VQGAN+CLIP.ipynb - Colaboratory](https://colab.research.google.com/drive/1lx9AGsrh7MlyJhK9UrNTK8pYpARnx457?usp=sharing) … Colab で実行可能
- [Deep Dream Generator](https://deepdreamgenerator.com/)
- [AI Generated Art Prints – NightCafe Creator](https://nightcafe.studio/)
- [starryai | AI Art Generator App | Create NFT Art in Minutes](https://www.starryai.com/)
- [WOMBO Dream - AI Powered Artwork Tool](https://www.wombo.art/)
- [Imagen: Text-to-Image Diffusion Models](https://imagen.research.google/) … Google が開発。非公開


## 画像加工・フィルタ系

- [Photo Editor: Fotor – Free Online Photo Editing & Image Editor](https://www.fotor.com/)
- [Hotpot.ai - Hotpot.ai](https://hotpot.ai/)


## Prompt・呪文

- [MidjourneyやStable Diffusionなどのお絵描きAIで呪文(単語, Prompt)を決めるためのコツや便利なサービス【AI】 - (:3 kanのメモ帳](https://kan-kikuchi.hatenablog.com/entry/Midjourney_Prompt)
- [画像生成AI用Promptジェネレーター – サメジ部長ですけど](https://samezi-but.com/toaru-ai-no-prompt-generater-for-midjourney/)
- [AI で画像生成を生成 (フリースタイル) ジェネレーター](https://ai-copywriter.jp/free/136)
    - [「画像AIに絵を描いてもらうためのテキストを作るAI」が公開　どのような文章を入力したらいいのか分からないとの声を受け開発（1/2 ページ） - ねとらぼ](https://nlab.itmedia.co.jp/nl/articles/2208/25/news126.html)
- [魔術として理解するお絵描きAI講座｜深津 貴之 (fladdict)｜note](https://note.com/fladdict/n/n0f0be20e3e23)


## 比較

- [画像作成AIの中で一番芸術的なのは｢誰｣？ | ギズモード・ジャパン](https://www.gizmodo.jp/2022/08/most-artistic-ai.html)
- [altryne/awesome-ai-art-image-synthesis: A list of awesome tools, ideas, prompt engineering tools, colabs, models, and helpers for the prompt designer playing with aiArt and image synthesis. Covers Dalle2, MidJourney, StableDiffusion, and open source tools.](https://github.com/altryne/awesome-ai-art-image-synthesis) … 同様のまとめ