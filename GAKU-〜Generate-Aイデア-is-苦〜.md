# GYMLABO ハッカソン
- テーマ  
「**学**」
- 日程  
2023-03-27（月）10:00 - 2023-03-28（火）17:00 JST
- 場所  
[GYMLABO](https://www.gymlabo.kyutech.jp/)：〒804-8550 北九州市戸畑区仙水町1番1号  
（[アクセス in 九工大サイト](https://www.kyutech.ac.jp/information/map/tobata.html), [GoogleMap 九州工業大学 戸畑キャンパス](https://www.google.co.jp/maps/place/%E4%B9%9D%E5%B7%9E%E5%B7%A5%E6%A5%AD%E5%A4%A7%E5%AD%A6+%E6%88%B8%E7%95%91%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%91%E3%82%B9/@33.8937158,130.8382647,17z/data=!4m10!1m2!2m1!1zODA0LTg1NTAg5YyX5Lmd5bee5biC5oi455WR5Yy65LuZ5rC055S6MeeVqjHlj7c!3m6!1s0x3543b880c54d9fbf:0x81a7235c1718eb15!8m2!3d33.8924451!4d130.8402662!15sCi84MDQtODU1MCDljJfkuZ3lt57luILmiLjnlZHljLrku5nmsLTnlLox55WqMeWPt1o6Ijg4MDQgODU1MCDljJfkuZ3lt54g5biCIOaIuOeVkSDljLog5LuZ5rC0IOeUuiAxIOeVqiAxIOWPt5IBEXB1YmxpY191bml2ZXJzaXR54AEA!16zL20vMDRoeTUy?hl=ja)）

https://hackz-community.doorkeeper.jp/events/152011

# 要件定義
## 概要
- ハッカソンでどんなアプリを作成するか支援してくれるWebアプリ.
- 作りたいものやユーザーの技術スタック等から質疑応答形式で作成物を決定. 
 仕様や要件をまとめたREADME用のマークダウン文章とCI/CD用のyamlファイルを出力する.
- DBにデータは保持せず, `質疑応答→作成物の決定` までの1フローで完結できるようにする.

## アプリ使用の流れ

```mermaid
sequenceDiagram
    autonumber
    actor user as ユーザー
    participant front as Webページ
    participant back as サーバー側
    participant ai as Chat GPT
    user->>front: Topページアクセス
    user->>front: SelectページにRequest
    front->>user: 選択肢表示
    user->>front: 選択する
    front->>back: 選択結果を送信する
    front->>user: 生成中画面表示
    back->>ai: アイデア候補一覧を要求
    ai->>back: 返却
    back->>front: 返却
    front->>user: 一覧表示（結果画面）
    user->>front: 一覧の中からアイデアを選択
    front->>back: アイデアのREADME生成要求
    front->>user: ローディング中
    back->>ai: 生成要求
    ai->>back: 返却
    back->>front: 返却
    front->>user: ローディング画面からREADMEモーダルを表示へ
```

1. ページにアクセス
2. アプリからの質問
3. AIへリクエスト→レスポンスを受け取る

2~3 を繰り返して作成物と要件を定義していく

4. 結果(作成物概要・使用技術 etc...)を表示, README用md文とCI/CD用yaml文を出力
5. 終了


### ユーザーから受け取る内容
- ユーザーがハッカソンで使いたい技術
- ChatGPTによるアイデア5つのうち、ユーザーが選んだ1つの要素(アプリのタイトルと概要が記述されている)
- 

### アプリ側の出力
- JSON形式になっているアプリのタイトルと概要が一つの要素で。これが5つ入っている配列。
- ユーザーが選んだ1つの要素に対応する、以下の項目が含まれている1000文字程度のREADME
   - アプリ名
   - アプリ概要(100文字以上)
   - 使用技術(詳細に)
   - シーケンス図(mermaidを用いて)
   - 使用技術のインストール方法(初心者にも分かりやすく段階を踏んで)
   - アプリの使い方
- 

## APIエンドポイントの概要(バックエンド)
- 
- 
- 

## ページの概要(フロントエンド)
- homeページ
- 選択ページ
- (ロード中の表示)
- 出力ページ
- (提案モーダル)

## UIデザイン
https://www.figma.com/file/Vi7ccqjFMnrogugLnpASyP/%E7%84%A1%E9%A1%8C?node-id=0%3A1&t=5ATHFLgZnYfCAHqj-1
# 開発環境
- スタイル
  - Agile  
    1スプリング2時間 (2時間に1回進捗共有会議をしたい)
- 開発ツール
   - Git
   - GitHub
- 開発環境
   - GitHub CodeSpaces

# 使用技術
- インフラ
   - Azure
- フロント
   - Next(SSRは使わないで... CSR or SSG)
- サーバー
   - hogehoge
- AI
   - Azure Cognitive Services Language Understanding(多分これ使う)

# メンバーの役割
- 稲(INA)
   - PM,インフラ
- 柊(SHU)
   - フロント
- 永(EI)
   - フロント
- 陽(YOU)
   - フロント, サーバー
- 隆(RYU)
   - サーバー