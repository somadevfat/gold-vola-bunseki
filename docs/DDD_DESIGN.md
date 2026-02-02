# DDD 設計ドキュメント: Gold Volatility Analysis

## 1. ドメインモデルの定義

### 値オブジェクト (Value Objects)
- **Volatility**: ドル幅（USD）を表す。
- **TimeRange**: 開始時間と終了時間を持つ。上述の `07:00-09:00` などの区分。
- **EconomicIndicator**: 指標名、発生日時を持つ。
- **ZigZagNode**: 価格とタイムスタンプを持つ。

### エンティティ (Entities)
- **ZigZagSession**: 特定の時間枠における一群のZigZagデータ。その枠内の最大ボラティリティを計算する責務を持つ。
- **EconomicEvent**: 特定の指標とその時に発生したボラティリティの結果を記録したもの。

### 集約 (Aggregates)
- **VolatilityDistribution**: 特定の条件（時間帯、指標の有無）におけるボラティリティの統計データ。
  - 平均値、標準偏差、基準値などの計算を行う。

## 2. 境界づけられたコンテキスト
- **Ingestion Context**: CSV/JSON 等の外部データからドメインモデルへの変換。
- **Analysis Context**: ボラティリティの計算、指標の紐付け、統計処理。
- **Prediction/Classification Context**: 現在のボラティリティと統計を比較し、「地合い」を判定する。

## 3. サービス (Domain Services)
- **VolatilityMatcher**: ZigZagデータと経済指標を時間軸で突合させるサービス。

## 4. リポジトリ (Repositories)
- **HistoryRepository**: 過去のZigZagデータや指標データの永続化・取得。

## 5. ユースケース (Application Services)
- `ImportHistory`: データを読み込み、統計を再構築する。
- `AnalyzeCurrentMarket`: 最新のボラティリティを入力し、地合い判定を得る。
