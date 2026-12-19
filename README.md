# LineDriveR

**雨の峠を抜けたら、次はどこへ行こう。**

光の線で描いた10コースを、7台の運転席から自由に走るWindows用ドライブゲームです。制限時間もゴールもありません。

**[Windows 64bit版をダウンロード（v0.1.6・ZIP・約350 KiB）](https://github.com/mezon-web/LineDriveR-Releases/releases/download/v0.1.6/LineDriveR-v0.1.6-win-x64.zip)**　｜　[遊び方](遊び方.md)　｜　[SHA-256](https://github.com/mezon-web/LineDriveR-Releases/releases/download/v0.1.6/LineDriveR-v0.1.6-win-x64.zip.sha256)　｜　[リリース情報](https://github.com/mezon-web/LineDriveR-Releases/releases/tag/v0.1.6)

## 走行動画（38秒）

下のプレーヤーで **▶** を押すと、このページで再生できます。音が出ないときは、プレーヤーのスピーカーアイコンでミュートを解除してください。

https://github.com/user-attachments/assets/6646f363-9155-4560-9710-eac39cde8d99

田園地帯で6台を追い抜き、雨の峠へ。17秒からは都市高速の分岐を左に取り、湾岸線の吊り橋へ向かいます。

[動画を保存する（MP4・約27 MiB）](https://github.com/mezon-web/LineDriveR-Releases/releases/download/v0.1.6/LineDriveR-v0.1.6-drive.mp4)

<details>
<summary>無音のダイジェストを見る（約9秒）</summary>

![田園地帯、雨の峠、湾岸線、近未来都市を走る運転席視点の映像](images/drive.webp)

</details>

## 最初のドライブ

ZIPをすべて展開し、`LineDriveR.exe` を起動してください。最初は雨の夜の峠道。**Enter** で走行を始め、**W** で加速、**A・D** でハンドルを切り、**S** でブレーキをかけます。マウスやXInputゲームパッドでも運転できます。

Windows x64とOpenGL 3.3以上に対応したグラフィックスドライバーが必要です。インストールやプレイ中のネット接続は不要です。

## テールランプを追いかけて

夕日に向かって海岸線を走るスポーツカー。夜のビル街では、路面に赤い光が映ります。一般車がウインカーを出したら、車線変更の合図です。

| 夕暮れの海岸線 | ネオンの下を走る近未来都市 |
| :---: | :---: |
| [![海沿いの道で丸いテールランプを光らせるスポーツカー](images/small/sunset.webp)](images/sunset.webp) | [![ビル街で一般車のテールランプが路面に反射する様子](images/small/neon.webp)](images/neon.webp) |

この2枚はゲーム内の一般車を紹介用の車外カメラで撮影しました。プレイ中は運転席視点です。静止画を選ぶと拡大できます。

## 7台、どの車で出発する？

[![FEATHER 16からION Eまで、7台のシルエットと最高速度の一覧](images/small/lineup.webp)](images/lineup.webp)

丸い計器の **CLASSIC 73**、高回転まで伸びる **APEX V10**、変速のない電気自動車 **ION E**。同じ道を走っても、目の前の計器や駆動音が変わります。

**Esc** で一時停止すると、道路の向きに合わせて進行方向を補う「道路追従補正」を10％刻みで調整できます。初期値は50％。0％ではハンドルを中央に戻すと、そのとき車が向いている方向に直進します。

## 分岐をつないで、全10コースを一周

都市高速の分岐は、左が湾岸線、右が峠道。車載ナビと頭上の標識を見て、行きたい側の車線へ移ってください。左を選び続けると、次の10コースを順に一周できます。

| 01　都市高速・雨の分岐 | 02　湾岸線・港を渡る吊り橋 |
| :---: | :---: |
| [![都市高速の分岐で左右の行き先を示す標識とナビ](images/small/metro.webp)](images/metro.png) | [![湾岸線の橋を渡るAPEX V10の運転席](images/small/bay.webp)](images/bay.webp) |
| **03　海岸線・夕日に向かって** | **04　田園地帯・月明かりの家並み** |
| [![海に沈む夕日とFEATHER 16の計器](images/small/coast.webp)](images/coast.png) | [![切妻屋根の家が並ぶ田園地帯とCLASSIC 73の計器](images/small/country.webp)](images/country.webp) |
| **05　森林道路・朝もやの中へ** | **06　峠道・雨のカーブ** |
| [![霧に包まれた朝の森林道路](images/small/forest.webp)](images/forest.webp) | [![ワイパー越しに見る雨の峠道](images/small/pass.webp)](images/pass.png) |
| **07　雪山・雪をかき分けて** | **08　高原・風車の立つ丘** |
| [![雪の中を進むGRAVEL RSの運転席](images/small/alpine.webp)](images/alpine.png) | [![夜の高原で道の先に見える風車](images/small/highland.webp)](images/highland.webp) |
| **09　砂漠・夕暮れの岩山** | **10　近未来都市・光の回廊** |
| [![夕日に染まる砂漠の岩山とデジタル計器](images/small/desert.webp)](images/desert.webp) | [![近未来都市を走るION Eのモーター回転計](images/small/nova.webp)](images/nova.png) |

**F2** で天候、**F3** で時間帯、**F4** で交通量を切り替えられます。雨や雪ではタイヤが滑りやすくなるので、ブレーキは少し早めに。

[操作方法・車種・分岐一覧を見る](遊び方.md)　｜　[リリース一覧](https://github.com/mezon-web/LineDriveR-Releases/releases)

Created by Mezon-R　© 2026 Mezon-R
