## 日本語化の履歴 続き

様々なアプリを**日本語翻訳**しています。

※マークは、ほかの人の更新から間が空いているものを翻訳。★おすすめソフト

### 2022
* Screenshot ★[ShairX](https://github.com/ShareX/ShareX) （追加翻訳※、[全体見直し(2022年)](https://github.com/ShareX/ShareX/pull/6638/files)、[追加分の翻訳(2025年2月)](https://github.com/ShareX/ShareX/pull/7805/files)）*Microsoft Store Community Choice Awards 2022*
* Screenshot [ksnip](https://github.com/ksnip/ksnip) （[追加翻訳](https://github.com/ksnip/ksnip/commit/2d2764cd9f3ded4bd11c524a8844949a17f8cabe)※）Win/Mac/Linux
* Clipborad maneger [CopyQ](https://github.com/hluk/CopyQ) （追加翻訳※）Win/Mac/Linux (私が使ってるのはこれじゃなくて[Ditto](https://github.com/maboroshin/Ditto_JP))
* yt-dlp & doujinshi ★[Hitomi Downloader](https://github.com/KurtBestor/Hitomi-Downloader) （翻訳修正）
* Dark mode for web ★[DarkReader](https://darkreader.org/) 拡張機能 （[機械翻訳を随時修正](https://github.com/darkreader/darkreader/pull/1717/files) & [ヘルプ翻訳](https://darkreader.org/help/ja/)）

### 2023
* JavaScript repository : Greayfork https://greasyfork.org/ （翻訳修正）
  * UserScript Manager [violentmonkey](https://github.com/violentmonkey/violentmonkey) （残り翻訳、既存訳の修正）/ [Tampemonkeyは元々既存訳があり一部修正](https://github.com/Tampermonkey/tampermonkey-i18n/pull/236)
* Linux App Store : Flathub https://flathub.org/ja （翻訳修正）この2個のオンラインサイトは、全体にわたって修正し用語を統一。
* PC Fan Speed ★[FanCtrl](https://github.com/lich426/FanCtrl)
* Password Generator [Password Tech](https://github.com/cthoeing/passwordtech)（全訳）日本語ファイルは別途ダウンロード
* Music Player Desktop [harmonoid](https://github.com/harmonoid/harmonoid) （見直し、少し翻訳追加）YouTube/YouTube Musicの再生にも対応
* YouTube Account Playlist for AIMP (AIMP is a music player) [AIMPYouTube](https://github.com/AdrianEddy/AIMPYouTube)（全訳）[AIMPSoundcloud](https://github.com/AdrianEddy/AIMPSoundcloud)は別の方が翻訳済み

##### yt-dlp frontend
yt-dlp は膨大な動画サイトに対応したダウンロードツールでコマンドラインでの利用なので、利用を簡単にする下記のようなGUIフロントエンドがある。 Mac用のyt-dllp系は英語のみの[Stacher](https://stacher.io/)もある
* yt-dlp Windows [youtube-dl-gui](https://github.com/murrty/youtube-dl-gui) murrty作（追加翻訳※）
* yt-dlp Windows [yt-dlp-gui](https://github.com/kannagi0303/yt-dlp-gui) カンナギ作（全訳）
* yt-dlp Windows [youtube-DLG](https://github.com/oleksis/youtube-dl-gui) (oleksis作、別のyoutube-dl-gui) / [yt-dlg](https://github.com/yt-dlg/yt-dlg)（追加翻訳※）
* yt-dlp Windows [Vividl](https://github.com/Bluegrams/Vividl)（全訳）

#### YouTube
* Skip YouTube AD scene ★[SponsorBlock](https://github.com/ajayyy/SponsorBlock) + [DeArrow](https://dearrow.ajay.app/)（全体の翻訳修正）[#1696](https://github.com/ajayyy/SponsorBlock/issues/1696) でまず機械翻訳ぎみにロックされていた翻訳を解除
* YouTube Viewer/Downloader desktop △まだ開発段階 [PsTube](https://github.com/prateekmedia/pstube) （主に見直し）[Beta版](https://github.com/prateekmedia/pstube/releases/continuous)

#### YouTube Frontend
##### Online
Online YouTube Frontend: 広告を飛ばす YouTube ビューアーのオンライン版で、2023年6月にYouTubeが対策開始。それ以降つながりにくく、動くインスタンス（サーバー）を探せばいけるが、かなり使いにくくなった。
* Invidious （全体の翻訳修正）https://api.invidious.io/
* Piped （全体の翻訳修正）https://piped.video/ / [インスタンス](https://github.com/TeamPiped/documentation/blob/main/content/docs/public-instances/index.md)
  * [Piped-Material](https://github.com/mmjee/Piped-Material) （全訳） https://piped-material.১.net/ Piped 経由で取得する
  * Online YouTube Music frontend [HyperPipe](https://codeberg.org/Hyperpipe/Hyperpipe) （全訳）https://hyperpipe.surge.sh/ Piped 経由で音楽用
  * Online music streaming for YouTube [holoplay-pwa](https://github.com/stephane-r/holoplay-pwa) （全訳）https://app.holoplay.io/ Invidious 経由で音楽用

##### Mobile
* YouTube / YT Music client for Android [LibreTube](https://github.com/libre-tube/LibreTube) （修正と残り翻訳）Piped経由・経由なしも可能
* YouTube for Android [clipious](https://github.com/lamarios/clipious) （全体の翻訳修正）Invidious経由・上記理由でエラー多発傾向。[2025年4月には開発が停滞しているので後継者を探している](https://github.com/lamarios/clipious/issues/682)
* YouTube client for Apple (広告飛ばし有) [yattee](https://github.com/yattee/yattee) （全訳、iOSで検証。Macはないので未検証、誤訳あれば修正求む）・Invidious/Pipedなのでエラー多発傾向

「yatteeの使い方」としては、設定の「場所」にインスタンスのAPIを登録。Pipedならここ[Piped Instances](https://github.com/TeamPiped/Piped/wiki/Instances)。または次のマニフェストを追加 https://r.yattee.stream/manifest-invidious-piped.json
* 使い方の詳細 [Watch YouTube Ad-Free and with SponsorBlock on iOS, iPadOS, tvOS and macOS with Privacy-Friendly App Yattee!](https://www.reddit.com/r/ios/comments/13b9hgs/watch_youtube_adfree_and_with_sponsorblock_on_ios/) (reddit)

#### Music streaming
* Music Player for streaming service for Desktop/Android ★[SpoTube](https://github.com/KRTirtho/spotube) （全訳）Spotifyのリストの曲をYouTubeで探している様子 [ベータ版の場所は少し下にある] dev brancheに多言語化があった。2025年に再開発中。(https://github.com/KRTirtho/spotube/releases/tag/nightly) <!--最大N個(空白消し)、N局を消去します（空白不要）、N曲を系（後ろに移動）、いいねの曲はSpotifyで「お気に入りの曲」-->
* Music Player for streaming service Desktop (広告飛ばし有) [nuclear](https://github.com/nukeop/nuclear) （見直し、少し翻訳追加）ラジオ機能あり（適当に色々流す） YouTube SoundCloud Bandcamp Last.fm / 読み込みが遅い場合 Invidious のインスタンスを変更しよう
* Music Player for streaming service Desktop [Moosync](https://github.com/Moosync/Moosync) （見直し、翻訳追加）Youtube Spotify Last.fm
* Spotify patcher [SpotX](https://github.com/amd64fox/SpotX)（全訳）

##### Andoroid
* YouTube Music client Android ★[Harmony-Music](https://github.com/anandnet/Harmony-Music) （全訳）ラジオ機能あり Pipedで再生リストを同期可能
* YouTube Music client Android [InnerTune](https://github.com/z-huang/InnerTune) （少し調整）開発はされているが2025年5月時点で動かず、下記OuterTuneも後継アプリ
* YouTube client for Android [SongTube-App](https://github.com/SongTube/SongTube-App) （翻訳残りのうち8割くらいをザっと翻訳）これは文字列だけを見たのでほかより翻訳精度が低い・まったく使っていない
* YouTube Music client Android ~~[BlackHole](https://github.com/Sangwan5688/BlackHole)~~ 消滅

##### Linux
* YouTube Client for Linux [PlasmaTube](https://apps.kde.org/plasmatube/) （ほぼ全訳）まだ機能が少ないがKDEなので期待。Invidiousなどを経由するため2025年には全然使えなくなった。
* YouTube Music client for Linux ★[AudioTube](https://apps.kde.org/audiotube/) （ほぼ全訳）
* YouTube Music client for Linux [Monophony](https://gitlab.com/zehkira/monophony)（全訳）
* YouTube Music client for Linux [muzika](https://github.com/vixalien/muzika)（全訳）起動できず翻訳精度不明

### 2024
* YouTube client Android [FluxTube](https://github.com/mu-fazil-vk/FluxTube)（全訳）△開発版 Invidious経由
* YouTube and YouTube Music client for music Android [SimpMusic](https://github.com/maxrave-dev/SimpMusic) （調整だが機械翻訳？が多くて手間はかかった） 動画再生も可能 快適に使うにはログインが必要な様子
* YouTube client for music Android [Musify](https://github.com/gokadzev/Musify) （全訳）まだ開発段階だがいい感じでは使える
* YouTube music client Android ~~[RiMusic](https://github.com/fast4x/RiMusic)~~（追加翻訳）中止された。ViMusic後継？有望なアプリだったが元の英語の意味がわかりにくかったり、開発者が意思疎通できず翻訳文字列を変更できないという問題を抱えダメ
* YouTube Music client Win/Linux/Android [SpMp](https://github.com/toasterofbread/spmp/) （第一段階の修正済み・また後日第二弾）ふりがな付きで歌詞を表示。イギリス系日本人ということで不自然な日本語すこし。YouTube規制強化で開発停滞？
* YouTube subscription list viewer Linux [Pipeline](https://flathub.org/ja/apps/de.schmidhuberj.tubefeeder) （翻訳追加）
* Music player Android [Fossify Music Player](https://github.com/FossifyOrg/Music-Player) （調整）開発者が機械翻訳を入れてあった感じ・起動していないソフト・簡単に調整しただけ

### 2025
* Multi ISO boot loader ★[Ventoy](https://github.com/ventoy/Ventoy) - まだ採用待ち: [過剰に日本語を当てたブートメニューの改善](https://github.com/ventoy/Ventoy/pull/2927/files)、[それが改善されたが過剰に音訳されたアプリの改善と文の短縮化](https://github.com/ventoy/Ventoy/pull/2881/files)
* Doujinshi online viewer [Violet](https://github.com/project-violet/violet) と Pupil を改善。Violet 1.32.2は動かなさそう。Pupilは開発段階の感じ
* File sharing between desktop/mobile https://pairdrop.net/ 少しの文字列でモバイル用に文字数を減らす調整 [Windows同士だと内蔵の近距離共有あり](https://pc.watch.impress.co.jp/docs/topic/feature/2012680.html) / Apple端末なら内蔵のAirDrop / デスクトップ同士なら私が翻訳した[BeeBeep](https://konkatsu-ane.com/ibj-nenreisa/)も
* YouTube client for Win/Mac/Linux/Android ★[Materialious](https://github.com/Materialious/Materialious) (全訳) grayjay とでWindows用のYouTubeを見るアプリが出てきたのはいい感じ。オンラインではなくアプリ版を使うと、エラー時も直接接続してくれてエラー回避して見れる
* YouTube client Android [SkyTube](https://github.com/SkyTubeTeam/SkyTube)（だいぶ調整）古いアプリの翻訳を見直し（2025年8月以降の更新で適用かと）
* YouTube Music client Android ★[OuterTune](https://github.com/OuterTune/OuterTune)（だいぶ調整）InnerTune後継
* ★[MultiTimer for Android](https://play.google.com/store/apps/details?id=com.persapps.multitimer) / ★[MultiTimer for Apple](https://apps.apple.com/app/multitimer-multiple-timers/id973421278) (全訳) 広告もなく使いやすさ・デザインも秀逸
* Ram Disk for Windows [AIM Toolkit](https://sourceforge.net/projects/aim-toolkit/) (全訳) / [
ImDisk Toolkit](https://sourceforge.net/projects/imdisk-toolkit/) も翻訳したけど開発停止しているので反映されるかは不明。[AIMの方は速度が低すぎる](https://github.com/maboroshin/Windows-Install/wiki/Ram%E3%83%87%E3%82%A3%E3%82%B9%E3%82%AF%E3%81%AE%E4%B8%80%E8%A6%A7)。（ここにImDisk Toolkitの手動の日本語化方法も記載）
* Ram Disk for Mac [imothee/tmpdisk](https://github.com/imothee/tmpdisk) （全訳）見つけたのでMacのもやっといたけど、アプリなしでも簡単に作れるみたい。
* Windows [Shell](https://github.com/moudey/Shell)（全訳）右クリックメニュー強化 しかし[更新履歴](https://nilesoft.org/download/changes)見たら2023年で更新止まっている<!--怪しいと検出される：[ベータ版の自動リリース](https://github.com/moudey/Shell/actions/workflows/build.yml)から、最近の緑マークのリンクをどれかクリックし、下部の shell-x64 (64bitなら) をクリックしZIPをダウンロード-->

## 翻訳候補
* YouTube and multi sources client ★ **[grayjay-android](https://github.com/futo-org/grayjay-android)** - 開発者によりほぼ翻訳済み。YouTubeを見るアプリとしてAndroid版で登場し、英語だが[Windows/Linux/MacOS](https://grayjay.app/desktop/)版も登場し期待大。特にWindows用アプリは少ないので

### 多言語化待ち
* YouTube Music client [Syncara](https://github.com/khaled-0/Syncara)
* 最近動作しない Online YouTube & Music [Beatbump](https://github.com/snuffyDev/Beatbump) - https://beatbump.io/ インストール不要で、スマホでもいけるし音楽聞くのに一番使ってる推し（だったが2023年半ばから動作しない）。<!--改造中でiOSでは数分の曲間になる。-->issue  [#128](https://github.com/snuffyDev/Beatbump/issues/128) に多言語化の質問あり、返答なし。
  * [giwty/Beatbump](https://github.com/giwty/Beatbump) : [2024年末に別の人がバグ修正した](https://github.com/snuffyDev/Beatbump/issues/233#issuecomment-2425556110)が自分でサーバーを作ってという感じ
* YouTube client [NewFlow](https://github.com/malisipi/NewFlow) - いい感じだが、開発初期状態のまま開発中止か。
* Online reddit [troddit](https://github.com/burhan-syed/troddit) - https://www.troddit.com/
<!--* 消滅 ~~Online YouTube https://tunezeal.com/ 日本語で検索すると結果が変なことも~~-->

## Youtube クライアントまとめ記事
以下に大きく分かれる。YouTubeクライアントのデスクトップ用、そのオンライン版、そのAndroid版、YouTube-DL系ダウンローダー。AndroidについてHiSubway氏による翻訳が精力的。
* [非公式YouTubeクライアント全部教えます](https://hisubway.online/blog/youtube_client/) (HiSubway, 2022/05) 対応OSが分かりやすい
* [YouTubeクライアントの歴史、youtube-dlからReVancedまで](https://hisubway.online/blog/complete_history_of_youtube_clients/) (HiSubway, 2022/11)
* [mendel5/alternative-front-ends](https://github.com/mendel5/alternative-front-ends)
* [coffeerhyder/YouTube-alternative-Clients-and-Frontends-overview](https://github.com/coffeerhyder/YouTube-alternative-Clients-and-Frontends-overview) また多くのサービス代替用。対応OSが分かりにくいので、他記事で覚えるとよし。
* [YouTube Vanced Alternatives](https://www.reddit.com/r/AfterVanced/comments/tigkow/youtube_vanced_alternatives/), reddit
* [YouTube Music Vanced Alternatives](https://www.reddit.com/r/AfterVanced/comments/tiqzon/youtube_music_vanced_alternatives/), reddit
* [Gui for youtube-dl](https://www.reddit.com/r/youtubedl/wiki/info-guis/#wiki_youtube-dl-gui_by_mrs0m30n3), reddit wiki

## Windows 内蔵のクリップボード履歴ツール
2018年のWindows 10から「クリップボード履歴」が使える。
* 設定 - システム - クリップボード - クリップボードの履歴 - オン - Win キー + V

これがグレーアウトしている場合: ローカル グループ ポリシー エディター （Win + R キーを押し gpedit.msc を起動 ）で、
「コンピューターの構成 - 管理用テンプレート - システム - OSポリシー - クリップボード履歴を許可する」を「無効」にしOK。「未構成」に戻しOK。[この情報源](https://support.microsoft.com/ja-jp/windows/%E3%82%AF%E3%83%AA%E3%83%83%E3%83%97%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E4%BD%BF%E7%94%A8-30375039-ce71-9fe4-5b30-21b7aab6b13f)

うーん、それでも使えるようにならない・・新たにインストールしたWin10では使えた。