# Google Play テストプログラムでインストール

*他の言語：[English](Install-via-the-Google-Play-Testing-Program) | [繁體中文](透過-Google-Play-測試計畫安裝) | [Português (Brasil)](Instalar-pelo-programa-de-testes-do-Google-Play) | [Español](Instalar-mediante-el-programa-de-pruebas-de-Google-Play) | [Deutsch](Über-das-Google-Play-Testprogramm-installieren) | [Français](Installer-via-le-programme-de-test-Google-Play) | [Italiano](Installare-tramite-il-programma-di-test-di-Google-Play) | [Türkçe](Google-Play-Test-Programı-Üzerinden-Yükleme) | [العربية](التثبيت-عبر-برنامج-اختبار-Google-Play) | [한국어](Google-Play-테스트-프로그램으로-설치) | [Русский](Установка-через-программу-тестирования-Google-Play) | [Tiếng Việt](Cài-đặt-qua-chương-trình-thử-nghiệm-Google-Play) | [Bahasa Indonesia](Instal-melalui-Program-Pengujian-Google-Play) | [ไทย](ติดตั้งผ่านโปรแกรมทดสอบของ-Google-Play)*

*🌐 [このガイドのウェブ版](https://screenonauto.lzn.idv.tw/docs/ja/join-the-beta-test/)*

Google Play のベータテスターリストから ScreenOnAuto をインストールします。**Android のバージョンを問わず、この方法をおすすめします。** Android 14 以上では、AAWireless ドングルがなければこの方法しかありません。

> [!NOTE]
> この方法でインストールされるのは、**正式版の ScreenOnAuto**（全機能）です。Google のベータテスターリストは配布のための手段にすぎず（Android Auto で正しく動作させるためでもあります）、体験版や未完成版では**ありません**。

## 仕組み

- 登録は **30 分ごとのラウンド**制で、各ラウンドの枠には限りがあります。登録ページにはカウントダウンがリアルタイムで表示されます。
- ラウンドの登録が締め切られると、Google Play のテスターリストが更新されます。その数分後から、枠を得た全員に **25 分間のインストール時間**が与えられます。
- **キャンセル待ちはありません**。ラウンドが満員なら、次のラウンドに登録してください。
- **メールは送信されません**。すべて登録ページ上で完結します。

## 参加方法

1. スマホで登録ページを開き、**スマホの Play ストアで使っている Google アカウントでログイン**します。アプリはそのアカウントにしか表示されません。

   🟢 **[登録ページを開く](https://screenonauto.lzn.idv.tw/join/?lang=ja)**
2. **このラウンドに登録する**をタップします。ページがインストール時間までカウントダウンするので、開いたままにしてください。インストール用のボタンは自動でそこに表示されます。
3. インストール時間になったら、**テスターになる**をタップして招待を承諾します。ページにダウンロードリンクが表示されるので、タップしていつもどおり **ScreenOnAuto** をインストールします。Play ストアにアプリが表示されない場合は、下の **Play ストアにアプリが表示されない場合**を参照してください。
4. **インストール後**、**Android Auto → ランチャーをカスタマイズ**を開き、ScreenOnAuto の項目が **2 つ**（全画面と Legacy）あることを確認します。3 つ目の項目「**メディアコントローラー**」は古いバージョンの Android Auto にだけ表示されます。新しいバージョンでは仕様として表示されないので、問題ありません。全項目の一覧と、2 つのうちどちらかがない場合の対処法は [Android Auto で確認](https://github.com/slzn/ScreenOnAuto-releases/blob/main/.github/README.ja.md#android-auto-で確認)を参照してください。
5. これで完了です。車でミラーリングを始める方法は **[使い方](使い方)** を参照してください。

### Play ストアにアプリが表示されない場合

1. Play ストアを閉じて、もう一度ダウンロードリンクをタップします。何度か試すと、たいていアプリが表示されます。
2. それでも表示されない場合、Play ストアへの反映に 5〜10 分かかることがあります。（インストール時間内に）数分待ってから、もう一度試してください。
3. それでも表示されない場合は、インストール時間の最後の 5 分間に、登録ページの **… まで延長**をタップすると、インストール時間をもう 1 ラウンド延ばせます。延長は毎ラウンドできます。

インストールできたら、上の手順 4 に進んでください。

## 知っておきたいこと

- **インストール時間を逃した場合**は、別のラウンドに登録し直すだけです。回数に制限はありません。
- **インストール時間が終わった後も**、インストール済みのアプリはそのまま使えます。
- **アップデート：** インストール時間が終わると、Play ストアからアップデートが配信されなくなります。アップデートするには、別のラウンドに登録し、インストール時間中にもう一度**テスターになる**をタップしてから、ダウンロードリンクを開きます。Play ストアのページに**インストール**ではなく**更新**と表示されます。
- **メールアドレス**は、あなたをそのラウンドのテスターリストに追加するためだけに使われ、そのラウンドのインストール時間が終わると削除されます。
- そのほかの質問への回答は、[登録ページ](https://screenonauto.lzn.idv.tw/join/?lang=ja)の FAQ にあります。

## 補足

- **Google Play からのインストールをおすすめします。** ほかにも、Android 13 以下なら KingInstaller でのサイドロード、AAWireless ドングルがあれば APK の直接インストールが使える場合があります（[README](https://github.com/slzn/ScreenOnAuto-releases/blob/main/.github/README.ja.md#インストール) を参照）。
- Play からインストールしたビルドとサイドロードした APK は**署名証明書が異なる**ため、同じ端末で互いにアップデートすることはできません。入手経路を切り替えるときは、先にインストール済みのものをアンインストールしてください。
