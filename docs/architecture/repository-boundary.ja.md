# Fold NICリポジトリ責務境界

状態: `[CANONICAL-CANDIDATE]` `[Layer A/B bridge]`

## 目的

Fold8Gの意味・契約正本と、network runtimeの実装・配布・security責務を分けます。

```text
ZeroRoomLab-manifest
  Fold8G protocol / World / Authority / claim boundary

fold-nic
  parser / resolver / adapter / key boundary / receipt / test

SphereOS-Atlantis
  PLI / CLI / Execution Envelope / MAGI / Sphere-DOS upstream contract

OpenSourcePITETO
  experiment-log operating pattern reference

soikoma
  frozen EtoFLD / qSIM historical artifact
```

同じworkspaceや系譜へ属することは、import、link、write authority、同一licenseを生成しません。

## stable ID候補

```text
protocol generation: fold8g
implementation vessel: fold-nic
local development world: fold-nic-forge
PLI machine ID: prompt-line
CLI machine ID: command-line
```

Fold8Gを単純な物理通信Layer番号へ固定しません。現行候補は、複数World間のIdentity、Authority、Capability、Provenance、Transportを変換・交渉するInter-World Protocolです。

## GNS境界

```text
Fold Identity
  != GNS zone key
  != ordinary DNS domain
  != GitHub account
  != transport endpoint
```

GNSは最初の実装adapter候補です。GNSが停止、変更、終了してもFold Identityとprotocol契約が残る構成を目標にします。

## public webとの共存

Fold NICは通常Webからの撤退装置ではありません。

```text
public web gateway = 人間・検索・第三者監査から読める入口
.fold / GNS          = 分散名前空間とidentity-resolution plane
Git / GitHub         = replica / witness / distribution path
anonymous transport = optional capability
```

source availability、retrieval coverage、ranking、authority verificationを一つのfailure classへ潰しません。

## 現在の実装状態

| 対象 | 状態 |
|---|---|
| repository control plane | `IMPLEMENTED-ALPHA` |
| PLI development profile | `IMPLEMENTED-ALPHA` |
| experiment／development log automation | `IMPLEMENTED-ALPHA` |
| offline validator／doctor | `IMPLEMENTED-ALPHA` |
| `.fold` parser | `NOT_IMPLEMENTED` |
| local resolver | `NOT_IMPLEMENTED` |
| GNUnet GNS adapter | `NOT_IMPLEMENTED` |
| Identity key lifecycle | `NOT_IMPLEMENTED` |
| P2P content delivery | `NOT_IMPLEMENTED` |
| production distribution | `NOT_IMPLEMENTED` |


## 時事同期事故からの追加設計課題（2026-12-16、非規範・review候補）

`[HYPOTHESIS]` `[NOT TESTED]`。既存契約の変更、stable schema、runtime実装完了を意味しない。

外部Worldの更新信号とキャッシュ再検証を区別する。 推論能力は外部Worldの最新性の証拠ではない。未知語の独自語扱い、発言イベントと命題の真偽の混同、根拠のない隠蔽因果の生成を同型のhazard候補として扱う。

### Fold NIC側の提案
同期信号はデータ本体や真理判定ではなく、特定World/source/対象revisionの再観測・無効化候補。push/pull、poll、pubsub、P2P、HTTP conditional GET等をadapter候補として比較。候補envelope: world_ref, source_ref, object_ref, revision, previous_revision, observed_at, received_at, freshness_hint, signal_id, provenance_ref, verification_state。時計校正・event時刻・受信時刻を分離。CID一致は同じbytesの証拠であって最新性・真実性・publisher authorityではない。TTLだけで正本を決めず、ETag/Last-Modified、revision、expiry、revalidation、失効、欠落検出、retry、partition recoveryを区別する。private/no-store/Cookieの共有禁止とCapabilityを維持。公開信号から秘密や命令権を導出しない。NICは取得/転送/キャッシュ/receiptの責務、意味評価はAtlantis、永続FAM/OAEの実装正本は対応component。T03/04/05/07/09を主担当、T01/02/06/08/10は結合試験。


具体的なChatGPT事故ログ5段階と抽象回帰テストT01–T10は[研究note](../../note/20261216-1854__時事同期事故とAGI時代の意味OS.ja.md)および[Issue #8](https://github.com/saitoomituru/fold-nic/issues/8)、[相互Issue](https://github.com/saitoomituru/SphereOS-Atlantis/issues/39)を参照。正式MAGI resolver未実行につき正本への規範昇格は保留する。
