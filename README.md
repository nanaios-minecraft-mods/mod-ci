# mod-ci

nanaios-minecraft-mods の Mod で使う、ビルドと公開の共通ワークフロー（reusable workflow）です。
各 Mod のリポジトリには、ここを呼ぶだけの短いファイルを置きます。

| ファイル | 中身 |
| --- | --- |
| `.github/workflows/build.yml` | ビルドの確認。`release/*` 宛ての PR では公開前のチェックもする |
| `.github/workflows/publish.yml` | Modrinth・CurseForge・GitHub Releases への公開 |
| `examples/` | 各 Mod のリポジトリに置く呼び出し側のひな形 |

## 使い方

1. `examples/build.yml` と `examples/publish.yml` を Mod のリポジトリの `.github/workflows/` にコピーします。
2. `publish.yml` の `name`・`modrinth-id`・`curseforge-id`・`dependencies` をその Mod の値に書き換えます。
   Modrinth か CurseForge に無い Mod なら、その行を消します。
3. 組織シークレット `MODRINTH_TOKEN`・`CURSEFORGE_TOKEN` の Repository access に、そのリポジトリを足します。

呼び出し側のファイルは、同じリポジトリならどの MC バージョンのブランチでも同じ中身で動きます。

## 自動で決めること

| 値 | 決め方 |
| --- | --- |
| mod_id・バージョン・Minecraft のバージョン | `gradle.properties` の `mod_id`・`mod_version`・`minecraft_version` |
| ローダー | `gradle.properties` に `neo_version` があれば neoforge、`forge_version` があれば forge |
| Java | Minecraft 1.16.5 まで 8、1.17 は 16、1.18〜1.20.4 は 17、1.20.5〜1.21.x は 21、26.1 以降は 25（`java-version` で上書きできる） |
| Gradle | `gradle/wrapper/gradle-wrapper.properties` の `distributionUrl` と同じバージョン（gradlew は使わない） |
| 公開先の Minecraft のバージョン | ブランチ名 `release/<MC>` の `<MC>`。`minecraft_version` と違えば止める |
| 公開する jar | `<mod_id>-<mod_version>.jar` か `<mod_id>-<MC>-<mod_version>.jar`（`jar-name` で指定もできる） |
| タグ | `v<MC>-<mod_version>`。`mod_version` が `<MC>-` で始まるときは `v<mod_version>` |
| 更新履歴 | `CHANGELOG.md` の `## <mod_version>` の節 |

## 公開の流れ

1. `release/<MC>` に push されると（開発ブランチをマージしたときなど）、check ジョブが公開先を決めます。
2. 公開済みの判定は、`modrinth-id` があればそのローダー・Minecraft バージョンの版が Modrinth にあるか、
   無ければ GitHub Release があるかで行います。公開済みなら何もしません。
3. build ジョブがビルドします。このジョブには公開用のトークンを渡しません。
4. publish ジョブが Modrinth → GitHub Release → CurseForge の順に公開します。

途中で失敗したときは、Mod のリポジトリの Actions タブで Publish の「Run workflow」を開き、
ブランチに `release/<MC>` を選んで、まだ公開されていない所だけにチェックを入れて実行します。

## 版の付け方

呼び出し側は `@v1` を指します。互換性を保つ変更は `v1.x.y` のタグを打ち、`v1` をそこへ動かします。
互換性が壊れる変更は `v2` として出し、各 Mod のリポジトリを順に移します。
`v1` を動かす前に、テスト用のブランチから新しいタグを指して Build が通ることを確かめてください。
