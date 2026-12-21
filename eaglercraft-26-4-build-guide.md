# Eaglercraft 26.4相当のクライアントを自分でビルドする手順

この手順は、公開ソースの **Incari Client** を使って、各自の環境でMinecraft 26.4向けのブラウザ版をビルドするための案内です。ビルド済みHTMLやMinecraftのゲーム資産は、このリポジトリでは配布しません。Minecraft: Java Editionの正規ライセンスを持つ本人が、自分の環境で実行してください。

## 1. 必要な環境

- Git
- JDK 25以上
- Node.js 24以上とnpm
- 公式Minecraftサーバーからダウンロードできるネットワーク環境
- ビルド用に約20GB以上の空きメモリ・ストレージ

IncariのREADMEが更新される可能性があるため、必要なバージョンは必ず[公式リポジトリ](https://github.com/incari-client/incari-client)のREADMEでも確認してください。

## 2. ソースを取得する

```bash
git clone https://github.com/incari-client/incari-client.git
cd incari-client
```

## 3. 26.4用の作業ツリーを準備する

IncariのビルドCLIを使って、公式サーバーから必要なMinecraft 26.4のデータを取得し、ローカルの作業ツリーを生成します。

```bash
./incari setup
```

Windowsでは次の形式を使います。

```powershell
.\\incari.cmd setup
```

この処理は、公式のゲームデータをダウンロードしてデコンパイルし、Incariのパッチを適用します。途中でライセンスやログインを求められた場合は、自分のMinecraftアカウントで正規に認証してください。

## 4. 音声・言語アセットを取得する

一度だけ、必要なアセットを取得します。ダウンロード量は大きくなる場合があります。

```bash
./incari assets
```

## 5. 依存関係をインストールする

```bash
npm ci
```

## 6. ブラウザ版をビルドする

まずTeaVMのブラウザビルドを作成します。

```bash
./gradlew :app-web:teavm
```

開発用サーバーで動作確認する場合は、別のターミナルで次を実行します。

```bash
./gradlew :app-web:serve
```

表示されたローカルURLをブラウザで開きます。コンソールに出るエラー、WebGL2対応状況、メモリ不足の有無を確認してください。

## 7. 配布せず自分用にまとめる

自分の環境で使うためのビルドを作成します。

```bash
./incari build
```

生成物はローカル環境に保存し、公開リポジトリやファイル共有サービスへアップロードしないでください。生成物にMinecraftのコード・資産が含まれる場合があるため、IncariのREADME、LICENSE、LICENSE-EXCEPTION、およびMinecraftの利用条件を確認してください。

## 8. よくある問題

### `java` が見つからない

```bash
java -version
```

でJDK 25以上が選ばれているか確認します。JREだけでなくJDKが必要です。

### Node.jsのバージョンエラー

```bash
node --version
npm --version
```

でNode.js 24以上を確認し、必要ならNode.jsのバージョン管理ツールで切り替えます。

### メモリ不足・ビルド停止

ビルドには大きなメモリを使います。他のアプリケーションを終了し、十分な空きメモリとストレージを確保してください。

### 26.4ではなく別バージョンになる

`incari.properties` と、`./incari setup` 実行時のログを確認します。公式Incariリポジトリの現在の設定が26.4を指しているか確認し、古い作業ツリーを削除してから再実行してください。

## 9. 参照先

- [Incari Client公式リポジトリ](https://github.com/incari-client/incari-client)
- [Incari README](https://github.com/incari-client/incari-client/blob/main/README.md)
- [公式Eaglercraftプレイページ](https://eaglercraft.com/play)

このガイドはビルド手順のみを説明するもので、Minecraft本体やビルド済みクライアントの再配布を許可するものではありません。
