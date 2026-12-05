# meccanica crossover docs

メカニカの外部作品クロスオーバー用設定資料リポジトリ。

## 同期スタート

「同期スタート」「あらすじアップ」「キャラ同期」では、最初に [START.yaml](START.yaml) を開く。そこから [RULES.yaml](RULES.yaml) と、必要に応じて [rule.yaml](rule.yaml) を読む。起動・運用ルールの正本は日本語YAML。

ストーリーの章・時系列・章索引、キャラクター索引は従来どおりMarkdown。ルールだけをYAMLに切り替えており、旧ルールMDは過去リンク互換のため残している。

## 方針
- メカニカはミレニアムの1年生ゲーム開発部の新人として扱う
- 本編データはここへ置かない。
- ブルーアーカイブの人物・所属組織・関係性は日本語YAMLで整理する。物語のあらすじや他作品の資料は従来のMarkdownを使う。
- 公式設定は要約に留め、メカニカとの関係・クロスオーバー運用を中心に記録する。
- メカニカの原初情報、年齢、旧素性、帰還事故、2025年関連情報には触れない。
- アロナとプラナは、先生以外には基本的に認識できない。
- キヴォトスの学生は全員女子高校生として扱う。男子生徒は出さない。

## Repository Root

```text
.
├── README.md
├── START.yaml
├── RULES.yaml
├── rule.yaml
├── character-index.md
├── products/
├── systems/
└── crossover/
```

## Systems

```text
systems/
├── README.md
├── medusa.md
└── zener-protocol.md
```

## Products

```text
products/
├── la-camera-del-profumo.md
├── sangvis-food.md
└── vice-commander-menu.md
```

## Speech Style

```text
crossover/
└── speech-style/
    ├── griffin.md
    ├── paradeus.md
    └── sangvis-ferri.md
```

## Blue Archive / Core

人物設定は [キャラクター索引](character-index.md) から日本語YAMLを参照。過去のMarkdownへのリンクは引き続き開けるが、今後の設定更新はYAMLに行う。

- [ワイルドハント芸術学院](crossover/blue-archive/wildhunt/overview.yaml)：オカルト研究会・特殊交易部・芸術評議会・寮監隊
- [オデュッセイア海洋高等学校](crossover/blue-archive/odyssey/overview.yaml)：ダイビング部・アイランド・トライデントほか

```text
crossover/
└── blue-archive/
    ├── schools.md
    └── schale/
        ├── arona-and-plana.yaml
        ├── rin.yaml
        └── sensei.yaml
```

## Blue Archive / Story

開始前に必ず `crossover/blue-archive/story/timestamp.md` を参照すること。
`timestamp.md` では数字が大きいほど新しいストーリーとして扱い、続きを書く場合や直近の流れを確認する場合は、最新番号のファイルと、その1つ前の番号のファイルを読むこと。

```text
crossover/
└── blue-archive/
    └── story/
        ├── timeline.md
        ├── timestamp.md
        ├── 01-millennium-d-sis-arc.md
        ├── 02-kaiser-illegal-liquor-investigation.md
        ├── 03-gohasute-independent-game-arc.md
        ├── 04-gohasute-mmo-launch-arc.md
        ├── 05-red-winter-dairy-and-himari-exoskeleton-arc.md
        ├── 06-shanhaijing-gohasute-update-arc.md
        ├── 07-shanhaijing-production-trinity-motion-capture-arc.md
        ├── 08-shanhaijing-dlc-release-and-pome-arc.md
        ├── 09-trinity-christmas-hot-wine-arc.md
        ├── 10-trinity-christmas-cross-school-arc.md
        ├── 11-trinity-christmas-snow-nog-arc.md
        ├── 12-trinity-christmas-finale-and-winter-break.md
        ├── 13-gohasute-transport-dlc-and-three-school-expansion-arc.md
        ├── 14-gohasute-drinnuy-infiltration-and-logistics-reconciliation-arc.md
        ├── 15-red-winter-fieldwork-and-227-hot-spring-arc.md
        ├── 16-gohasute-dlc3-production-teaser-and-completion-arc.md
        ├── 17-gohasute-dlc3-release-postgame-and-developer-aftermath-arc.md
        ├── 18-griffin-decoy-doctrine-and-sangvis-discrimination-incident.md
        ├── 19-juri-valentine-living-chocolate-incident.md
        ├── 20-drum-crab-golden-worm-and-rejuvenation-ointment-research-arc.md
        ├── 21-harpyia-infiltration-kinsyun-research-and-yuna-arc.md
        ├── 22-trinity-dessert-404-family-and-zener-comedy-arc.md
        ├── 23-rc-aircraft-harpyia-ghost-and-gehenna-logistics-arc.md
        ├── 24-sensei-rescue-splatoon-and-thunder-emperor-aftermath-arc.md
        ├── 25-tu-berlin-sii-four-month-rewrite-and-schneider-sandwich-arc.md
        ├── 26-mdr-prank-scadente-muro-and-hyakkiyako-network-arc.md
        ├── 27-phaetusa-sweeper-urchin-pudding-and-oblaat-research-arc.md
        ├── 28-millennium-expo-code-box-and-helmet-gang-incident-arc.md
        ├── 29-millennium-expo-tank-arcade-and-seminar-reunion-arc.md
        ├── 30-millennium-expo-day-four-tank-simulator-and-arius-evening-arc.md
        ├── 31-millennium-expo-final-day-tank-medusa-and-veritas-arc.md
        ├── 32-millennium-arcade-redesign-and-griffin-close-combat-exam-arc.md
        ├── 33-millennium-arcade-ver2-red-winter-183-and-mass-production-arc.md
        ├── 34-purple-train-portal-guillotine-valkyrie-griffin-return-arc.md
        ├── 35-purple-train-abydos-recon-clean-one-medusa-cola-arc.md
        ├── 36-ceremonial-guard-rubber-duck-bear-and-purple-anomaly-review-arc.md
        └── 37-wildhunt-art-cargo-occult-404-and-portal-return-preparation-arc.md
```

## Azur Lane / Story

開始前に `crossover/azur-lane/story/timestamp.md` を参照する。
`timestamp.md` では数字が大きいほど新しいストーリーとして扱い、全体の物語順は `timeline.md` で管理する。

```text
crossover/
└── azur-lane/
    └── story/
        ├── timeline.md
        ├── timestamp.md
        ├── 01-akashi-return-port-politics-and-chocolate-arc.md
        ├── 02-iron-blood-dinergate-ginkgo-shogi-and-wycombe-abbey-arc.md
        └── 03-royal-meta-vice-commander-rescue-and-griffin-return-arc.md
```

## Blue Archive / Millennium

```text
crossover/
└── blue-archive/
    └── millennium/
        ├── c-and-c.yaml
        ├── engineering-department.yaml
        ├── game-development-club.yaml
        ├── seminar.yaml
        ├── super-phenomenon-task-force.yaml
        ├── training-club.yaml
        └── veritas.yaml
```

## Blue Archive / Trinity

```text
crossover/
└── blue-archive/
    └── trinity/
        ├── after-school-sweets-club.yaml
        ├── arius.yaml
        ├── justice-task-force.yaml
        ├── make-up-work-club.yaml
        ├── overview.yaml
        ├── politics-and-factions.yaml
        ├── remedial-knights.yaml
        ├── sisterhood.yaml
        └── tea-party.yaml
```

## Blue Archive / SRT

```text
crossover/
└── blue-archive/
    └── srt/
        └── rabbit-squad.yaml
```

## Blue Archive / Highlander

```text
crossover/
└── blue-archive/
    └── highlander/
        └── railroad-academy.yaml
```

## Blue Archive / Valkyrie

```text
crossover/
└── blue-archive/
    └── valkyrie/
        └── police-school.yaml
```

## Blue Archive / Seven Prisoners

```text
crossover/
└── blue-archive/
    └── seven-prisoners/
        └── overview.yaml
```

## Blue Archive / Shanhaijing

```text
crossover/
└── blue-archive/
    └── shanhaijing/
        ├── alchemy-research-society.yaml
        ├── genbu-trading-company.yaml
        ├── genryumon.yaml
        ├── overview.yaml
        ├── peking-opera-club.yaml
        └── plum-blossom-garden.yaml
```
