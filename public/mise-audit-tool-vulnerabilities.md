---
title: mise audit で Node.js や CLI の脆弱性を調べ、該当だけ範囲内で上げる（upgrade --vulnerable）
tags:
  - mise
  - 脆弱性
  - Node.js
  - OSv
  - Security
private: false
updated_at: '2026-11-30T22:03:24+09:00'
id: 6dcb0b8b0ea7c3554d27
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

`mise audit` は、mise.toml にあるツールの版を OSV.dev の脆弱性データベースと照合し、該当する勧告を一覧にします。`mise upgrade --vulnerable` は、該当したツールだけを mise.toml に書いた範囲の中で上げます。audit → upgrade → もう一度 audit の3つで、検出が消えるまで確かめられます。

Node.js 本体は package-lock.json に載りません。npm audit や OSV-Scanner でアプリの依存を検査していても、mise で入れた `node` や `gh`・`jq` の版そのものは照合されないまま残ります。

参考動画は記事の最後に紹介しています。

## 環境

- mise 2026.11.14（linux-arm64）・Ubuntu 26.04 LTS（aarch64）。mise でまだツールを1つも入れていない状態から始めています
- `mise audit` と `mise upgrade --vulnerable` は v2026.11.12（2026-11-21）で入ったコマンドです。`MISE_EXPERIMENTAL` は要りませんでした
- 比べたのは OSV-Scanner 2.7.1 と npm 10.9.0（mise の node 22.11.0 に同梱の物を `mise exec -- npm` で実行）
- 確認日は 2026-11-28。件数と上がった先の版は、この日の1回の実行の値です。OSV.dev のレコードや新しいリリースが増えると変わります
- macOS と CI（GitHub Actions など）では試していません。`--bump` で上げた後の node で、アプリが動くかも確かめていません

## 完成形

```bash
mise --version                        # 2026.11.12 以降か
mise audit                            # 該当があれば一覧を出して終了コード 1
mise upgrade --vulnerable --dry-run   # 上げる予定だけ見る
mise upgrade --vulnerable             # 該当したツールだけ、範囲の中で上げる
mise audit                            # 見つからなければ終了コード 0
```

設定の追加は要りません。引数を省くと、そのディレクトリの設定にあるツールがまとめて照合されます。

:::note alert
`mise upgrade --vulnerable` は、範囲の中に新しい版が無くて上げられなかったときも、警告を出して終了コード 0 で終わります。直ったかどうかは、最後の `mise audit` の終了コードで見ます。
:::

## 1. 古い node・gh・jq を入れて mise audit を打つ

`~/proj-main` を作り、わざと古い版を3つ入れて、範囲指定の mise.toml を置きます。

```bash
mkdir -p ~/proj-main && cd ~/proj-main
mise install node@22.11.0 gh@2.40.0 jq@1.7
```

```toml:~/proj-main/mise.toml
[tools]
node = "22"
gh = "2"
jq = "1"
```

`node = "22"` は「22 系のどれか」という範囲指定です。ここでは入っている 22.11.0 に解決し、新しい 22 系を取りに行くことはありませんでした。ほかの 22 系が入っている環境もあるので、audit の前に `mise ls` で解決先を見ておきます。

```bash
mise ls
```

```text:出力
gh    2.40.0   ~/proj-main/mise.toml  2
jq    1.7      ~/proj-main/mise.toml  1
node  22.11.0  ~/proj-main/mise.toml  22
```

```bash
mise audit; echo "exit=$?"
```

```text:出力（抜粋。Summary 列は途中で切っています）
node  22.11.0  CVE-2025-23084       medium  -       A vulnerability has been identif…
node  22.11.0  CVE-2025-55130       high    -       A flaw in Node.js’s Permission…
...
gh    2.40.0   GHSA-2m9h-r57g-45pj  medium  2.63.1  Downloading malicious GitHub Act…
...
gh    2.40.0   CVE-2026-64654       -       -       GitHub CLI: Terminal escape sequ…
jq    1.7      CVE-2023-50246       medium  -       jq has heap-buffer-overflow vuln…
...
jq    1.7      CVE-2026-32316       high    -       jq: Integer overflow in jvp_stri…
...
mise 48 known vulnerabilities in 3 tools. Run `mise upgrade --vulnerable` to upgrade them.
exit=1
```

列は `mise audit --help` の例の見出しどおり、Tool・Version・ID・Severity・Fixed・Summary の順です。行数は node 17・gh 10・jq 21 でした。

`Fixed` 列は、node と jq では全行 `-` です。OSV のレコードの影響範囲が `GIT` 型で、修正がコミットのハッシュで書かれているためです。mise はコミットを版として出さないので、列が空になります。上げる先の版は、次の `upgrade --vulnerable` に任せます。

1件でも見つかれば終了コード 1 で終わるので、CI のジョブはここで止められます。

## 2. upgrade --vulnerable で、該当したツールだけ範囲の中で上げる

公式ドキュメントによると、`upgrade --vulnerable` は `mise audit` と同じくインストール済みの版を OSV.dev で調べ、該当したツールだけを上げます。上げる先は設定の範囲の中で、範囲を越えるのは `--bump` を付けたときだけです。`~/proj-main` のまま続けます。

```bash
mise upgrade --vulnerable --dry-run
```

```text:出力
Would schedule node@22.11.0 for pruning after 24h
Would schedule gh@2.40.0 for pruning after 24h
Would schedule jq@1.7 for pruning after 24h
Would install node@22.23.5
Would install gh@2.106.0
Would install jq@1.8.2
```

```bash
mise upgrade --vulnerable
```

```text:出力（末尾）
Upgraded 3 tools:
  node 22.11.0 → 22.23.5
  gh 2.40.0 → 2.106.0
  jq 1.7 → 1.8.2
```

mise.toml は書き換わりません。範囲指定のまま、解決先だけが新しい版に替わります。

```bash
cat mise.toml
mise audit; echo "exit=$?"
```

```text:出力
[tools]
node = "22"
gh = "2"
jq = "1"
mise no known vulnerabilities in 3 tool versions
exit=0
```

上げる前の版は、すぐには消えません。

```bash
mise ls
```

```text:出力
gh    2.40.0 (pruned in 24h)
gh    2.106.0                  ~/proj-main/mise.toml  2
jq    1.7 (pruned in 24h)
jq    1.8.2                    ~/proj-main/mise.toml  1
node  22.11.0 (pruned in 24h)
node  22.23.5                  ~/proj-main/mise.toml  22
```

## 3. 版を固定していると警告だけ。--bump は最新の系列まで上げる

別のディレクトリ `~/proj-exact` で、`mise use` で版を固定します。mise.toml には3桁の版が書かれます。

```bash
mkdir -p ~/proj-exact && cd ~/proj-exact
mise use node@22.11.0
cat mise.toml
```

```toml:~/proj-exact/mise.toml
[tools]
node = "22.11.0"
```

```bash
mise upgrade --vulnerable; echo "exit=$?"
```

```text:出力（抜粋）
mise WARN  known vulnerabilities, but no newer version in the configured range: node@22.11.0
Run `mise upgrade --vulnerable --bump` to upgrade past the range.
exit=0
```

`"22.11.0"` と固定すると、範囲はその1版だけです。上げる先が無いので mise.toml も変わりません。

範囲を越えるのが `--bump` です。

```bash
mise upgrade --vulnerable --bump --dry-run
```

```text:出力
Would schedule node@22.11.0 for pruning after 24h
Would install node@26.13.1
Would bump node@26.13.1 in ~/proj-exact/mise.toml
```

```bash
mise upgrade --vulnerable --bump
```

```text:出力（末尾）
Upgraded 1 tool:
  node 22.11.0 → 26.13.1
```

```diff:~/proj-exact/mise.toml
-node = "22.11.0"
+node = "26.13.1"
```

2節の範囲指定では、同じ 22.11.0 が 22.23.5 に上がって検出が消えています。`--bump` はその同じ系列の修正版を選ばず、最新の 26 系へ上げて mise.toml も書き換えます。桁数は元の3桁のままでした。この後の `mise audit` は終了コード 0 です。

メジャーをまたぐので、`--bump` はアプリの動作確認とセットで使います。22 系に留めたいなら、mise.toml を `node = "22"` のような範囲指定にして、`--bump` なしで上げます。

## 4. 終了コードだけで判断できない場面

終了コード 0 でも、全部を照合して何も無かったとは限りません。1 も、勧告が見つかったときだけではありません。試した場面と出力は次のとおりです。

| 場面 | 出力 | 終了コード |
|---|---|---|
| 照合先の無いツール（zig 0.13.0） | `mise not checked, no known advisory source: zig@0.13.0` | 0 |
| レコードと名前が合わないツール（helm 3.10.0） | 何も出ない（`--json` の `vulnerabilities` も `unchecked` も空） | 0 |
| サポートの終わった版（node 18.20.8） | `mise no known vulnerabilities in 1 tool version` | 0 |
| 存在しない版を引数で指定（`mise audit node@99.0.0`） | `mise no known vulnerabilities in 1 tool version` | 0 |
| オフライン（`MISE_OFFLINE=1 mise audit`） | `mise ERROR checking for vulnerabilities needs OSV.dev, but offline mode is enabled` | 1 |

### 照合先の無いツールは not checked に分かれる

```bash
mkdir -p ~/proj-unchecked && cd ~/proj-unchecked
printf '[tools]\nzig = "0.13.0"\n' > mise.toml
mise audit --json
```

```json:出力
{
  "vulnerabilities": [],
  "unchecked": [
    {
      "tool": "zig",
      "version": "0.13.0"
    }
  ]
}
```

zig は、コアのツールで照合の対象になる6つ（go・node・python・deno・bun・erlang）に入っていません。CI で照合していないツールも拾いたいなら、`--json` の `unchecked` が空かどうかを見ます。

### 照合しても、レコードの名前が合わなければ 0件

helm は版を引数で指定して照合しました。

```bash
mise audit --json helm@3.10.0
```

```json:出力
{
  "vulnerabilities": [],
  "unchecked": []
}
```

mise は aqua の登録（`aqua:helm/helm`）のリポジトリ名から、`github.com/helm/helm/v3` などの Go モジュール名と GitHub の URL で照合します。OSV.dev の Helm のレコードは `helm.sh/helm/v3` の名前で載っています。

```bash
curl -s https://api.osv.dev/v1/query \
  -d '{"package":{"name":"helm.sh/helm/v3","ecosystem":"Go"},"version":"3.10.0"}' \
  | jq '.vulns | length'
```

```text:出力
24
```

24件は、同じ件が GHSA と GO の2つの ID で載った12組です。気になるツールは、OSV.dev で名前を引いて確かめます。

### サポートの終わった版でも「なし」と出る

```bash
mkdir -p ~/proj-eol && cd ~/proj-eol
printf '[tools]\nnode = "18"\n' > mise.toml
mise install node@18.20.8
mise audit
```

```text:出力
mise no known vulnerabilities in 1 tool version
```

Node.js 18 系は 2025-04-30 にサポートが終わっています。1節で該当した CVE-2025-55130 と CVE-2025-59465 のレコードでは、影響する版の一覧（`versions`）に v18 の版がありません。Node.js のセキュリティリリースの告知には、次の1文があります。

> End-of-Life versions are always affected when a security release occurs.
> （サポートの終わった版は、セキュリティリリースのたびに常に影響を受ける）

### 引数で指定した版は、存在しなくてもエラーにならない

`mise audit --json node@22.11.0` のように版を引数で渡すと、mise.toml もインストールも無いディレクトリでも照合できます。そのぶん、打ち間違えた `node@99.0.0` も「なし」・終了コード 0 で返ります。引数で渡すときは、`mise ls` で入っている版を見てから打ちます。

### オフラインでも終了コードは 1

`MISE_OFFLINE=1` では照合の前に `ERROR` で止まり、終了コードは 1 です。CI で 1 が出たら、出力が勧告の一覧か `ERROR` かで分けます。

## 5. npm audit・OSV-Scanner と並べると、照合する一覧が違う

`~/proj-compare` に、版を固定した mise.toml と lodash 4.17.15 だけの package-lock.json を置き、3つを打ちます。

```bash
mkdir -p ~/proj-compare && cd ~/proj-compare
printf '[tools]\nnode = "22.11.0"\ngh = "2.40.0"\njq = "1.7"\n' > mise.toml
mise install
mise exec -- npm init -y
mise exec -- npm install lodash@4.17.15 --package-lock-only --ignore-scripts
mise exec -- npm audit
osv-scanner scan source -r .
mise audit
```

| | npm audit | OSV-Scanner | mise audit |
|---|---|---|---|
| node 22.11.0（本体） | 出ない | 出ない | 17件 |
| gh 2.40.0・jq 1.7 | 出ない | 出ない | 10件・21件 |
| lodash 4.17.15 | 5つの勧告（まとめは `1 high severity vulnerability`） | 5件 | 出ない |
| 終了コード | 1 | 1 | 1 |
| 修正の案内 | `npm audit fix` | 表の `FIXED VERSION` 列 | `mise upgrade --vulnerable` |

OSV-Scanner が読んだのは package-lock.json だけで、mise.toml は読みませんでした。OSV-Scanner の公式ドキュメントにある対応ファイルの一覧にも、mise.toml はありません。逆に mise.toml に無い lodash は、mise audit には出ません。置き換えではなく併用になります。

件数の単位も違います。npm audit の `1` はパッケージの数、mise audit の 48 は勧告の数なので、横に並べて比べられません。

## 照合の仕組み

`mise audit --help` は、照合の対象を次のように説明しています。

> Package registry tools (npm, pipx, cargo, gem, go, dotnet) are looked up by package name. Tools released from GitHub (github, aqua, packslip) are looked up by repository and release tag, and Go programs also as Go modules. Of the core tools, go, node, python, deno, bun and erlang are covered. Other tools are listed as not checked.
> （npm・pipx・cargo・gem・go・dotnet のツールはパッケージ名で照合する。GitHub から配布されるツール（github・aqua・packslip）はリポジトリとリリースのタグで、Go 製のプログラムは Go モジュールとしても照合する。コアのツールで対象になるのは go・node・python・deno・bun・erlang。それ以外は not checked と表示する）

node 本体は `https://github.com/nodejs/node` のリポジトリのレコードとして照合されます。mise のソースでは、版をリリースのタグの形に直さずにそのまま送り、OSV.dev がリポジトリのタグとゆるく突き合わせる作りです。gh と jq は aqua の登録（`aqua:cli/cli`・`aqua:jqlang/jq`）なので、GitHub のリポジトリとして照合されます。照合に使うのはツールの名前と版で、OSV.dev への接続が要ります。

## まとめ

| 症状 | 対処 |
|---|---|
| mise で入れた node・CLI の脆弱性を、npm audit や OSV-Scanner が出さない | `mise audit` を打つ。照合する一覧が違うので併用する |
| node や jq の `Fixed` 列が `-` | レコードの修正がコミットで書かれているため。上げる先は `mise upgrade --vulnerable` に任せる |
| `upgrade --vulnerable` が成功で終わったのに直っていない | 版を固定していると警告だけになる。最後に `mise audit` の終了コードを見る |
| `--bump` で node が最新のメジャーまで上がった | 同じ系列に留めるなら、mise.toml を `node = "22"` のような範囲指定にして `--bump` なしで上げる |
| `mise audit` が 0 で終わったが、全部を照合できたか分からない | `--json` の `unchecked` を見る。サポートの終わった版と、名前の合わないツールは 0件でも別に確かめる |
| CI で終了コード 1 が出た | 出力が勧告の一覧か、`ERROR`（オフラインなど）かを分ける |

## 参考リンク

- [mise audit（公式ドキュメント）](https://mise.jdx.dev/cli/audit.html)
- [mise upgrade（公式ドキュメント・--vulnerable と --bump）](https://mise.jdx.dev/cli/upgrade.html)
- [mise v2026.11.12 のリリース（mise audit が入った版）](https://github.com/jdx/mise/releases/tag/v2026.11.12)
- [Node.js: December 2025 Security Releases（サポートの終わった版の扱い）](https://nodejs.org/en/blog/vulnerability/december-2025-security-releases)

## 参考動画

<iframe width="560" height="315" src="https://www.youtube.com/embed/IbUPttITK1U" title="YouTube video player" frameborder="0" allowfullscreen></iframe>
