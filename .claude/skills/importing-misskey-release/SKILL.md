---
name: importing-misskey-release
description: Use when importing the latest Misskey (misskey-dev/misskey) release into usuyukey. Checks the release notes for work other than merging code, opens and merges the PR from misskey-dev:master into misskey-dev-master, then the PR from misskey-dev-master into usuyukey-master@v13, waits for the Docker image CI and the production deploy, and reports. Triggers on "最新リリースを取り込んで", "Misskey のアップデートを反映", "2026.12.0 を取り込む", "upstream を取り込む", "import misskey release".
---

# importing-misskey-release

misskey-dev/misskey の最新リリースを usuyukey (usuyuki/usuyukey) に取り込む手順。
ブランチは次の順に流れる。

| ブランチ | 役割 |
| --- | --- |
| `misskey-dev:master` | 本家のリリース |
| `misskey-dev-master` | 本家 master の写し。usuyukey 独自の変更は入れない |
| `usuyukey-master@v13` | usuyukey の本番。push で [docker-usuyukey-master.yml](../../../.github/workflows/docker-usuyukey-master.yml) が image を作り、本番に自動デプロイする ([DEPLOY.md](../../../DEPLOY.md)) |

このスキルの呼び出しを、手順 2・3 の PR 作成とマージの許可とみなす。
ただしコンフリクトや CI の失敗が出たら、そこで止めてユーザーに状況を伝える。

## 0. 取り込むバージョンを決める

```bash
gh release view -R misskey-dev/misskey --json tagName,publishedAt -q '.tagName'
gh api 'repos/usuyuki/usuyukey/contents/package.json?ref=misskey-dev-master' -q .content | base64 -d | grep '"version"'
```

- 1 行目が最新リリース (例: `2026.12.0`)、2 行目が取り込み済みのバージョン
- 同じなら取り込むものはないので、そう伝えて終える
- 間のリリースが複数あるときは `gh release list -R misskey-dev/misskey -L 10` で一覧を出し、手順 1 は飛ばしたリリースもすべて確認する

## 1. コードのマージ以外に必要な作業を調べる

次の 2 つを見て、取り込み済みのバージョンより新しいリリースすべてについて確認する。

- https://misskey-hub.net/ja/docs/releases/ (web-fetch で読む)
- `gh release view <tag> -R misskey-dev/misskey --json body -q .body`

特に次を拾う。

| 観点 | 例 |
| --- | --- |
| リリースノートの `Note` 欄 | 設定項目の追加・必須化、移行手順 |
| 実行環境のバージョン要件 | Node.js / PostgreSQL / Redis の最低バージョン |
| 設定ファイルの変更 | `.config/example.yml`・`.config/docker_example.yml`・`.config/docker_example.env` の差分 |
| コンテナ構成の変更 | `compose_example.yml`・`Dockerfile` の差分 |
| 時間のかかる migration | リリースノートで「アップデートに時間がかかる」とあるもの |

設定ファイル・コンテナ構成の差分は次で確かめる (`<前>` は取り込み済みのタグ)。

```bash
gh api 'repos/misskey-dev/misskey/compare/<前>...<最新>' -q '.files[].filename' | grep -E '^(\.config/|compose_example\.yml|Dockerfile)'
```

該当したファイルは `gh api 'repos/misskey-dev/misskey/compare/<前>...<最新>' -q '.files[] | select(.filename=="<ファイル>") | .patch'` で中身を見る。
結果は「必要な作業」の一覧として控える。
手順 3 でマージすると本番に自動デプロイされ、migration も実行される。必要な作業があるときは手順 2 まで進め、**手順 3 の前に一覧をユーザーに出し、作業が済んだと返事をもらってから**マージする。なければそのまま進む。

## 2. 本家 master を misskey-dev-master に取り込む

```bash
gh pr create -R usuyuki/usuyukey --base misskey-dev-master --head misskey-dev:master --no-maintainer-edit --title "<最新>の取り込み" --body "misskey-dev/misskey <最新> を取り込む。"
gh pr view <番号> -R usuyuki/usuyukey --json mergeable,mergeStateStatus
gh pr merge <番号> -R usuyuki/usuyukey --merge
```

- タイトルは `2026.12.0の取り込み` の形にする
- 本家のブランチには編集権限を付けられないため `--no-maintainer-edit` を付ける。付けないと `Fork collab can't be granted` で作成に失敗する
- これまでの取り込み PR はマージコミットで入れているので `--merge` を使う
- 本家でテスト済みのため CI の完了は待たずにマージする (これまでの取り込み PR も同じ)。手順 2・3 とも、CI の失敗が既に出ているときだけ止める
- `mergeable` が `CONFLICTING` ならマージせず止める。`misskey-dev-master` に本家以外の変更が入っている可能性がある

## 3. misskey-dev-master を usuyukey-master@v13 に反映する

```bash
gh pr create -R usuyuki/usuyukey --base 'usuyukey-master@v13' --head misskey-dev-master --title "<最新>の反映" --body "misskey-dev-master (<最新>) を usuyukey-master@v13 に反映する。"
gh pr view <番号> -R usuyuki/usuyukey --json mergeable,mergeStateStatus
gh pr merge <番号> -R usuyuki/usuyukey --merge
```

- タイトルは `2026.12.0の反映` の形にする
- `usuyukey-master@v13` には usuyukey 独自の変更があるため、コンフリクトしたらマージせず、競合しているファイルを示してユーザーに解消方法を相談する
- `mergeable` が `UNKNOWN` のときは数秒おいて取り直す

## 4. image のビルドと本番へのデプロイを待って報告する

マージで `usuyukey-master@v13` に push され、`Publish Docker image (usuyukey-master@v13)` が image のビルドと本番へのデプロイを行う。
マージコミットの SHA に対応する run を探し、完了まで待つ。

```bash
gh run list -R usuyuki/usuyukey -w docker-usuyukey-master.yml -b 'usuyukey-master@v13' -L 3 --json databaseId,headSha,status,conclusion
gh run watch <databaseId> -R usuyuki/usuyukey --exit-status
```

- `gh run watch` は Bash の `run_in_background` で実行し、終わったら再開する (ビルドは数十分かかる)
- run がまだ現れないときは少し待って `gh run list` を取り直す

完了したら次をまとめてユーザーに伝える。

1. image のビルドとデプロイの結果 (成功・失敗と run の URL)。migration はコンテナの起動時に動き、その失敗は run に出ないため、usuyukey を開いて動作を確かめるようユーザーに伝える
2. 手順 2・3 の PR の URL
3. 手順 1 で見つけた、コードのマージ以外に必要な作業と、その対応状況 (表にする。なければ「なし」と書く)
