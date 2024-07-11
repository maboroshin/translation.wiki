使われやすい ```Linux``` デスクトップの根幹機能や、基本的なアプリを中心に、```Linux 用のアプリの翻訳```がこなれているといいでしょう。自分が翻訳したアプリがLinuxにも対応しているようだが、どうなっているかな？そんな時、しかし、がっつりとはLinuxを使っていないのでインストールせずライブ環境で起動しましょう。（作成日: 2023年7月、ここへの短縮URL: ```https://x.gd/linuxx```）

またLinux のアプリをインストールしたり最新状態にアップデートの方法を解説します。アプリを起動していると翻訳が不完全なものがありますね！ [maboroshin/translation](../) のほうに、GitHubなどより一般的に使われるサービスでの翻訳について解説してあります。ここではKDEの翻訳について記載します。

標準でインストール済みのアプリ一覧に関する記事です。オープンソースでマルチプラットフォームのアプリを選ぶと、一度の翻訳で大勢の役に立ちやすいでしょう。
* [A Complete Guide To Default **Ubuntu** Apps And Their Purposes](https://www.ubuntubuzz.com/2021/05/a-complete-guide-to-default-ubuntu-apps-and-their-purposes.html), 2021
* [A Complete Guide To **Kubuntu** Default Apps And Their Purposes](https://www.ubuntubuzz.com/2023/01/a-complete-guide-to-kubuntu-default-apps-and-their-purposes.html), 2023

## OS の ISO を入手し準備
ISO を入手し、ライブ環境でインストールなしで起動します。

* [Kubuntu](https://kubuntu.org/) よりWindows感があります。KDE Plasmaのデスクトップ。ライブでの起動直後では日本語入力ができない。
* [Ubuntu Japanese](https://www.ubuntulinux.jp/) 毎4/10月以降に更新のため、これをベースのKubuntuもそう。少し遅れて出る日本語版リミックスが良い。
* [Linux Mint](https://linuxmint.com/) は、ISOイメージマウントデバイスから起動できなかったので、とりあえず上記を使う。種類はメモリ使用が少ないMATEとXfce、倍のCinnamon。

上記サイトからISOをダウンロードします。より速いサーバーがあるので色んなところからダウンロードし、遅いのをキャンセルします。
1. [Ventoy](https://github.com/ventoy/Ventoy) は、USBメモリに入れた複数ISOのどれかをマウントできます。Ventoyが楽です。ISOファイルをコピーするだけです。2020年に登場。
2. 私はISOを選択するだけでマウントできるUSBの外付けSSDのIODDを使います。Ventoyより以前から存在していましたが、USBメモリより高額です。パスワードのボタンを押さないと読み込めないようにできるので、Ventoyよりセキュリティは安全かつ読み込みに手間がかかります。
3. [Rufus](https://rufus.ie/ja/) は、USBドライブからISOを起動できるようにする。ひとつのUSBメモリに1個のISOしか入らない。今ではVentoyが楽です。
4. DVDにISOを焼いてから読み込む。最近のUbuntuでは読み込み時間がかかりすぎて、ライブ起動自体ができないかも。

### これらOSの関係性

デスクトップ環境
* KDE: Linuxのデスクトップ環境としてのオープンソースの計画。1998年リリース。開発に使うツールキットはQt。デスクトップのKDE PlasmaやKDE Geirとしてアプリがある。Kubuntuのデスクトップ環境。
* GNOME: KDEとは別のデスクトップの開発で、1999年にリリース。ツールキットにもオープンソースを選び、GTK (GIMP ToolKit) を採用した。GTK+ へと書き直され発展したが、さらに後に正式名称を GTK に決定した。Ubuntuやその派生のLinux Mintのデスクトップ環境。

Windows 70%（↓）/ OS X 20% (↑) / Chrome OS 4% (↑) / Linux 3% (↑) (出典3)

OS
* Ubuntu: 大本のLinuxのひとつ Debian から派生。2005年ごろにはCDからライブ環境で起動できるよう、Debianを改変した。
* CentOS: 2024年で終了する。商用の Red Hat Enterprise Linux (RHEL) から派生し、無料だった。

ウェブサーバーの使用率としてはLinuxが多く、2012年は Debian 29% /CentOS 29% /Ubuntu 18% /Red Hat 12.7%/ Fedora 5.2% で以上の4強だったのが、2023年には Ubuntu 32%/ Debian 17% /CentOS 8% ほかは1%未満になっている(出典4)。CentOS は今後さらに減るのだろう。

参考文献:
1. [第8回】デスクトップ環境ってなんだろう？](https://pc.watch.impress.co.jp/docs/column/ubuntu/1430476.html) (PC Watch [Ubuntu日和](https://pc.watch.impress.co.jp/docs/column/ubuntu/index2022.html)、2022年8月6日)
2. [【第1回】Ubuntuのススメ](https://pc.watch.impress.co.jp/docs/column/ubuntu/1403270.html) (PC Watch Ubuntu日和、2022年4月23日)
3. [LinuxのデスクトップOSシェアが3％に到達](https://gigazine.net/news/20230712-linux-desktop-market-share-3percent/) (Gigazine、2023年7月13日)
4. [Historical yearly trends in the usage statistics of Linux subcategories for websites](https://w3techs.com/technologies/history_details/os-linux/all/y) (W3Techs)

### OSをライブで起動

1. パソコンの起動直後にキーを連打し、起動メニューを表示。```F12```キーなど、そのパソコン特有の呼び出しキーがあります。メニューから選択できる種類のバイオスもあるかと。バイオスを呼ぶには典型的には```F2```キー。
2. 起動メニューを呼びだす。ISOイメージのデバイスを選び起動する。起動メニュー内に、Ubuntuまたはデバイスの型番など表示されているので選択する。デバイスが認識されていれば既に表示されています。なければ逆に接続がおかしいとか、イメージの作成に失敗しているとか。（私のパソコンでは、この画面で```ESC```キーを押すとそのままWindows起動、```Alt```+```Ctrl```+```Dell``` で再起動します。私の場合は初回起動時は、ISOを選択してマウントして認識させるために再起動したい）
3. 次に ```Try Ubuntu``` / ```Install Ubuntu``` を選択する画面になるので Try... を選択。Kubuntu では、```Try or Install Kubuntu``` です。Try or Installを選ぶと、起動画面でTryでライブ起動か、インストールかを選ぶことになります。ライブ起動と決まっていて、UbuntuならTry Ubuntuが早いということです。選択すると読み込みが始まり、途中で```Enter```キーの入力など求められるかもしれません。
4. ようこそ (Welcome) が開きます。OS感のあるグラフィックの画面です。まだ英語表記で、選択ボックスが「English」となっていれば、一番下の「日本語」を選択します（```End```キーが早い）。「Ubuntuを試す / Kubuntuを試す」を選ぶと起動します。

### OSを設定
一般に、画面が明るいので調整します。ノートパソコンではFnキーとの組み合わせで調整できます。Kubumtuではタスクバー右下の下マークから「バッテリと輝度」です。

* 有線でネットに接続されていなければ、Wifiをつなぎましょう。タスクバーの音量マークのあたりをクリック。目的のWifiが見つかったら、パスワードを入力して接続を押すとつながるかと。一般的ではないとか古いパソコンでは、Wifiデバイスを認識させる難しい手順が必要かもしれません。対応ドライバーが増えていないか、とりあえず最新のOSを使ってみるといいかも。
* FireFoxでネットを見てみます。ネットにつながっていれば準備完了です。[TWP addon](https://addons.mozilla.org/ja/firefox/addon/traduzir-paginas-web/)で検索し、ページ翻訳用のこの拡張機能は入れておきたい。広告を消すには[uBlock Origin](https://ublockorigin.com/jp)

Kubuntuでは、ロック画面に10-15分で移行するので変更します。左下の「スタートメニュー」→「KDEシステム設定」→左サイドの「電源管理」→「セッションをサスペンド」をオフにする。ACアダプタ、バッテリーなどそれぞれの条件もあります。

自分の環境ですが、WiFiカードのAX210を認識するには、Ubuntu 23.10ではVentoyで起動する際に電源を入れた初回時のみ可能です。再起動すると認識しない。Kubuntuでは認識しない。
<!--端末で以下を実行は再起動が必要なのでできないかも
```
sudo mv /usr/lib/firmware/iwlwifi-ty-a0-gf-a0.pnvm.zst /usr/lib/firmware/iwlwifi-ty-a0-gf-a0.bak
```
-->

#### 日本語入力
Ubuntuでは、タスクバーの ja の表示をクリックし、日本語 (Mozc)を選んでから、入力モードのひらがなを選ぶ。日本語切り替えのキーを押すとアルファベット入力と、日本語入力が切り替わります。Kubutuではインストールが必要なので、このような手軽さはない。

### Kubuntu のロック画面解除

Kubuntuの初期設定では、しばらく目を離しているとサスペンドになり画面がロックされ Live session user としてパスワードを求められます。その解除方法。自分の環境では、復帰してからアプリを起動できなかったり、固まることが多いので、最初にサスペンドをオフにすべき。Ubuntuでは固まらない。

1. ```Alt```+```Ctrl```+```F3``` でコマンド入力に切り替える。
2. ```kubuntu login:``` に対し ```kubuntu``` と入力し決定（```Enter```キー）。
3. ```Password:``` に対し入力なしで決定。
4. ```kubuntu@kubuntu:~$``` に対し ```passwd``` と入力し決定。
5. ```Current password``` は入力なしで決定。（現在のパスワードなし）
6. ```New password``` に対し、6文字以上でパスワードを作り入力。確認用 (Retype new password) に同じものを再入力する。
7. ```password updated successfully``` で成功（パスワードは正常に更新されました）。```You must choose a longer password.```はもっと長いパスワードにせよ。
8. ```Alt```+```Ctrl```+```F1``` でログイン画面に戻る。

* 参照元: u/Stone_Bucket. [Ubuntu Studio 22.10 "Live session user" password?](https://www.reddit.com/r/Ubuntu/comments/zwjxwk/comment/ji5u432/) (reddit, 2023-04-29)

## KDE の日本語翻訳

KDEアプリの[翻訳について（KDEユーザ会）](https://jp.kde.org/community/getinvolved/translation/)、ここにリンクのある [Summit](https://websvn.kde.org/trunk/l10n-support/ja/summit/messages/) からファイルを入手する。PoEditorなどを使って翻訳し、メールで送信。

* **KDEアプリ一覧**と翻訳された比率: [Apps » stable-kf5 » Japanese](https://l10n.kde.org/stats/gui/stable-kf5/team/ja/)(KDE Localization) 300個以上のアプリ、15万の文字列（優先順位が必要）

* **署名**は```.po```ファイルの先頭に```# name <mail@address>, 2023```などと記載。これはライセンス上の方針として定まっているので必須だと思うが。```NAME OF TRANSLATORS```などにも自分の名前を記入。[Licensing Policy](https://community.kde.org/Policies/Licensing_Policy)(KDE Community Wiki)
* **翻訳の解説**があり、多くの場合に適用しているが、サイトからは解説を消した様子。[KDEの翻訳についてメモ 2](https://qiita.com/Lemon73/items/ad93e1ab5bad0cd1b44a) に古い情報だと書いてあるが、実際にアプリを見てみると割とそうなってます。[Re: 対訳表 2023年 5月 17日 (水) 06:17](https://mail.kde.org/pipermail/kde-jp/2023-May/001485.html) 文字列整形に適用しているとのこと。
* * [ja/README 基本解説](https://websvn.kde.org/trunk/l10n-support/ja/README?revision=1485927&view=markup)
* * [ja/bad-patterns.txt ガイドライン型](https://websvn.kde.org/trunk/l10n-support/ja/bad-patterns.txt?revision=900731&view=markup)。
* * [glossary/gloss.html 対訳表・用語集](https://websvn.kde.org/trunk/l10n-support/ja/glossary/gloss.html?view=markup) : downloadのクリックで表示

## GNOME の日本語翻訳

**GNOME**はUbuntuのベース。

* [gnome.org 日本語 翻訳チーム](https://l10n.gnome.org/teams/ja/) (l10n.gnome.org)
* * [GNOME 日本語翻訳チーム参加者ガイド](http://www.gnome.gr.jp/l10n/gnomeja-guide/gnomeja-guide.html) : まだやっていないので不明。手順が多そうで、参入障壁が高そう。

参考文献:
1. [デスクトップ環境の2018-2019年](https://gihyo.jp/admin/serial/01/ubuntu-recipe/0552?page=1) (gihyo.jp、2019)

## Ubuntu / Linux Mint の日本語翻訳

Launchpad にアカウントが必要。このサイトの翻訳ツールの使い方: [TranslateOnLaunchpad](https://wiki.ubuntulinux.jp/UbuntuTips/Participate/TranslateOnLaunchpad)

**Ubuntu**

* [Ubuntu Japanese (ja)](https://translations.launchpad.net/ubuntu) (launchpad) 558個のアプリ、35万の文字列
* * [Ubuntu Japanese Translator](https://wiki.ubuntulinux.jp/Translation) (Ubuntu Japanese Team Wiki) 審査を受けて参加？
* * [TranslationGuide](https://wiki.ubuntulinux.jp/Develop/TranslationGuide) (Ubuntu Japanese Team Wiki)
* * [TranslationGuide/Styles](https://wiki.ubuntulinux.jp/Develop/TranslationGuide/Styles) (Ubuntu Japanese Team Wiki)
* * [Translations](https://wiki.ubuntu.com/Translations) (ubuntu wiki)
* * [師範……アプリの日本語訳に挑戦してみたいです！（前編）](https://ascii.jp/elem/000/000/545/545101/) / [後編](https://ascii.jp/elem/000/000/549/549962/) (Ascii.jp)

**Linux Mint** Cinnamon の翻訳はほとんど終わっているし、訳がこなれている。

* Cinnamon用 [Linux Mint : Japanese (ja)](https://translations.launchpad.net/linuxmint) (launchpad) 45個のアプリ、1万以上の文字90%以上完了。
* * [Linux Mint Translation Guide](https://linuxmint-translation-guide.readthedocs.io/en/latest/translate.html)
* * [Linux Mint の翻訳](https://vegam57.livedoor.blog/archives/5761802.html) (ご年配Linux)
* * [Linux Mint Japan 日本語フォーラム](http://forums.linuxmint-jp.net/search.php?keywords=%E7%BF%BB%E8%A8%B3&fid%5B0%5D=13)

Linux Mint MATEとXfceの翻訳はtransifex上にある。
* [Xfce](https://explore.transifex.com/xfce/) (transifex)
* * [Translation](https://docs.xfce.org/contribute/translate/start) (docs.xfce.org)
* [MATE Desktop](https://explore.transifex.com/mate/) (transifex)
* [Ubuntu MATE](https://explore.transifex.com/ubuntu-mate/) (transifex) サイト上の文書？

## アプリの入手や更新用の Flatpak

アプリの最新バージョンを入手したい。ほかのアプリもインストールしたい。とりあえず Flathub を使えば私が目的とするアプリのインストールができます。これは何か？各Linuxごとにアプリを利用できるようにしなければならないが、それをやってくれているでいいのかな？よく分からないけど。

* [Flathub](https://flathub.org/ja)

* [Setup Flathub](https://flathub.org/ja/setup) : 最初に、端末（ターミナル）から Flatpak をコマンドラインでインストールします。KubuntuではKonsoleです。以下左のサイトからのコマンド。コピペでできます。端末への張り付けのショートカットキーは、```Shift```+```Ctrl```+```V``` です。

途中で、```Press Enter```で続行などと出るので```Enter```キーを押したり、```続行しますか？[Y/n]```と出るので```y```を入力し```Enter```キーを押す。（たまにこんな感じの入力が必要になる）

1. Kubuntu 用
```
sudo add-apt-repository ppa:alexlarsson/flatpak
```

1. Ubuntu 用
```
sudo add-apt-repository ppa:flatpak/stable
```

2.
```
sudo apt update
```

3. 新しいOSバージョンでは、1、2は飛ばしこの3から開始すればいいとは書いてあるができない。
```
sudo apt install flatpak
```

4. Kubuntu (20.04以降)
```
sudo apt install plasma-discover-backend-flatpak
```

4. Ubuntu
```
sudo apt install gnome-software-plugin-flatpak
```

5.
```
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

### 目的のアプリのインストールと起動

KDE アプリ用のテンプレ。```.```の後ろにアプリ名を入れる。

```
flatpak install flathub org.kde.
```

```
flatpak run org.kde.
```

* [PlasmaTube](https://apps.kde.org/plasmatube/) YouTube 閲覧アプリ

```
flatpak install flathub org.kde.plasmatube
```

```
flatpak run org.kde.plasmatube
```

* [Pipe viewer](https://github.com/trizen/pipe-viewer) YouTube 閲覧アプリ: 翻訳未対応: FlathubでなくMakedeb使用。要Git。


1. Ubuntu:
```
bash -ci "$(wget -qO - 'https://shlink.makedeb.org/ja/install')"
```

```
sudo apt-get install git
```

1. Kubuntu: [APTリポジトリ使用](https://docs.makedeb.org/installing/apt-repository/)
```
wget -qO - 'https://proget.makedeb.org/debian-feeds/makedeb.pub' | gpg --dearmor | sudo tee /usr/share/keyrings/makedeb-archive-keyring.gpg 1> /dev/null
echo 'deb [signed-by=/usr/share/keyrings/makedeb-archive-keyring.gpg arch=all] https://proget.makedeb.org/ makedeb main' | sudo tee /etc/apt/sources.list.d/makedeb.list
sudo apt update
```

```
sudo apt install makedeb
```

2.
```
git clone 'https://mpr.makedeb.org/pipe-viewer-git'
cd pipe-viewer-git/
makedeb -si
```

終わったらスタートメニューに GTK+ Pipe Viewer として追加されている。

* [AudioTube](https://apps.kde.org/audiotube/) : YouTube Music: Kubuntuで起動 / Ubuntuは起動失敗

```
flatpak install flathub org.kde.audiotube
```

```
flatpak run org.kde.audiotube
```

* [Monophony](https://flathub.org/ja/apps/io.gitlab.zehkira.Monophony) : YouTube Music: 自分のLiveISOでは、ほかのアプリのインストールすると容量不足になるので再起動直後にインストールする。

```
flatpak install flathub io.gitlab.zehkira.Monophony
```

```
flatpak run io.gitlab.zehkira.Monophony
```

* [Muzika](https://github.com/vixalien/muzika) : YouTube Music: 両方起動失敗。Flathubではない。

ログインしたGitHubのCI buildからダウンロードし（x86_64）、ホームに解凍する。ファイル名に nightly. が付与されていれば、この部分を除去する。（または下記2番目のコマンドでインストール）しかし起動失敗（2023年11月、Ubuntu/Kubuntu） 

このファイルを開くとDiscoverで開くので、最初 Flatpak backendをインストールする。Discoverを閉じもう一度開くとアプリの解説が見れる。インストールしても起動しない。

```
flatpak install com.vixalien.muzika.flatpak
```

```
flatpak install com.vixalien.muzika.nightly.flatpak
```

```
flatpak run com.vixalien.muzika
```

