# sovity Dataspace Portal hands-on

このリポジトリは、**Dataspace Portal を localhost で体験するための最小構成**を提供します。

## ハンズオン手順

詳細な構築・操作手順についてはNTT DATA TECHの該当記事をご覧ください。

### 補足の起動手順

- ローカル体験セット: [src/README.md](./src/README.md)

## Notes

- 検証環境として `sovity_edc` の構成を参考にしていますが、このリポジトリは独立して動かせるようにしています。

## 参考元

- [sovity/dataspace-portal v7.3.2](https://github.com/sovity/dataspace-portal/tree/v7.3.2)
- 既存のローカル検証環境 `sovity_edc` の構成（公開リポジトリとの対応は未確認）。

## 既存ソフトウェアの利用範囲

sovity提供のPortal Backend・Frontendのコンテナイメージ v7.3.2 を利用します。Keycloak 26.7.4、PostgreSQL 17、Caddy 2、OAuth2 Proxy v7.15.4、Mailpit v1.27.4も利用します。Portal本体のソースコードは本リポジトリに含めていません。

## 本リポジトリでの変更・追加内容

- `src/Docker-compose.yaml`：ローカル体験用のサービス構成、localhost公開、認証・DB・メール等の接続設定。
- `src/Caddyfile`：フロントエンドとAPIのルーティング、OAuth2 Proxyとの接続設定。
- `src/.env.example`：環境変数の設定例。

CaaS・DAPS連携は未設定であり、本番環境向けではありません。本リポジトリの構成ファイルは、既存の検証環境を参考に独自に作成したローカル体験用の資材です。Portal本体への変更は行っていません。

## ライセンス

公式Portal v7.3.2は [GNU AGPL v3](https://github.com/sovity/dataspace-portal/blob/v7.3.2/LICENSE) で提供されています。各依存ソフトウェアにはそれぞれのライセンスが適用されます。本リポジトリで独自に作成した構成ファイル（`src/Docker-compose.yaml`、`src/Caddyfile`、`src/.env.example`）は [MIT License](LICENSE) の下で提供します。第三者のソフトウェアや上流由来の資材にはMIT Licenseを適用せず、それぞれの元のライセンスを維持します。
