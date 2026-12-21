# 設計書 — TeamCheck

> 状態: 作成中。画面の動きは [02 画面仕様書](02_screen-spec.md) を参照。

## 1. システム構成
```mermaid
flowchart LR
  B[ブラウザ] -- HTTP --> G[gunicorn + Flask]
  G --> DB[(SQLite)]
```
サーバー側で HTML を生成する。理由は [ADR-0001](adr/0001-tech-stack.md)。

## 2. これから書くもの
- データモデル（ER 図）
- URL の一覧
- ◯ を付けるときの処理の流れ
- エラーと例外の扱い
