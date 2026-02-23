# 03 - Caching Design

## 学ぶこと

- キャッシュ戦略の選択（Cache-aside, Write-through, Write-behind）
- TTL の設計とキャッシュの整合性
- Cache Invalidation の難しさ
- Thundering Herd 問題と対策
- 分散キャッシュの考え方

## 背景

> "There are only two hard things in Computer Science: cache invalidation and naming things."
> — Phil Karlton

キャッシュは性能改善の強力な手段だが、正しく設計しないとデータの不整合やメモリ枯渇を引き起こす。
実際に手を動かして「壊れる」経験をすることで、設計の勘所を掴む。

## 前提知識

- HTTP の基礎
- Redis の基本操作（GET/SET/DEL/TTL）
- Node.js での非同期処理

## レベル別の課題

### Level 1: Cache-aside パターンの実装
`challenge.md` に取り組んでください。

### Level 2: TTL と整合性の設計
キャッシュの有効期限と、データ更新時の invalidation 戦略を実装する。

### Level 3: Thundering Herd 対策
キャッシュ切れ時に大量リクエストがDBに集中する問題を体験し、対策を実装する。
