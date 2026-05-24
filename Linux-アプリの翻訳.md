使われやすい ```Linux``` デスクトップの根幹機能や、基本的なアプリを中心に、```Linux 用のアプリの翻訳```がこなれているといいですね。翻訳方法。自分が翻訳したアプリがLinuxにも対応しているようだが、どうなっているかな？しかし、がっつりとはLinuxを使っていない。そんな時はインストールせずライブ環境で起動しましょう。（作成日: 2023年7月、ここへの短縮URL: ```https://x.gd/linuxx```）

Linux 用のアプリをインストールしたり、最新状態にアップデートする方法も解説します。ここではLinux内蔵アプリの翻訳についても記載します。[maboroshin/translation](../) のほうに、GitHubなど、より一般的に使われるサービスでの翻訳について解説してあります。

以下は、Linuxに標準でインストール済みのアプリ一覧に関する記事です。一度の翻訳で大勢の役に立つには、やはりLinux専用ではないマルチプラットフォームのアプリを選ぶといいです。次には、UbuntuやLinux Mintに最初から入ってるアプリでしょう。
* [A Complete Guide To Default **Ubuntu** Apps And Their Purposes](https://www.ubuntubuzz.com/2021/05/a-complete-guide-to-default-ubuntu-apps-and-their-purposes.html), 2021
* [A Complete Guide To **Kubuntu** Default Apps And Their Purposes](https://www.ubuntubuzz.com/2023/01/a-complete-guide-to-kubuntu-default-apps-and-their-purposes.html), 2023
* [Flathub](https://flathub.org/ja) アプリストア。ここに登録されているとインストールしやすいので、ここで探そう。（このサイトも私がけっこう翻訳しています）

## OS の ISO を入手し準備
インストールせずライブ環境で起動するための準備です。流行りのLinuxの種類（ディストリビューション）を選びましょう。

* [Linux Mint](https://linuxmint.com/) は、UbuntuのLTSを元にして半年ごとに更新なので、Ubuntuのほうが内容が新しいことになる。2025年にはVentoyから起動できるようになってたのでオススメ。種類は Cinnamon（Windows似）や、メモリ使用が少ないMATEとXfceがあります。
* [Ubuntu Japanese](https://www.ubuntulinux.jp/) 毎4月と10月以降に更新（LTSは2年ごと）。これをベースの下記Kubuntuもそう。少し遅れて出る日本語版リミックスがよかったが、[24年4月版から日本語リミックス24.04が出なくなった](https://www.ubuntulinux.jp/News/ubuntu2404-ja-remix)。なのでライブ起動でも簡単なのは上記のMintになった。ただし、コマンドを実行することで日本語パッケージを適用できる様子。23.10日本語版はサポート期間が切れてるからか、下記Flatpakのインストールでダウンロードできなくなってるのでダメ。
* [Kubuntu](https://kubuntu.org/) よりWindows感があります。KDE Plasmaのデスクトップ。上記のUbuntuの同じ問題がある。ライブでの起動直後では日本語入力ができない。

上記サイトからISOをダウンロードします。より速いサーバーがあるので色んなところからダウンロードし、遅いのをキャンセルします。

* [Ubuntu派生版、Linux Mintの共通点と差異](https://pc.watch.impress.co.jp/docs/column/ubuntu/1659134.html) (PC Watch、2025年2月1日)

### これらOSの関係性

デスクトップ環境の種類
* KDE: Linuxのデスクトップ環境としてのオープンソースの計画。1998年リリース。開発に使うツールキットはQt。デスクトップのKDE PlasmaやKDE Gearとしてアプリがある。Kubuntuのデスクトップ環境。
* GNOME: KDEとは別のデスクトップの開発で、1999年にリリース。ツールキットにもオープンソースを選び、GTK (GIMP ToolKit) を採用した。GTK+ へと書き直され発展したが、さらに後に正式名称を GTK に決定した。Ubuntuやその派生のLinux Mintのデスクトップ環境。

シェア
* 2023年Windows 70%（↓）/ OS X 20% (↑) / Chrome OS 4% (↑) / Linux 3% (↑) (出典3)
Linuxは2023年3.18％から、12か月後2024年の4.55％と増加傾向にある。Macは減少傾向 (出典4) 続いてChromeOSが2%（2024年、出典5）

OSの種類
* Ubuntu: 大本のLinuxのひとつ Debian から派生。2005年ごろにはCDからライブ環境で起動できるよう、Debianを改変した。
* CentOS: 2024年で終了する。商用の Red Hat Enterprise Linux (RHEL) から派生し、無料だった。

ウェブサーバーの使用率としてはLinuxが多く、2012年は Debian 29% /CentOS 29% /Ubuntu 18% /Red Hat 12.7%/ Fedora 5.2% で四強だったのが、2023年には Ubuntu 32%/ Debian 17% /CentOS 8% 、ほかは1%未満になっている(出典7)。CentOS は今後さらに減るのだろう。Ubuntu もシェア1位なものの減ってきている。

Linux Mintも含めた別の2016年までのグラフでは、UbuntuよりもLinux Mintのほうがシェアがある。(出典7) その推定の出典元を辿ると、検索数のランキングなので信頼性は低く注意ということだ。2024年で、1位:MX Linux 2461、2位:Mint 2212、6位:Ubuntu 1135となっている。(出典8)

stackoverflow の [2024 Developer Survey](https://survey.stackoverflow.co/2024/technology#1-operating-system) では、個人的な使用は、Windows 59%、Mac 32%、Ubuntu 28%となっている（使用中のもの・複数回答か）。Ubuntu の中にMintが含まれていると思うが、やはり定番は Ubuntu か Mint か、だろうか。

出典:
1. [第8回】デスクトップ環境ってなんだろう？](https://pc.watch.impress.co.jp/docs/column/ubuntu/1430476.html) (PC Watch [Ubuntu日和](https://pc.watch.impress.co.jp/docs/column/ubuntu/index2022.html)、2022年8月6日)
2. [【第1回】Ubu5ntuのススメ](https://pc.watch.impress.co.jp/docs/column/ubuntu/1403270.html) (PC Watch Ubuntu日和、2022年4月23日)
3. [LinuxのデスクトップOSシェアが3％に到達](https://gigazine.net/news/20230712-linux-desktop-market-share-3percent/) (Gigazine、2023年7月13日)
4. [Linuxのシェアがじわじわと伸長。デスクトップ向けOSでシェア5％の大台到達も間近？](https://internet.watch.impress.co.jp/docs/yajiuma/1620761.html) (Internet Watch、2024年9月3日)
5. [Desktop Operating System Market Share Worldwide](https://gs.statcounter.com/os-market-share/desktop/worldwide) (statcounter GlobalStats)
6. [Ubuntu market-share is in a nosedive (and that's ok)](https://lunduke.substack.com/p/ubuntu-market-share-is-in-a-nosedive) (The Lunduke Journal of Technology, 2022)
7. [Historical yearly trends in the usage statistics of Linux subcategories for websites](https://w3techs.com/technologies/history_details/os-linux/all/y) (W3Techs)
8. [DistroWatch Page Hit Ranking](https://distrowatch.com/dwres.php?resource=popularity) (distrowatch)

## ISOの書き込みや仮想マウント
次に、ISOを起動できるように書き込みます。
* [Ventoy](https://github.com/ventoy/Ventoy) は、USBメモリに入れた複数のISOから選んでマウントできます。今では Ventoy が楽です。ISOファイルをコピーするだけです。2020年に登場。オプションの設定方法は下記参照。Ventoyのドライブをマウントし、外付けディスクとして使うには以下を設定、または下記の定義ファイル。F5 -> Temporary Control Settings (制御用の設定) -> Mount Ventoy partition after boot Linux (Linux起動後にVentoyパーティションをマウント) ネットワーク越しにISOを読み込む iVentoy もある（使ったことないけど、WindowsかLinuxでiVentoyを起動し、受け側PCではBIOS/UEFIでPXEを有効にする）。
<br>（2024年にVentoyを改訳したけど取り入れが停滞してるので、いつか「説明」が「ヘルプ」、「道具」が「ツール」に変わったら私の翻訳）
* IODD: ISOを選択するだけでマウントできるUSBの外付けディスクドライブ。Ventoyより前から存在しているのでこれも使っています。USBメモリより高額です。パスワードのボタンを押さないと読み込めないようにできるので、セキュリティは安全になり、同時に読み込みにはひと手間がかかります。最初はISOをマウントしてからPCを再起動しないといけない。何もしなくてもISOマウントと外付けディスクが同時利用可能。Ventoyと違いCD/DVDドライブをエミュレートしているためか、VENTOYから起動できないMacrium Reflectが起動可能。
* [Rufus](https://rufus.ie/ja/) は、USBドライブからISOを起動できるようにする。ひとつのUSBメモリに1個のISOしか入らないため、今ではVentoyのほうが楽です。
* DVDにISOを焼いてから読み込む。最近のUbuntuでは読み込み時間がかかりすぎて、ライブ起動を諦めた。DVD8倍速で11MB/秒しか速度が出ないので笑。一方で、上記の3種の仮想ドライブからは起動できない、CD/DVDからしか起動できない、ファームウェア更新用の古いISOもありました。

ディスクのファイルシステム: 初期ではFAT32になっていることも多いけど、8GB以上のディスクならそれ以外にしておくといいです。上記Linuxは大丈夫だけど、Windowsのインストール用ISOを使う場合、1ファイルで5GB以上になるので。
* FAT32: 1ファイル4GBまでという上限がある。2024年のUBUNTU/KUBUNTUではこれを超えてしまうのでダメ。
* NTFS: Windowsで幅広く使える。macOSで書き込み不可。Windowsでは独自の圧縮フォルダや暗号化機能も使える。ジャーナリングシステムのログにより破損ファイルを修復。上記Linuxでは大丈夫だと思うが、Linuxによっては読み込めないかも。
* exFAT:家電やmacOSでも使える。かなり古いWindows XP では更新プログラムが必要。[断片化しやすい？](https://www.amazon.com/product-reviews/B07Y4FR9H7/)

### Ventoy 設定と定義ファイルの作成

ISOを入れた方のドライブに ```/ventoy/ventoy.json``` を作ると Ventoy のオプション設定が可能です。このjsonファイルの文字コードは ```UTF-8``` です（[Plugin Configurator : Ventoy](https://www.ventoy.net/en/plugin_entry.html)）

```
{
    "control": [
        { "VTOY_MENU_LANGUAGE": "ja_JP" },
        { "VTOY_DEFAULT_SEARCH_ROOT": "/ISO" },
        { "VTOY_DEFAULT_IMAGE": "/ISO/linuxmint-22.1-cinnamon-64bit.iso" },
        { "VTOY_DEFAULT_KBD_LAYOUT": "QWERTY_USA" },
        { "VTOY_LINUX_REMOUNT": "1" }
    ]
}
```

値の最後は行は ```,``` なしにします。

* control の ```VTOY_MENU_LANGUAGE``` : Ventoy の表示言語
* control の ```VTOY_DEFAULT_SEARCH_ROOT``` : ISO を検索するフォルダを指定できるので、関係のないファイルの列挙を避けられます。
* control の ```VTOY_DEFAULT_IMAGE``` : 最初から選択状態にするファイル
* control の ```VTOY_DEFAULT_KBD_LAYOUT``` : 最初から適応するキーボード配列。```QWERTY_USA```が初期値。日本語キーボードなら ```JAPAN_106```にしたい？
* control の ```VTOY_LINUX_REMOUNT``` : ```1```にすると、Linux のLive起動時に、ISOの入ったドライブをマウントし、外付けディスクとして使う。起動後は通常マウントできないので。
* [control](https://www.ventoy.net/en/plugin_control.html) の設定詳細

### ISOマウント機器の一覧と小史
この節は読み飛ばしてください。ISOを選択するだけでマウントできる外付けUSBドライブの一覧です。仮想光学ディスクドライブ (Virtual ODD)。基本的に2.5インチHDD/SSDに対応。おそらくほとんどが韓国の[IODD社](http://iodd.kr/wordpress/)の製品。

USB2.0時代:
USB2.0は遅く、最大で理論値60MB/秒、実測50MB/秒くらいじゃないかな。eSATAの最大の理論値300Mb/秒(3.0Gbps)のほうが早いが、今では珍しい端子なので使い勝手は悪く、古い機器なので理論値近くは出ないかも。
* 2009年: UMA-ISO : FAT32フォーマットのみ（つまり1ファイル4GBまで）、iodd製、USB 2.0またはeSATA接続: [PC Watch](https://pc.watch.impress.co.jp/docs/news/329315.html) / [PC Watchレビュー](https://pc.watch.impress.co.jp/docs/topic/feature/330194.html): レビューにあるよう iodd の製品
* 2011年2月: UMA-ISO2: NTFSフォーマットにも対応、USB 2.0またはeSATA接続: [PC Watch](https://pc.watch.impress.co.jp/docs/news/424910.html): 
* 2011年: ZM-VE200: [SATA2](https://www.techpowerup.com/138624/zalman-announces-hdd-enclosure-with-virtual-drive-feature)、USB2.0またはeSATA接続: [Zalman](https://web.archive.org/web/20140420005726/http://www.zalman.com/jpn/product/Product_Read.php?Idx=666)

USB3.0時代: SATA2の最大の理論値300Mb/秒(3.0Gbps)。これがボトルネックになるが、これでも一般的なUSBメモリよりははるかに早い。
* 2011年12月: ZM-VE300: exFATやNTFSフォーマット対応、SATA2、USB 3.0 接続: [PC Hotline](https://akiba-pc.watch.impress.co.jp/docs/news/news/732761.html): ZMは、韓国 Zalman が販売。
* 2013年1月: ZM-VE400: テンキー付きモデル: exFATやNTFSフォーマット対応、[SATA2](https://web.archive.org/web/20150406062411/http://www.zalman.com/jpn/product/Product_Read.php?Idx=750)、USB 3.0 接続: [エルミタージュ](https://www.gdm.or.jp/pressrelease/2013/0123/18088)
* 2013年8月: iSOMOUNT3: USB3.0、最大3つのISOファイルを切り替えてマウント。商品名の3はその意味でしょう。

用語
*MBR : 2TB以上のディスクが使えない。古いBIOSに対応できる（外付けで幅広い対応ならMBRか）。プライマリパーティション4個まで制限。
*GPT: 2TB以上のディスクならこちら。古いBIOSから認識できない。パーティションテーブルの破損にMBRより強い（PC内蔵ディスクならGPTか）。

USB3.0・SATA3時代: SATA3の最大の理論値600Mb/秒(6.0Gbps)。USB3.0は最大で理論値640MB/秒、実測500-550MB/秒ほど。なので、2.5インチSSDの最大速度550MB/秒ほど出る可能性がある。使用チップが古いとそこまで出ないかもしれない。相性問題が出やすい、
* 2015年11月: ZM-VE350: NTFSフォーマット対応のみに減少、SATA3: [PC Hotline](https://akiba-pc.watch.impress.co.jp/docs/news/news/732761.html): VE200/300では可能なマウント状態の記憶ができない、またMBRのみ？、VE300では発生しないHDDとの相性問題→[古いページのAmazonレビュー](https://www.amazon.co.jp/product-reviews/B018WUQVY8)
* 201?年: ZM-VE500 (ZM-SHE500): 日本未発売？、テンキー付きモデル
* 2015年2月: iODD 2531:公式にZM-VE300の改良品と書いてあるが、SATA3なのでZM-VE350の後続？米国Amazonでの登録日2015年2月はVE350よりも早い: [iodd](http://en.iodd.kr/wiki/index.php/IODD-2531#Specifications): ファームウェアで、NTFSか、FAT32/exFAT対応かを変更とのこと、まあでも最初だけですね。
* 2015年2月: iODD 2541:ZM-VE500の後続？上と同じ理由で。AES256暗号化、テンキー付きモデル: [iodd](http://en.iodd.kr/wiki/index.php/IODD-2541#Specifications): 同じくファームウェアで、NTFSか、FAT32/exFAT対応かを変更: MBRのみ？（そんな容量は不要かつMBRのほうがUEFIではない旧BIOSに対応できる）→[Amazonレビュー](https://www.amazon.co.jp/product-reviews/B00S3G12E6/)

ディスプレイ大型化・ボタン操作
* 2019年9月: iODD MINI: テンキー付き小型モデル: 小型でSSD内蔵 (内蔵のは250MB/秒、M.2 NGFF 2242 SATA)、NTFS/exFAT/FAT32、AES256暗号化、SATA3、USB 3.0 接続: [iodd](http://en.iodd.kr/wiki/index.php/IoddMINI#Specifications): 縦10センチx横4センチの小型で、2.5インチディスク用より横幅半分。[ISOマウントはMBRでのみのよう](http://iodd.kr/wordpress/product/iodd-mini/)。より早いSSDに変えても250MB/秒までしか出ない様子→[米国Amazonレビュー](https://www.amazon.com/product-reviews/B07Y4FR9H7/) 2242のSSDが高いので、より大容量にする予定でコスパ重視なら2.5インチ用も選択肢。
* 2022年8月: iODD ST300: テンキー付きモデル、NTFS/exFAT/FAT32、SATA3、Type-C 接続？本体側？(USB 3.1 Gen 1 で5GbpsなのでUSB3.0相当)、下記ST400と比べ暗号化がない: [iodd](http://en.iodd.kr/wiki/index.php/Iodd-ST300#Specifications) [米国Amazonレビュー](https://www.amazon.com/product-reviews/B0B9WRYYX4/)
* 2022年6月: iODD ST400: テンキー付きモデル、Type-C 接続？本体側？ (同じくUSB3.0相当)、AES256暗号化: [iodd](http://en.iodd.kr/wiki/index.php/Iodd-ST400#Specifications) [米国Amazonレビュー](https://www.amazon.com/product-reviews/B0B3HQMV5T/)

自分は、iODD MINI 256GBを2019年に、米国Amazonで135ドル(110円レートで1.5万円前後)で買っている。2024年半ばでも133ドルの160円レートなので2.1万円です。米AmazonならST300が85ドルの1.35万円、ST400が95ドルの1.5万円くらいか。[iODD ST400を使ってみた](https://qiita.com/JUNKER_TOMATO/items/28b4537e9916632d3831)を見ると、日本Amazonで2022年ではMINI3.1万、iODD ST400が1.6万円です。2024年半ばではST400が3万円、MINI 1TBが５万とかになっている。ZM-VE350が日本Amazonで6千円。

## OSをライブで起動

1. パソコンの起動直後にキーを押しっぱし（または連打）、起動メニューを表示。```F12```キーなど、そのパソコン特有の呼び出しキーがあります。メニューから選択できる種類のバイオスもあるかと。バイオスを呼ぶには典型的には```F2```キー。
<br>**Windows 11起動後にUEFIに入るには** (Win 10でも類似)、スタート - 設定 - システム - 回復 - PCの起動をカスタマイズする - 今すぐ再起動 （再起動後）トラブルシューティング - 詳細オプション - UEFIファームウェアの設定。
<br>Windowsログイン画面では Shiftを押しながら再起動を選択すると回復にメニューに入る
- BIOS/UEFIの設定の、Boot Priority（起動順）の設定で、WindowsよりUSBを先に起動するよう設定しておくと呼び出す必要はない。もしくは、BIOSから起動したいディスクを直接選択することもできる。
2. 起動メニューを呼びだす。ISOイメージのデバイスを選び起動する。起動メニュー内に、Ubuntuまたはデバイスの型番など表示されているので選択する。デバイスが認識されていれば既に表示されています。なければ逆に接続がおかしいとか、イメージの作成に失敗しているとか。（私のパソコンでは、この画面で```ESC```キーを押すとそのままWindows起動、```Alt```+```Ctrl```+```Dell``` で再起動します。私の場合は初回起動時は、ISOを選択してマウントして認識させるために再起動したい） 
<br>**起動しない場合**
- セキュリティエラー的な表示: BIOS/UEFIの設定でセキュアブート (Secure boot) をオフにして再起動。
- Secure Boot Disabled と表示され固まる: BIOS/UEFIの設定で Operation System Select で Linux にすると起動する、Windows 10の設定では起動しない（これはLIVA Z2でBIOSを2021年のものに更新すると発生）
- No bootfile found for UEFI!（UEFI用のブートファイルが見つかりません）: BIOS/UEFI の設定から Legacy モードで起動可能にします。するとここの起動メニューにレガシーモード用の選択肢が増えます。
3. ```Try or Install Ubuntu``` の表記ならこれを選択。```Try Ubuntu``` と ```Install Ubuntu``` という従来の選択画面なら Try の方を選択でライブ起動です。放置すると自動選択されます。選択後に読み込みが始まり、古いバージョンでは、途中で```Enter```キーの入力など求められるかもしれません。
<br>**Linux Mint** では、Start Linux Mint ... で E を押し、編集。Linux が先頭の行の末尾の splash --をsplash -- maybe-ubiquity にし、Ctrl＋XキーもしくはF10キーを押して起動。すると日本語が選択できる。
4. ようこそ (Welcome) 画面が開きます。OS感のあるグラフィックの画面です。まだ英語表記で、選択ボックスが「English」となっていれば、一番下の「日本語」を選択します（```End```キーで一番下に移動すると早い）。英語キーボードなら配列は 英語 (US)。「Ubuntuを試す / Kubuntuを試す」を選ぶと起動します。

### OSを設定
* 画面が明るいなら調整します。ノートパソコンではFnキーとの組み合わせで調整できます。Kubuntuではタスクバー右下の下マークから「バッテリと輝度」です。
  * 夜なら、Linux Mintでは、スタート > 設定 > テーマ > ダーク。
  * Ubuntuではタスクバーの電源ボタンを押してダークモードにします。
* Kubuntuではサスペンドオフに。ロック画面に10-15分で移行するので変更します。左下の「スタートメニュー」→「KDEシステム設定」→左サイドの「電源管理」→「セッションをサスペンド」をオフにする。ACアダプタ、バッテリーなどそれぞれの条件もあります。夜なら、「グローバルテーマ」「Breeze Dark」「適用」でFireFoxもダークモードになる。

* 有線でのネット接続がなければ、WiFiをつなぎましょう。タスクバーの音量マークのあたりにある。パスワードを入力して接続 (Connect) を押すとつながるかと。一般的ではないとか古いパソコンでは、WiFiデバイスを認識させる難しい手順が必要かもしれません。対応ドライバーが増えていないか、とりあえず最新のOSを使ってみるといいかも。
   * FireFoxでネットを見てみます。アドレスに x.gd/linuxx でこのページを表示。つながれば準備完了です。
   * 拡張機能: ページ翻訳用 [TWP addon](https://addons.mozilla.org/ja/firefox/addon/traduzir-paginas-web/) 。広告を消す [uBlock Origin](https://ublockorigin.com/jp)、夜にダークモードのサイトにする [Dark Reader](https://darkreader.org/) （Dark Reader は私が翻訳）
   * お気に入り登録 [DeepL](https://www.deepl.com/ja/translator) / [Perplexity](https://perplexity.ai)

Ubuntu 左下メニューから、Seetings（設定）、Text Editer（テキストエディター）、Terminal （端末）を右クリックし、Pin to Doc (ドックにピン留め)。端末を開き日本時間に

```
sudo timedatectl set-timezone Asia/Tokyo
```

自分の環境ですが、ミニPCのLIVA Z2上で、交換したWiFiカードのAX200NGW/AX210NGWを認識するには、電源を入れた初回時のみ可能です。再起動を選ぶと、WiFiカードを認識しないので、いったん電源を落とす必要がある。
<!--端末で以下を実行：再起動が必要なのでできないかも
```
sudo mv /usr/lib/firmware/iwlwifi-ty-a0-gf-a0.pnvm.zst /usr/lib/firmware/iwlwifi-ty-a0-gf-a0.bak
```
-->

#### 日本語入力

**Linux Mint** では （前述のように日本語でログインし） (以下 22.01 での項目名)
0. または、先に、次項から日本語表示にしよう
1. スタート -> システムの設定 (オンオフスイッチのアイコン) -> 入力方式 -> 日本語 -> インストール (エラーは閉じる: 要ネット接続: 1分ほどインストール)
<br>入力方式フレームワーク (タイトルバー) -> Fcitx
2. スタート -> ログアウト (シャットダウンの上) -> ログアウト -> ログイン
3. 英語配列キーボードのみ: システムの設定 -> キーボード -> レイアウト -> + で English (US) を追加 (Add) (既に英語なら不要)
<br>タスクバー キーボード右クリック -> 設定 -> 入力メソッド -> + で キーボード - English (US) を OKし、一番上に移動 (Japanese を先に消す必要があるかも)
* ついでに、「日付と時刻」もAsia/TokyoかSeoulに: 右下 タスクバーの時刻を右クリックすると設定がある

入力メソッドの切り替え: Ctrl + Space

日本語表示に変更 (Linux Mint 22.01)
1. スタートボタン -> System Settings -> Languages (青いアイコン) -> C.UTF-8 -> Japanese
2. Install / Remove Languages -> Add -> Japanese (J 入力で簡単に出る) -> Install
3. 前のウィンドウに戻るので Japanese (どれか選択状態で J 入力) -> Install Language Packs
4. エラーが出るので、Close -> Continue  (要ネット接続: 1分ほどインストール : 未接続なら1に戻る)
<br>Japanese が Fully Installed なら成功してる -> Close
5. Language Settings ウィンドウに戻り、Language ->  C.UTF-8 -> Japanese 
6. スタートボタン -> Logout -> Log Out -> Log In

**Ubuntu** では

日本語設定済み、または Ubuntu 日本語 Remix:

* タスクバーの ja の表示をクリックし、日本語 (Mozc)を選んでから、入力モードのひらがなを選ぶ。この入力ソースをショートカットキーで切り替えて、Mozcのひらがな入力と、ほかの入力ソースの直接入力とで切り替える。そうでなければ、都度マウスを使って切り替える。
  * ショートカットキー Super + Space（HHKBなら ◇ + Space）で入力切り替え（Switch to next input source）
  * しかし、英語配列では下記の手順で Ctrl + 0 に変えた。（Mozcの状態では Super + Space が効かないので）

通常の英語表示の Ubuntu (以下 25.04 での項目名)

0. 先に、次項から日本語表示にしよう
1. タスクバー右上の電源をクリック ‐> 設定:Settings（歯車）/ または左下メニューから設定
2. 設定 -> キーボード から Add Input Source で 日本語 -> 日本語 (Mozc) ‐> 追加
* 英語表示なら Settings -> Keyboard から Add Input Source で「・・・」（の縦型）-> Japanese -> Japanese (Mozc あ) ‐> Add
  * 使用説明は前項。注: 「Mozc あ」は設定ができないので、設定したいなら先に日本語表示にしよう
3. 英語配列キーボードなら: ショートカットの表示と設定 -> タイピング -> 次の入力ソース -> Ctrl + 0 に変更

日本語表示に変更 (Ubuntu 25.04)
1. Settings -> System -> Region & Language -> Manage Installed Languages を選択
2. 表示される The language support is not installed completely -> Remind Me Later
3. Install / Remove Languages -> Japanese (どれか選択状態で J 入力) -> Apply -> Authenticate  (1分ほどインストール)
4. Region & Language ウィンドウに戻り、Language -> 日本語 -> Select -> Log Out（上部に出る） -> Live session userで、再ログイン -> 英語配列なら、ようこそ画面で再び、英語配列を選択。
* 注: ログアウトするごとにキーボード Mozc の再設定が必要

<!--入力モード切替キーがなくなる Ubuntu で英字配列HHKBを対応させる :
```
sudo dpkg-reconfigure keyboard-configuration
```
以下のように選ぶ: Happy Hacking -> English (US) を２回 -> デフォルトの配置 -> コンポーズなし -> いいえ

* 入力モード切替（あ）をクリックし「キーボードの設定」
* 「日本語」を削除、 + を押し、「英語(US)」を追加、上に移動
* 再び、入力モード切替（あ）をクリックし「英語(US)」「日本語(Mosc)」と選び直す
-->

**Kubutu** ではインストールが必要なので、このような手軽さはない。

Kubuntu での日本語入力の設定 :
1. 先に下記だいぶ下から Flatpak を手順3まで行いインストール。Konsole で続けて mozc をインストール。
```
sudo apt install fcitx5-mozc
```
2. 25.04では、スタートメニュー「KDEシステム設定」キーボード -> 仮想キーボード -> Fcitx5 -> 適用（英語配列も認識済み）
* ついでに「日付と時刻」タイムゾーン で Asia 東京も選択する
* 25.04と24.10では、右下タスクバーの入力方式の右クリックで「インプットメソッドを設定」
* それ以前では、スタートメニュー「KDEシステム設定」 -> 地域の設定 -> 入力メソッド
  * 「fcitx の更新が見つかりました。」「更新」
  * 「入力メソッドの追加」Mozc -> 追加 -> 適用
3. Mozc を選択し「グローバルオプションを設定」
4. 「入力メソッドの切り替え」「`キー」を押す（これは私用の設定）「適用」（これで日本語入力を切替キーを設定した）

### Kubuntu のロック画面解除

Kubuntuの初期設定では、しばらく目を離しているとサスペンドになり画面がロックされ Live session user としてパスワードを求められます。自分の環境では、復帰してからアプリを起動できなかったり、固まることが多いので、最初にサスペンドをオフにすべき。Ubuntuでは固まらない。画面ロックの解除方法です。

1. ```Alt```+```Ctrl```+```F3``` でコマンド入力に切り替える。
2. ```kubuntu login:``` に対し ```kubuntu``` と入力し決定（```Enter```キー）。
3. ```Password:``` に対し入力なしで決定。
4. ```kubuntu@kubuntu:~$``` に対し ```passwd``` と入力し決定。
5. ```Current password``` は入力なしで決定。（現在のパスワードなし）
6. ```New password``` に対し、6文字以上でパスワードを作り入力。確認用 (```Retype new password```) に同じものを再入力する。
7. ```password updated successfully``` で成功（パスワードは正常に更新されました）。```You must choose a longer password.```はもっと長いパスワードにせよ。
8. ```Alt```+```Ctrl```+```F1``` でログイン画面に戻る。

* 参照元: u/Stone_Bucket. [Ubuntu Studio 22.10 "Live session user" password?](https://www.reddit.com/r/Ubuntu/comments/zwjxwk/comment/ji5u432/) (reddit, 2023-04-29)

## KDE の日本語翻訳

KDEアプリの[翻訳について（KDEユーザ会）](https://jp.kde.org/community/getinvolved/translation/)に書かれているけど、[Summit](https://websvn.kde.org/trunk/l10n-support/ja/summit/messages/) から翻訳用ファイルを入手する。PoEditなどを使って翻訳し、メールで送信。

* **KDEアプリ一覧**と翻訳された比率: [Apps » stable-kf5 » Japanese](https://l10n.kde.org/stats/gui/stable-kf5/team/ja/) (KDE Localization) 300個以上のアプリ、15万の文字列（優先順位が必要）

* **署名**は```.po```ファイルの先頭に```# name <mail@address>, 2025```などと記載。これはライセンス上の方針として定まっているので必須だと思うが。ほかにも翻訳文字列に ```NAME OF TRANSLATORS``` などがあれば自分の名前を記入。[Licensing Policy](https://community.kde.org/Policies/Licensing_Policy)(KDE Community Wiki)
* **翻訳の解説**があり、多くの場合に適用しているが、サイトからは解説を消した様子。[KDEの翻訳についてメモ 2](https://qiita.com/Lemon73/items/ad93e1ab5bad0cd1b44a) に古い情報だと書いてあるが、実際にアプリを見てみると割とそうなってます。[Re: 対訳表 2023年 5月 17日 (水) 06:17](https://mail.kde.org/pipermail/kde-jp/2023-May/001485.html) 文字列整形に適用しているとのこと。
  * [ja/README 基本解説](https://websvn.kde.org/trunk/l10n-support/ja/README?revision=1485927&view=markup)
  * [ja/bad-patterns.txt ガイドライン型](https://websvn.kde.org/trunk/l10n-support/ja/bad-patterns.txt?revision=900731&view=markup)。
  * [glossary/gloss.html 対訳表・用語集](https://websvn.kde.org/trunk/l10n-support/ja/glossary/gloss.html?view=markup) : downloadのクリックで表示

## GNOME の日本語翻訳

**GNOME**はUbuntuのベース。アプリ名が g に単語をくっつけたのはこれが多いかと。やったことないので不明。調べても意味がよくわからないの底なし沼（リンク切れ、解説が古いなどのたらい回し）。翻訳したかった GParted は、[Kusano さんが2025年に12年ぶりにがっつり翻訳してくださっている](https://github.com/GNOME/gparted/commits/master/po/ja.po)。

<!-- 公式 gparted.org は2010年にはあるので古すぎて無意味 -->
* 翻訳サイトは Damned Lies という名前: ここの[日本語 翻訳チーム](https://l10n.gnome.org/teams/ja/) 
  * ここから目的のアプリを探すと翻訳率が簡単にわかる。
  * [GitHub経由でのログインがバグでできない](https://gitlab.gnome.org/groups/Infrastructure/-/issues?show=eyJpaWQiOiI2NTciLCJmdWxsX3BhdGgiOiJJbmZyYXN0cnVjdHVyZS9kYW1uZWQtbGllcyIsImlkIjoyMjM5Njh9) 。これはGNOME 49に割り当てなので2025年9月15日以降にリリース予定のバグに割り当てられてはいる？
* [GNOME Github Mirror](https://github.com/GNOME)
  * ミラーなので基本的にダメと思うのだが、「この組織への貢献は、自動で gitlab.gnome に転送されます」と書いてある。GitHubでの貢献は全部クローズされてて gitlab.gnome が案内されてるだけなのでやはりGitHubではダメっぽい。gitlab.gnome にアカウントを作らないといけないのか？

解説文書
* ["Translation" で GNOME Handbook を検索](https://handbook.gnome.org/search.html?q=Translation&check_keywords=yes&area=default)
  * コミットの説明には、命令型現在形を使用 Add Japanese translation （ダメ：Added Japanese translation） 
* [GNOME 日本語翻訳チーム参加者ガイド](http://www.gnome.gr.jp/l10n/gnomeja-guide/gnomeja-guide.html) (消滅)
* [GNOME 日本語翻訳チーム参加者ガイド PDF](https://www.ospn.jp/osc2012-oita/PDF/gnomeja-guide.pdf)
  * [対訳表](https://web.archive.org/web/20241010195704/http://www.gnome.gr.jp/l10n/trans-terms.html)
* [日本のGNOMEコミュニティーのカテゴリー](https://discourse.gnome.org/c/international/japanese/444)
  * [翻訳作業を始めるにあたり質問です 2025年](https://discourse.gnome.org/t/topic/28752) 

参考文献
1. [デスクトップ環境の2018-2019年](https://gihyo.jp/admin/serial/01/ubuntu-recipe/0552?page=1) (gihyo.jp、2019)

## Ubuntu / Linux Mint の日本語翻訳

Launchpad にアカウントが必要。このサイトの翻訳ツールの使い方: [TranslateOnLaunchpad](https://wiki.ubuntulinux.jp/UbuntuTips/Participate/TranslateOnLaunchpad)

**Ubuntu**

* [Ubuntu Japanese (ja)](https://translations.launchpad.net/ubuntu) (launchpad) 558個のアプリ、35万の文字列
  * [Ubuntu Japanese Translator](https://wiki.ubuntulinux.jp/Translation) (Ubuntu Japanese Team Wiki) 審査を受けて参加？
  * [TranslationGuide](https://wiki.ubuntulinux.jp/Develop/TranslationGuide) (Ubuntu Japanese Team Wiki)
  * [TranslationGuide/Styles](https://wiki.ubuntulinux.jp/Develop/TranslationGuide/Styles) (Ubuntu Japanese Team Wiki)
  * [Translations](https://wiki.ubuntu.com/Translations) (ubuntu wiki)
  * [師範……アプリの日本語訳に挑戦してみたいです！（前編）](https://ascii.jp/elem/000/000/545/545101/) / [後編](https://ascii.jp/elem/000/000/549/549962/) (Ascii.jp)

**Linux Mint** Cinnamon の翻訳はほとんど終わっているし、訳がこなれている。

* Cinnamon用 [Linux Mint : Japanese (ja)](https://translations.launchpad.net/linuxmint) (launchpad) 45個のアプリ、1万以上の文字90%以上完了。
  * [Linux Mint Translation Guide](https://linuxmint-translation-guide.readthedocs.io/en/latest/translate.html)
  * [Linux Mint の翻訳](https://vegam57.livedoor.blog/archives/5761802.html) (ご年配Linux)
  * [Linux Mint Japan 日本語フォーラム](http://forums.linuxmint-jp.net/search.php?keywords=%E7%BF%BB%E8%A8%B3&fid%5B0%5D=13)

Linux Mint MATEとXfceの翻訳はtransifex上にある。
* [Xfce](https://explore.transifex.com/xfce/) (transifex)
  * [Translation](https://docs.xfce.org/contribute/translate/start) (docs.xfce.org)
* [MATE Desktop](https://explore.transifex.com/mate/) (transifex)
* [Ubuntu MATE](https://explore.transifex.com/ubuntu-mate/) (transifex) サイト上の文書？

## Qt開発環境の翻訳
* [Qt Localization](https://wiki.qt.io/Qt_Localization)
  * [Qt Contribution Guidelines](https://wiki.qt.io/Qt_Contribution_Guidelines) 提出法はコードと同じとあるが、これが面倒そうだ
* Qt Creator 日本語化プロジェクトは消滅し、[ここにファイルだけアーカイブ](https://ftp.jaist.ac.jp/pub/sourceforge.jp/qt-creator-jp/)されている。

## アプリの入手や更新用の Flatpak

とりあえず Flathub を使えば、私が目的とするアプリの多くは簡単にインストールできます。Linux Mintには、Flathubがすでに入ってるのでここは飛ばしていい。Flathubは、各Linuxごとにアプリを利用できるようにしなければならないが、それをやってくれているみたい。よく分からないけど。

* [Setup Flathub](https://flathub.org/ja/setup) : Flathubのセットアップ方法。最初に、端末（ターミナル）から Flatpak をコマンドラインでインストールします。Kubuntu では Konsole からです。以下は上記サイトからのコマンド。コピペでできます。端末への張り付けのショートカットキーは、```Shift```+```Ctrl```+```V``` です。

途中で、```Press Enter```で続行などと出るので```Enter```キーを押したり、```続行しますか？[Y/n]```と出るので```y```を入力し```Enter```キーを押す。（たまにこんな感じの入力が必要になる）

1. Ubuntu 用 (25.04では飛ばしていい、３へ進む)
```
sudo add-apt-repository ppa:flatpak/stable
```

1. Kubuntu 用
```
sudo add-apt-repository ppa:alexlarsson/flatpak
```

2.
```
sudo apt update
```

3. 新しいOSバージョンでは、1、2は飛ばしこの3から開始すればいいとは書いてあるができない。
```
sudo apt install flatpak
```

4. Ubuntu
```
sudo apt install gnome-software-plugin-flatpak
```

4. Kubuntu (20.04以降)
```
sudo apt install plasma-discover-backend-flatpak
```

5. Kubuntu 25.04ではパスワードが求められたが空欄でOK
```
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

端末のメッセージを英語にしたいときのコマンド
```
export LANG=en_US.UTF-8
```

### 目的のアプリのインストールと起動

KDE アプリ用のテンプレ。```.```の後ろにアプリ名を入れる。

```
flatpak install flathub org.kde.
```

```
flatpak run org.kde.
```


（注・2024年以降、ライブ起動のままインストールしたアプリはバグのため以下のようには起動 run できず、下記のコマンドを実行しておくと起動できる→ [Flatpak-Test](Flatpak-Test)）


```
sudo chmod u+s $(which bwrap)
```



* [Pipeline](https://flathub.org/ja/apps/de.schmidhuberj.tubefeeder) YouTube チャンネル購読アプリ: 必要なら[MPV](https://flathub.org/ja/apps/io.mpv.Mpv)などプレイヤーも。

```
flatpak install flathub de.schmidhuberj.tubefeeder
```

```
flatpak run de.schmidhuberj.tubefeeder
```


* [PlasmaTube](https://apps.kde.org/plasmatube/) YouTube 閲覧アプリ : 2025年時点でほとんど動作しない。

```
flatpak install flathub org.kde.plasmatube
```

```
flatpak run org.kde.plasmatube
```


* [Pipe viewer](https://github.com/trizen/pipe-viewer) YouTube 閲覧アプリ: 翻訳未対応 : 2025年インストール方法不明
<!--
終わったらスタートメニューに GTK+ Pipe Viewer として追加されている。
-->

* [AudioTube](https://apps.kde.org/audiotube/) : YouTube Music: Kubuntuで起動 / Ubuntuは起動失敗 / Mintで反応遅い時あるが聴ける

```
flatpak install flathub org.kde.audiotube
```

```
flatpak run org.kde.audiotube
```

* [Monophony](https://gitlab.com/zehkira/monophony) : YouTube Music: [Poedit](https://flathub.org/apps/net.poedit.Poedit) : ほかのアプリをインストール後だと容量不足になる場合は再起動直後にインストールする。再生まで少し時間がかかる。

上記 Install から flatpakref ファイルをダウンロードし、下記実行後に、スタートメニューから実行。下記は、Linux Mintでのパス

```
flatpak install /home/mint/Downloads/monophony.flatpakref
```

下記の方法は古いバージョン2.14.0がインストールされる。（これも時間かかるが聴ける）
```
flatpak install flathub io.gitlab.zehkira.Monophony
```

```
flatpak run io.gitlab.zehkira.Monophony
```

* [SpMp](https://flathub.org/ja/apps/dev.toastbits.spmp) YouTube Music : 開発停滞

* [Muzika](https://github.com/vixalien/muzika) : YouTube Music: 開発中止：ライブ起動では、一度も起動に成功したことはない。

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

