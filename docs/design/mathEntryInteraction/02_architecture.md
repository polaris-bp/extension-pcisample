# Math Entry Interaction - アーキテクチャ設計書

## 1. ドキュメント情報

| 項目 | 内容 |
|------|------|
| ドキュメント名 | Math Entry Interaction アーキテクチャ設計書 |
| バージョン | 2.8.0 |
| 作成日 | 2026-01-11 |

## 2. システムアーキテクチャ概要

### 2.1 全体構成

Math Entry Interactionは、Creator（作成環境）とRuntime（実行環境）の2つの主要コンポーネントで構成されています。

```
┌─────────────────────────────────────────────────────────────┐
│                    TAO Platform                              │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────┐      ┌──────────────────────┐    │
│  │   Creator Module     │      │   Runtime Module     │    │
│  │  (作成者環境)         │      │  (受験者環境)         │    │
│  ├──────────────────────┤      ├──────────────────────┤    │
│  │ - Widget             │      │ - MathQuill Editor   │    │
│  │ - Property Forms     │      │ - Response Handler   │    │
│  │ - Template Engine    │      │ - Format Converter   │    │
│  │ - Configuration UI   │      │ - Validator          │    │
│  └──────────────────────┘      └──────────────────────┘    │
│           │                              │                   │
│           └──────────┬───────────────────┘                   │
│                      │                                       │
│           ┌──────────▼───────────┐                          │
│           │   Core Libraries     │                          │
│           ├──────────────────────┤                          │
│           │ - MathQuill          │                          │
│           │ - mathml-to-latex    │                          │
│           │ - Lodash             │                          │
│           │ - Handlebars         │                          │
│           └──────────────────────┘                          │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 アーキテクチャパターン

#### 2.2.1 モジュールパターン
- **AMD (Asynchronous Module Definition)**: RequireJSを使用した非同期モジュール読み込み
- **依存性注入**: モジュール間の依存関係を明示的に定義

#### 2.2.2 MVC的分離
- **Model**: PCIの設定データ、レスポンスデータ
- **View**: テンプレート、UI コンポーネント
- **Controller**: Widget、イベントハンドラ

## 3. ディレクトリ構造

```
mathEntryInteraction/
├── imsPciCreator.js              # Creatorメインエントリーポイント
├── imsPciCreator.json            # PCI設定メタデータ
├── imsPciCreator.min.js          # Creator最適化版
├── imsPciCreator.min.js.map      # Creatorソースマップ
├── package.json                  # npm依存関係定義
├── package-lock.json             # 依存関係ロック
├── rollup.config.js              # ビルド設定
├── README.md                     # ドキュメント
├── .gitignore                    # Git除外設定
│
├── creator/                      # Creator固有リソース
│   ├── img/                      # 画像アセット
│   │   └── icon.svg              # PCIアイコン
│   ├── tpl/                      # テンプレート
│   │   ├── markup.tpl            # QTIマークアップテンプレート
│   │   └── propertiesForm.tpl    # プロパティフォーム
│   └── widget/                   # Widget実装
│       ├── Widget.js             # Widgetメインクラス
│       └── states/               # ステートマシン
│           ├── Question.js       # 質問状態
│           ├── Sleep.js          # スリープ状態
│           └── states.js         # 状態定義
│
└── runtime/                      # Runtime固有リソース
    ├── mathEntryInteraction.js   # Runtimeメインロジック
    ├── mathEntryInteraction.min.js      # Runtime最適化版
    ├── mathEntryInteraction.min.js.map  # Runtimeソースマップ
    ├── css/                      # スタイルシート
    │   └── mathEntryInteraction.css
    ├── scss/                     # SCSSソース
    │   └── mathEntryInteraction.scss
    ├── helper/                   # ヘルパーユーティリティ
    │   ├── mathInPrompt.js       # プロンプト内数式処理
    │   └── ambiguousSymbols.js   # 曖昧な記号処理
    ├── mathquill/                # MathQuillライブラリ
    │   ├── mathquill.js
    │   ├── mathquill.min.js
    │   ├── mathquill.css
    │   └── font/                 # 数学フォント
    │       ├── Symbola.eot
    │       ├── Symbola.ttf
    │       ├── Symbola.svg
    │       └── Symbola.woff
    ├── mathml-to-latex/          # MathML変換ライブラリ
    │   └── mathml-to-latex.js
    └── polyfill/                 # ブラウザ互換性
        └── polyfill.min.js
```

## 4. コンポーネント設計

### 4.1 Creator コンポーネント

#### 4.1.1 imsPciCreator.js
**責務**: Creatorのメインエントリーポイント

**主要メソッド**:
- `getTypeIdentifier()`: PCI タイプ識別子を返す
- `getWidget()`: Widget プロトタイプを返す
- `getDefaultProperties()`: デフォルト設定を返す
- `afterCreate(pci)`: インスタンス作成後のフック
- `getMarkupTemplate()`: QTIマークアップテンプレートを返す
- `getMarkupData(pci, defaultData)`: テンプレートデータを拡張

**依存関係**:
```javascript
- lodash
- creator/widget/Widget
- creator/tpl/markup
```

#### 4.1.2 Widget
**責務**: インタラクションの編集UIを提供

**状態管理**:
- **Question状態**: プロパティ編集可能
- **Sleep状態**: 非アクティブ

**イベント処理**:
- プロパティ変更イベント
- 状態遷移イベント

#### 4.1.3 Templates
**責務**: QTIマークアップとUIの生成

**テンプレート種類**:
- **markup.tpl**: QTI XMLマークアップ
- **propertiesForm.tpl**: プロパティ設定フォーム

### 4.2 Runtime コンポーネント

#### 4.2.1 mathEntryInteraction.js
**責務**: 実行時の数式入力機能を提供

**主要機能**:
- MathQuillエディタの初期化
- ユーザー入力の処理
- レスポンスデータの生成
- 状態管理

**ライフサイクル**:
```javascript
initialize() → render() → setState() → getResponse() → destroy()
```

#### 4.2.2 MathQuill Integration
**責務**: 数式エディタUIの提供

**機能**:
- 数式の視覚的入力
- LaTeX形式の出力
- キーボードショートカット
- ツールボタンの制御

#### 4.2.3 Format Converter
**責務**: MathMLからLaTeXへの変換

**処理フロー**:
```
MathML入力 → パース → LaTeX変換 → 出力
```

#### 4.2.4 Helper Modules
**mathInPrompt.js**: プロンプト内の数式をレンダリング
**ambiguousSymbols.js**: 曖昧な記号（×、÷など）の処理

## 5. データフロー

### 5.1 Creator データフロー

```
作成者操作
   ↓
Widget イベント
   ↓
Property 更新
   ↓
PCI インスタンス更新
   ↓
QTI マークアップ生成
   ↓
保存
```

### 5.2 Runtime データフロー

```
QTI読み込み
   ↓
PCI初期化
   ↓
MathQuill エディタ表示
   ↓
受験者入力
   ↓
LaTeX変換
   ↓
Response生成
   ↓
提出
```

## 6. 通信・連携設計

### 6.1 TAO Platform との連携

#### 6.1.1 PCI ライフサイクルフック
- **onCreate**: インスタンス作成時
- **onReady**: 初期化完了時
- **onStateChange**: 状態変更時
- **getResponse**: レスポンス取得時

#### 6.1.2 設定データ連携
```javascript
// TAO → PCI (設定の受け取り)
pci.setProperties(properties);

// PCI → TAO (設定の保存)
pci.trigger('propertiesChange', properties);
```

#### 6.1.3 レスポンスデータ連携
```javascript
// PCI → TAO (レスポンスの送信)
{
  base: { string: "latex_formula_here" }
}
```

### 6.2 外部ライブラリ連携

#### 6.2.1 MathQuill
```javascript
// 初期化
var mathField = MQ.MathField(element, config);

// LaTeX取得
var latex = mathField.latex();

// LaTeX設定
mathField.latex('x^2 + y^2 = r^2');
```

#### 6.2.2 mathml-to-latex
```javascript
// 変換
var latex = MathMLToLaTeX.convert(mathmlString);
```

## 7. セキュリティ設計

### 7.1 入力検証
- LaTeX構文の検証
- 特殊文字のサニタイゼーション
- XSS対策（テンプレートエスケープ）

### 7.2 コンテンツセキュリティ
- CSP (Content Security Policy) 準拠
- 外部スクリプトの制限

## 8. パフォーマンス設計

### 8.1 最適化戦略
- **コード分割**: Creator と Runtime の分離
- **遅延読み込み**: 必要時のみライブラリをロード
- **ミニファイ**: 本番環境用の圧縮版提供
- **キャッシング**: 静的リソースのブラウザキャッシュ活用

### 8.2 バンドルサイズ
- **Creator**: imsPciCreator.min.js
- **Runtime**: mathEntryInteraction.min.js
- **外部ライブラリ**: 必要に応じてCDN活用可能

## 9. エラーハンドリング

### 9.1 エラー種別
- **初期化エラー**: ライブラリ読み込み失敗
- **入力エラー**: 不正なLaTeX構文
- **変換エラー**: MathML変換失敗
- **ネットワークエラー**: リソース読み込み失敗

### 9.2 エラー処理方針
- グレースフルデグラデーション（機能の段階的低下）
- ユーザーフレンドリーなエラーメッセージ
- コンソールへの詳細ログ出力（開発時）

## 10. 拡張性設計

### 10.1 カスタマイズポイント
- **ツール選択**: 提供する数学ツールの選択
- **スタイル**: CSS/SCSSによる外観カスタマイズ
- **バリデーション**: カスタムバリデーションルール追加
- **フォーマット**: 入出力フォーマットの拡張

### 10.2 プラグイン機構
今後の拡張として、プラグインによる機能追加を検討可能:
- カスタム数学記号
- 独自のツールボタン
- 専門分野向けテンプレート

## 11. 関連ドキュメント

- [システム概要設計書](./01_overview.md)
- [Creator詳細設計書](./03_creator_design.md)
- [Runtime詳細設計書](./04_runtime_design.md)
- [データモデル設計書](./05_data_model.md)

## 12. 改訂履歴

| バージョン | 日付 | 変更内容 | 作成者 |
|-----------|------|---------|--------|
| 1.0 | 2026-01-11 | 初版作成 | Claude |
