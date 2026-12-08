# homebrew-tap

ターミナルで使う自作ツールの Homebrew の cask です。macOS と Linux、amd64 と arm64 に対応しています。

[English](README.md)

## ツール

| ツール | できること | 入れ方 |
| --- | --- | --- |
| [asagao](https://github.com/amasok/asagao) | Asana をターミナルで。速いオフラインのキャッシュに、TUI・CLI・AI エージェント向けの MCP サーバーが付きます。 | `brew install amasok/tap/asagao` |
| [yugao](https://github.com/amasok/yugao) | GitHub の PR のレビューをターミナルで (TUI・CLI・MCP)。エージェントと手元でレビューし、自分が認めたものだけを送ります。 | `brew install amasok/tap/yugao` |

版を上げるときは `brew upgrade <ツール>` です。Homebrew が tap を信用していないと断るときは、`brew trust --cask amasok/tap/<ツール>` をしてから入れ直します。

設定のしかたや、リリースのバイナリの確かめ方は、各ツールの README にあります。

## formula ではなく cask にしている理由

コマンドラインのツールなので、ふつうなら formula を使います。cask にしているのは、作り方と配り方のためです。

- **ビルド済みのバイナリを配っている。** 各ツールのリリースのワークフローが [GoReleaser](https://goreleaser.com/) でバイナリを作り、GitHub のリリースに載せています。Homebrew の formula はソースからビルドするためのもので、誰かがビルドしたバイナリを入れるなら cask が合っています。入れるのは数秒で済み、Go も要りません。
- **GoReleaser が cask を書くようになった。** GoReleaser は v2.10 で formula を書く `brews` を非推奨にし、`homebrew_casks` に移しました。いまの Homebrew では、cask は Linux でも使えます。

バイナリには署名も notarization もしていません。Homebrew は cask で落としたものに quarantine の印を付けるので、そのままだと初めて動かすときに macOS の Gatekeeper が止めます。そのため、各 cask は入れたあとに quarantine の印を外しています (`postflight`)。

この tap には同じ名前の formula がないので、`--cask` を付けなくても `brew install amasok/tap/<ツール>` で cask が入ります。

## cask の更新

ツールのリポジトリに `v*` のタグを push すると、そのリリースのワークフローが、ここの `Casks/<ツール>.rb` を書き換えます。cask は手で書き換えないでください。プレリリースのタグ (`v0.2.0-rc.1` など) では書き換えません。
