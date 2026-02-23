# 04 - High Traffic Patterns

## 学ぶこと

- Rate Limiting の実装と設計
- Circuit Breaker パターン
- Bulkhead パターン（障害の隔離）
- 非同期処理とメッセージキュー
- Backpressure の概念

## 背景

高トラフィックなシステムでは「リクエストをさばく」だけでなく、
「過負荷時にシステムを守る」設計が不可欠。
障害を完全に防ぐことはできないが、障害の影響範囲を限定し、
回復可能な状態を維持する設計パターンを学ぶ。

## レベル別の課題

### Level 1: Rate Limiter の実装
`challenge.md` に取り組んでください。

### Level 2: Circuit Breaker
外部API呼び出しに Circuit Breaker を実装する。

### Level 3: 非同期処理への移行
同期的な処理をメッセージキューを使った非同期処理に変換する。
