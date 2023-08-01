それぞれの```Linux```の根幹機能や、基本的なアプリを中心に、```Linux 用のアプリの翻訳```がこなれているといいでしょう。自分が翻訳したアプリがLinuxにも対応しているようだがどうなっているかな？そんな時、しかし、がっつりとはLinuxを使っていないのでライブOSとして起動します。（作成日: 2023年7月、ここへの短縮URL: ```https://x.gd/linuxx```）

## OS の ISO を入手し準備
ISO を入手し、ライブOSとしてインストールなしで起動します。

* [Kubuntu](https://kubuntu.org/) よりWindows感があります。KDE Plasmaというアプリの一群を備えている？？よく知らない笑 ライブ起動の直後では日本語入力ができない。
* [Ubuntu Japanese](https://www.ubuntulinux.jp/) 毎4/10月以降に更新のため、これをベースのKubuntuもそう。少し遅れて出る日本語版リミックスが良い。
* [Linux Mint](https://linuxmint.com/) は、ISOイメージマウントデバイスから起動できなかったのでとりあえず上記。

1. 上記サイトからISOをダウンロードします。より速いサーバーがあるので色んなところからダウンロードし、遅いのをキャンセルします。
2. ISOを焼いてください。[Rufus](https://rufus.ie/ja/) は、USBドライブからISOを起動できるようにする。私はISOを選択するだけでマウントできる外付けSSDを使います。

### OSをライブで起動

1. パソコンの起動直後にキーを連打し、起動メニューを表示。```F12```キーなど、そのパソコン特有の呼び出しキーがあります。メニューから選択できる種類のバイオスもあるかと。バイオスを呼ぶには典型的には```F2```キー。
2. 起動メニューを呼びだす。ISOイメージのデバイスを選び起動する。起動メニュー内に、Ubuntuまたはデバイスの型番など表示されているので選択する。デバイスが認識されていれば既に表示されています。なければ逆に接続がおかしいとか、イメージの作成に失敗しているとか。（私のパソコンでは、この画面で```ESC```キーを押すとそのままWindows起動、```Alt```+```Ctrl```+```Dell``` で再起動します。私の場合は初回起動時は、ISOを選択してマウントして認識させるために再起動したい）
3. 次に ```Try Ubuntu``` / ```Install Ubuntu``` を選択する画面になるので Try... を選択。Kubuntu では、```Try or Install Kubuntu``` です。選択すると読み込みが始まり、途中で```Enter```キーの入力など求められるかもしれません。
4. ようこそ (Welcome) が開きます。グラフィックのあるOS感のある画面です。ここでまだ英語表記で、選択ボックスが「English」となっていれば、一番下の「日本語」を選択します。「Ubuntuを試す」「Kubuntuを試す」を選ぶと起動します。

アプリを起動していると翻訳が不完全なものがありますね！ [maboroshin/translation](../) では、一般的なアプリの翻訳について解説してあります。

### OSを設定

* 有線でネットに接続されていなければ、Wifiをつなぎましょう。タスクバーの音量マークのあたりをクリック。目的のWifiが見つかったら、パスワードを入力して接続を押すとつながるかと。一般的ではないとか古いパソコンでは、Wifiを認識させるなど難しい工程があるかもしれません。その場合はドライバーが増えていないか、とりあえず最新のOSを使ってみるといいかも。
* FireFoxでネットを見てみます。ネットにつながっていれば準備完了です。

Kubuntuでは、10-15分でロック画面になるので変更します。左下の「スタートメニュー」→「KDEシステム設定」→左サイドの「電源管理」→「セッションをサスペンド」の分数を増やし、右下の「適用」を押します。ACアダプタ、バッテリーなどそれぞれの条件もあります。

### Kubuntu のロック画面解除

Kubuntuでは、しばらく目を離していると画面がロックされ Live session user としてパスワードが求められます。その解除方法。Ubuntuではこれは起こりませんでした。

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

KDEアプリの[翻訳について（KDEユーザ会）](https://jp.kde.org/community/getinvolved/translation/)、ここにリンクのある [Summit](https://websvn.kde.org/trunk/l10n-support/ja/summit/messages/) からファイルを入手する。PoEditorを使って翻訳し、KDEにメールを送る。```.po```ファイルの先頭に```# name <mail@address>, 2023```などと記載。```NAME OF TRANSLATORS```などにも自分の名前を記入。

このKDE翻訳ガイドラインが割と機能している様子 [ja/bad-patterns.txt](https://websvn.kde.org/trunk/l10n-support/ja/bad-patterns.txt?revision=900731&view=markup)。[KDEの翻訳についてメモ 2](https://qiita.com/Lemon73/items/ad93e1ab5bad0cd1b44a) に古い情報だと書いてあるが、実際にアプリを見てみると割とそうです。

## GNOME の日本語翻訳

[GNOME 日本語翻訳チーム参加者ガイド](http://www.gnome.gr.jp/l10n/gnomeja-guide/gnomeja-guide.html) : まだやっていないので不明。手順が多そうで、参入障壁が高そう。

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

* [Monophony](https://flathub.org/ja/apps/io.gitlab.zehkira.Monophony) : YouTube Music

```
flatpak install flathub io.gitlab.zehkira.Monophony
```

```
flatpak run io.gitlab.zehkira.Monophony
```

* [Muzika](https://github.com/vixalien/muzika) : YouTube Music: 両方起動失敗。Flathubではない。

GitHubのCI buildからダウンロードし、ホームに解凍する。

```
flatpak install com.vixalien.muzika.flatpak
```

```
flatpak run com.vixalien.muzika
```

