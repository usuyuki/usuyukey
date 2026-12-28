# usuyukey の本番への自動デプロイ

`usuyukey-master@v13` に push すると `.github/workflows/docker-usuyukey-master.yml` がイメージをビルドし、続けて本番サーバー（`192.168.37.111`、LAN 内のみ）にデプロイする。

```
GitHub Actions ─(Tailscale / OIDC)→ サブネットルーター ─(LAN)→ 本番サーバーで infra/prod/deploy.sh
```

| 項目 | 内容 |
|---|---|
| Tailscale の認証 | OIDC（Workload identity federation）。長期間有効なキーを GitHub に置かない |
| 届く範囲 | Tailscale のアクセス制御により、`tag:ci-usuyukey` は本番サーバーの 22 番ポートだけ |
| SSH 鍵の権限 | `authorized_keys` の `restrict,command=` により `infra/prod/deploy.sh` の実行だけ |
| デプロイの処理 | `git pull` → `docker compose pull` → `docker compose up -d --remove-orphans` |

DB の migration はコンテナの起動時に自動で実行される。デプロイのジョブは起動までは待たないため、migration の失敗は Actions に出ない。

## 初回設定

1. Tailscale の [Access controls](https://console.tailscale.com/admin/acls) で `tagOwners` に `tag:ci-usuyukey` を足し、`grants` に次を足す

   ```json
   { "src": ["tag:ci-usuyukey"], "dst": ["192.168.37.111"], "ip": ["tcp:22"] }
   ```

2. Tailscale の [Trust credentials](https://console.tailscale.com/admin/settings/trust-credentials) で OpenID Connect の認証情報を作る

   | 項目 | 値 |
   |---|---|
   | Issuer | GitHub |
   | Subject | `repo:usuyuki/usuyukey:environment:production` |
   | Scope | Keys → Auth Keys の Write |
   | Tags | `tag:ci-usuyukey` |

3. GitHub に `production` environment を作り、`usuyukey-master@v13` からしか使えないようにして secrets を登録する

   | secret | 値 |
   |---|---|
   | `TS_OAUTH_CLIENT_ID` / `TS_AUDIENCE` | 2 で表示された Client ID / Audience |
   | `DEPLOY_SSH_KEY` | このリポジトリ専用に作った SSH 秘密鍵 |
   | `DEPLOY_KNOWN_HOSTS` | `ssh-keyscan -t ed25519 192.168.37.111` の出力 |

4. 本番サーバーの `authorized_keys` に公開鍵を1行で足す

   ```
   restrict,command="<リポジトリのパス>/infra/prod/deploy.sh" ssh-ed25519 AAAA... usuyukey-deploy
   ```

5. 本番サーバーの compose ファイルで `web` のイメージが `ghcr.io/usuyuki/usuyukey:latest` になっていることと、使う環境変数がリポジトリ直下の `.env` にあることを確かめる

## 自動では行われないこと

`compose_example.yml` や `.config/` の例が変わったときの、本番の compose ファイルと設定への反映。リリースの取り込みで必要になったら、マージ前に行う。

## 失敗したとき

Actions の画面で失敗したジョブを再実行するか、本番サーバーで `infra/prod/deploy.sh` を直接実行する。
