# 05 - System Design

## 学ぶこと

- 可用性（Availability）の設計
- スケーラビリティのパターン
- 障害対策（Graceful Degradation, Failover）
- Observability（Logging, Metrics, Tracing）
- 実際の AWS サービスを想定した構成設計

## 背景

個々のパターンを学んだ後は、それらを組み合わせてシステム全体を設計する力が必要になる。
「正解」は1つではなく、要件・制約・コストのトレードオフの中で最適解を選ぶ判断力を鍛える。

## レベル別の課題

### Level 1: ヘルスチェックと Graceful Shutdown
`challenge.md` に取り組んでください。

### Level 2: システム構成図の設計
ECサイトの全体アーキテクチャを設計する。

### Level 3: 障害シナリオの分析
「DBのプライマリが落ちた場合」など、具体的な障害シナリオへの対応を設計する。
