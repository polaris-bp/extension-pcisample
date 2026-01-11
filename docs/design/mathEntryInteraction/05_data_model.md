# Math Entry Interaction - データモデル設計書

## 1. ドキュメント情報

| 項目 | 内容 |
|------|------|
| ドキュメント名 | Math Entry Interaction データモデル設計書 |
| バージョン | 2.8.0 |
| 作成日 | 2026-01-11 |

## 2. データモデル概要

Math Entry Interactionでは、以下の主要なデータモデルを扱います：

1. **PCI設定データ** - インタラクションの構成情報
2. **レスポンスデータ** - 受験者の回答データ
3. **状態データ** - 実行時の状態情報
4. **QTIマークアップ** - QTI標準形式のマークアップ

## 3. PCI設定データモデル

### 3.1 imsPciCreator.json

#### 3.1.1 構造

```json
{
    "typeIdentifier": "mathEntryInteraction",
    "label": "Math entry",
    "short": "Math",
    "description": "Allow test taker to type math formulas",
    "version": "2.8.0",
    "author": "Christophe Noël",
    "email": "christophe@taotesting.com",
    "tags": ["math"],
    "icon": "creator/img/icon.svg",
    "response": {
        "baseType": "string",
        "cardinality": "single"
    },
    "runtime": {
        "hook": "./runtime/mathEntryInteraction.min.js",
        "libraries": [
            "IMSGlobal/jquery_2_1_1"
        ],
        "stylesheets": [
            "./runtime/css/mathEntryInteraction.css"
        ],
        "mediaFiles": [
            "./runtime/mathquill/font/Symbola.eot",
            "./runtime/mathquill/font/Symbola.ttf",
            "./runtime/mathquill/font/Symbola.svg",
            "./runtime/mathquill/font/Symbola.woff"
        ]
    },
    "creator": {
        "icon": "creator/img/icon.svg",
        "hook": "./imsPciCreator.js",
        "libraries": [
            "IMSGlobal/jquery_2_1_1"
        ]
    }
}
```

#### 3.1.2 フィールド定義

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| typeIdentifier | string | ○ | PCI タイプ識別子 |
| label | string | ○ | 表示ラベル |
| short | string | - | 短縮ラベル |
| description | string | ○ | 説明 |
| version | string | ○ | バージョン番号 |
| author | string | - | 作成者名 |
| email | string | - | 連絡先メールアドレス |
| tags | array | - | タグリスト |
| icon | string | - | アイコンファイルパス |
| response | object | ○ | レスポンス定義 |
| runtime | object | ○ | Runtime設定 |
| creator | object | ○ | Creator設定 |

### 3.2 Properties（プロパティ）データモデル

#### 3.2.1 TypeScript型定義

```typescript
interface MathEntryProperties {
    // レスポンス設定
    reviewMode: boolean;
    authorizeWhiteSpace: boolean;
    useGapExpression: boolean;

    // 数学ツール有効化
    tool_sqrt: boolean;
    tool_frac: boolean;
    tool_exp: boolean;
    tool_log: boolean;
    tool_ln: boolean;
    tool_e: boolean;
    tool_infinity: boolean;
    tool_lbrack: boolean;
    tool_rbrack: boolean;
    tool_pi: boolean;
    tool_cos: boolean;
    tool_sin: boolean;
    tool_lte: boolean;
    tool_gte: boolean;
    tool_times: boolean;
    tool_divide: boolean;
    tool_plusminus: boolean;
    tool_matrix: boolean;

    // 表示設定
    autoWrap: boolean;
    enableLineBreaks: boolean;
    mathStyle: 'default' | 'text' | 'display';
}
```

#### 3.2.2 JSON例

```json
{
    "reviewMode": true,
    "authorizeWhiteSpace": false,
    "useGapExpression": false,
    "tool_sqrt": true,
    "tool_frac": true,
    "tool_exp": true,
    "tool_log": true,
    "tool_ln": true,
    "tool_e": true,
    "tool_infinity": true,
    "tool_lbrack": true,
    "tool_rbrack": true,
    "tool_pi": true,
    "tool_cos": true,
    "tool_sin": true,
    "tool_lte": true,
    "tool_gte": true,
    "tool_times": true,
    "tool_divide": true,
    "tool_plusminus": true,
    "tool_matrix": false,
    "autoWrap": true,
    "enableLineBreaks": false,
    "mathStyle": "default"
}
```

#### 3.2.3 プロパティ検証スキーマ

```json
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "properties": {
        "reviewMode": {
            "type": "boolean",
            "default": true
        },
        "authorizeWhiteSpace": {
            "type": "boolean",
            "default": false
        },
        "useGapExpression": {
            "type": "boolean",
            "default": false
        },
        "tool_sqrt": {
            "type": "boolean",
            "default": true
        },
        "tool_frac": {
            "type": "boolean",
            "default": true
        },
        "tool_exp": {
            "type": "boolean",
            "default": true
        },
        "tool_log": {
            "type": "boolean",
            "default": true
        },
        "tool_ln": {
            "type": "boolean",
            "default": true
        },
        "tool_e": {
            "type": "boolean",
            "default": true
        },
        "tool_infinity": {
            "type": "boolean",
            "default": true
        },
        "tool_lbrack": {
            "type": "boolean",
            "default": true
        },
        "tool_rbrack": {
            "type": "boolean",
            "default": true
        },
        "tool_pi": {
            "type": "boolean",
            "default": true
        },
        "tool_cos": {
            "type": "boolean",
            "default": true
        },
        "tool_sin": {
            "type": "boolean",
            "default": true
        },
        "tool_lte": {
            "type": "boolean",
            "default": true
        },
        "tool_gte": {
            "type": "boolean",
            "default": true
        },
        "tool_times": {
            "type": "boolean",
            "default": true
        },
        "tool_divide": {
            "type": "boolean",
            "default": true
        },
        "tool_plusminus": {
            "type": "boolean",
            "default": true
        },
        "tool_matrix": {
            "type": "boolean",
            "default": false
        },
        "autoWrap": {
            "type": "boolean",
            "default": true
        },
        "enableLineBreaks": {
            "type": "boolean",
            "default": false
        },
        "mathStyle": {
            "type": "string",
            "enum": ["default", "text", "display"],
            "default": "default"
        }
    },
    "required": ["reviewMode"]
}
```

## 4. レスポンスデータモデル

### 4.1 Response構造

#### 4.1.1 TypeScript型定義

```typescript
interface MathEntryResponse {
    base: {
        string: string;  // LaTeX形式の数式
    };
}
```

#### 4.1.2 JSON例

**単一行の数式**:
```json
{
    "base": {
        "string": "x^2 + y^2 = r^2"
    }
}
```

**複数行の数式**:
```json
{
    "base": {
        "string": "x + y = 10 \\\\ x - y = 2"
    }
}
```

**複雑な数式**:
```json
{
    "base": {
        "string": "\\frac{-b \\pm \\sqrt{b^2 - 4ac}}{2a}"
    }
}
```

**空のレスポンス**:
```json
{
    "base": {
        "string": ""
    }
}
```

### 4.2 LaTeX構文サポート

#### 4.2.1 基本演算子

| LaTeX | 表示 | 説明 |
|-------|------|------|
| + | + | 加算 |
| - | - | 減算 |
| \times | × | 乗算 |
| \div | ÷ | 除算 |
| = | = | 等号 |
| \pm | ± | プラスマイナス |

#### 4.2.2 関数

| LaTeX | 表示 | 説明 |
|-------|------|------|
| \sin | sin | サイン |
| \cos | cos | コサイン |
| \tan | tan | タンジェント |
| \log | log | 対数 |
| \ln | ln | 自然対数 |

#### 4.2.3 記号

| LaTeX | 表示 | 説明 |
|-------|------|------|
| \pi | π | 円周率 |
| \theta | θ | シータ |
| \infty | ∞ | 無限大 |
| \le | ≤ | 以下 |
| \ge | ≥ | 以上 |
| \ne | ≠ | 不等号 |

#### 4.2.4 構造

| LaTeX | 表示 | 説明 |
|-------|------|------|
| \frac{a}{b} | a/b | 分数 |
| x^{n} | x^n | 上付き文字 |
| x_{n} | x_n | 下付き文字 |
| \sqrt{x} | √x | 平方根 |
| \sqrt[n]{x} | ⁿ√x | n乗根 |

#### 4.2.5 括弧

| LaTeX | 表示 | 説明 |
|-------|------|------|
| ( ) | ( ) | 丸括弧 |
| [ ] | [ ] | 角括弧 |
| \\{ \\} | { } | 波括弧 |
| \langle \rangle | ⟨ ⟩ | 山括弧 |

## 5. 状態データモデル

### 5.1 State構造

#### 5.1.1 TypeScript型定義

```typescript
interface MathEntryState {
    response?: MathEntryResponse;
    serial?: string;
}
```

#### 5.1.2 JSON例

```json
{
    "response": {
        "base": {
            "string": "x^2 + y^2 = r^2"
        }
    },
    "serial": "state_20260111_123456"
}
```

### 5.2 状態の保存と復元

#### 5.2.1 保存

```javascript
var state = interaction.getState();
// state を永続化ストレージに保存
localStorage.setItem('mathEntry_state', JSON.stringify(state));
```

#### 5.2.2 復元

```javascript
var savedState = localStorage.getItem('mathEntry_state');
if (savedState) {
    var state = JSON.parse(savedState);
    interaction.setState(state);
}
```

## 6. QTIマークアップデータモデル

### 6.1 QTI XML構造

```xml
<customInteraction responseIdentifier="RESPONSE">
    <prompt>以下の方程式を解いてください：</prompt>

    <object type="text/html"
            data="./mathEntryInteraction/runtime/mathEntryInteraction.html"
            width="100%"
            height="300">

        <!-- プロパティをdata属性として埋め込み -->
        <param name="reviewMode" value="true" valuetype="data"/>
        <param name="authorizeWhiteSpace" value="false" valuetype="data"/>
        <param name="useGapExpression" value="false" valuetype="data"/>

        <!-- ツール設定 -->
        <param name="tool_sqrt" value="true" valuetype="data"/>
        <param name="tool_frac" value="true" valuetype="data"/>
        <param name="tool_exp" value="true" valuetype="data"/>
        <param name="tool_log" value="true" valuetype="data"/>
        <param name="tool_ln" value="true" valuetype="data"/>
        <param name="tool_e" value="true" valuetype="data"/>
        <param name="tool_infinity" value="true" valuetype="data"/>
        <param name="tool_lbrack" value="true" valuetype="data"/>
        <param name="tool_rbrack" value="true" valuetype="data"/>
        <param name="tool_pi" value="true" valuetype="data"/>
        <param name="tool_cos" value="true" valuetype="data"/>
        <param name="tool_sin" value="true" valuetype="data"/>
        <param name="tool_lte" value="true" valuetype="data"/>
        <param name="tool_gte" value="true" valuetype="data"/>
        <param name="tool_times" value="true" valuetype="data"/>
        <param name="tool_divide" value="true" valuetype="data"/>
        <param name="tool_plusminus" value="true" valuetype="data"/>
        <param name="tool_matrix" value="false" valuetype="data"/>

        <!-- 表示設定 -->
        <param name="autoWrap" value="true" valuetype="data"/>
        <param name="enableLineBreaks" value="false" valuetype="data"/>
        <param name="mathStyle" value="default" valuetype="data"/>
    </object>
</customInteraction>
```

### 6.2 レスポンス宣言

```xml
<responseDeclaration identifier="RESPONSE" cardinality="single" baseType="string">
    <correctResponse>
        <value>x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}</value>
    </correctResponse>
</responseDeclaration>
```

### 6.3 アウトカム処理

```xml
<outcomeDeclaration identifier="SCORE" cardinality="single" baseType="float">
    <defaultValue>
        <value>0</value>
    </defaultValue>
</outcomeDeclaration>

<responseProcessing>
    <responseCondition>
        <responseIf>
            <match>
                <variable identifier="RESPONSE"/>
                <correct identifier="RESPONSE"/>
            </match>
            <setOutcomeValue identifier="SCORE">
                <baseValue baseType="float">1</baseValue>
            </setOutcomeValue>
        </responseIf>
    </responseCondition>
</responseProcessing>
```

## 7. イベントデータモデル

### 7.1 イベント種類

#### 7.1.1 responseChange

```typescript
interface ResponseChangeEvent {
    type: 'responseChange';
    response: MathEntryResponse;
    timestamp: number;
}
```

**JSON例**:
```json
{
    "type": "responseChange",
    "response": {
        "base": {
            "string": "x^2 + y^2 = r^2"
        }
    },
    "timestamp": 1736583600000
}
```

#### 7.1.2 propertiesChange

```typescript
interface PropertiesChangeEvent {
    type: 'propertiesChange';
    properties: Partial<MathEntryProperties>;
    timestamp: number;
}
```

**JSON例**:
```json
{
    "type": "propertiesChange",
    "properties": {
        "tool_matrix": true,
        "mathStyle": "display"
    },
    "timestamp": 1736583600000
}
```

#### 7.1.3 stateChange

```typescript
interface StateChangeEvent {
    type: 'stateChange';
    from: string;
    to: string;
    timestamp: number;
}
```

**JSON例**:
```json
{
    "type": "stateChange",
    "from": "sleep",
    "to": "question",
    "timestamp": 1736583600000
}
```

## 8. ツール設定データ構造

### 8.1 ツール定義

```typescript
interface ToolDefinition {
    name: string;
    label: string;
    latex: string;
    category: 'basic' | 'function' | 'symbol' | 'structure';
    enabled: boolean;
    icon?: string;
    shortcut?: string;
}
```

### 8.2 ツールカタログ

```json
[
    {
        "name": "sqrt",
        "label": "√",
        "latex": "\\sqrt{}",
        "category": "structure",
        "enabled": true,
        "shortcut": "@"
    },
    {
        "name": "frac",
        "label": "a/b",
        "latex": "\\frac{}{}",
        "category": "structure",
        "enabled": true,
        "shortcut": "/"
    },
    {
        "name": "exp",
        "label": "x^n",
        "latex": "^{}",
        "category": "structure",
        "enabled": true,
        "shortcut": "^"
    },
    {
        "name": "log",
        "label": "log",
        "latex": "\\log",
        "category": "function",
        "enabled": true
    },
    {
        "name": "sin",
        "label": "sin",
        "latex": "\\sin",
        "category": "function",
        "enabled": true
    },
    {
        "name": "pi",
        "label": "π",
        "latex": "\\pi",
        "category": "symbol",
        "enabled": true
    }
]
```

## 9. エラーデータモデル

### 9.1 エラー構造

```typescript
interface MathEntryError {
    code: string;
    message: string;
    severity: 'error' | 'warning' | 'info';
    context?: any;
    timestamp: number;
}
```

### 9.2 エラーコード定義

| コード | 説明 | 重大度 |
|-------|------|--------|
| INIT_FAILED | 初期化失敗 | error |
| MATHQUILL_NOT_LOADED | MathQuillライブラリ未読み込み | error |
| INVALID_LATEX | 不正なLaTeX構文 | warning |
| CONVERSION_FAILED | MathML変換失敗 | warning |
| VALIDATION_ERROR | 入力検証エラー | warning |
| CONTAINER_NOT_FOUND | コンテナ要素が見つからない | error |

### 9.3 エラーオブジェクト例

```json
{
    "code": "INVALID_LATEX",
    "message": "不正なLaTeX構文が含まれています",
    "severity": "warning",
    "context": {
        "latex": "\\frac{1}{",
        "position": 8
    },
    "timestamp": 1736583600000
}
```

## 10. ログデータモデル

### 10.1 ログエントリ構造

```typescript
interface LogEntry {
    level: 'debug' | 'info' | 'warn' | 'error';
    message: string;
    component: string;
    data?: any;
    timestamp: number;
}
```

### 10.2 ログ例

```json
{
    "level": "info",
    "message": "Math Entry Interaction initialized",
    "component": "mathEntryInteraction",
    "data": {
        "id": "interaction_1",
        "version": "2.8.0"
    },
    "timestamp": 1736583600000
}
```

## 11. キャッシュデータモデル

### 11.1 キャッシュ構造

```typescript
interface CacheEntry {
    key: string;
    value: any;
    expires: number;
    created: number;
}
```

### 11.2 キャッシュ例

```json
{
    "key": "mathEntry_state_interaction_1",
    "value": {
        "response": {
            "base": {
                "string": "x^2 + y^2 = r^2"
            }
        }
    },
    "expires": 1736587200000,
    "created": 1736583600000
}
```

## 12. データバリデーション

### 12.1 レスポンスバリデーション

```javascript
function validateResponse(response) {
    if (!response || !response.base) {
        return {
            valid: false,
            errors: ['Response must have a base property']
        };
    }

    if (typeof response.base.string !== 'string') {
        return {
            valid: false,
            errors: ['Response base.string must be a string']
        };
    }

    // LaTeX構文の基本チェック
    var latex = response.base.string;
    var unclosedBraces = (latex.match(/{/g) || []).length -
                         (latex.match(/}/g) || []).length;

    if (unclosedBraces !== 0) {
        return {
            valid: false,
            errors: ['Unclosed braces in LaTeX']
        };
    }

    return {
        valid: true,
        errors: []
    };
}
```

### 12.2 プロパティバリデーション

```javascript
function validateProperties(properties) {
    var errors = [];

    // 必須プロパティチェック
    if (typeof properties.reviewMode === 'undefined') {
        errors.push('reviewMode is required');
    }

    // 型チェック
    Object.keys(properties).forEach(function(key) {
        if (key.startsWith('tool_')) {
            if (typeof properties[key] !== 'boolean') {
                errors.push(key + ' must be a boolean');
            }
        }
    });

    // mathStyleの値チェック
    var validStyles = ['default', 'text', 'display'];
    if (properties.mathStyle && validStyles.indexOf(properties.mathStyle) === -1) {
        errors.push('mathStyle must be one of: ' + validStyles.join(', '));
    }

    return {
        valid: errors.length === 0,
        errors: errors
    };
}
```

## 13. データ変換

### 13.1 MathML → LaTeX

```javascript
// 入力: MathML
var mathml = '<math><mfrac><mn>1</mn><mn>2</mn></mfrac></math>';

// 変換
var latex = MathMLToLaTeX.convert(mathml);

// 出力: LaTeX
// "\\frac{1}{2}"
```

### 13.2 LaTeX → 表示テキスト

```javascript
// 入力: LaTeX
var latex = "\\frac{1}{2}";

// 変換（音声読み上げ用）
var text = latexToText(latex);

// 出力: テキスト
// "1 分の 2"
```

## 14. データ永続化

### 14.1 LocalStorage

```javascript
// 保存
localStorage.setItem('mathEntry_' + interactionId, JSON.stringify({
    response: this.getResponse(),
    timestamp: Date.now()
}));

// 読み込み
var saved = localStorage.getItem('mathEntry_' + interactionId);
if (saved) {
    var data = JSON.parse(saved);
    this.setState(data);
}
```

### 14.2 サーバー保存

```javascript
// 保存
fetch('/api/save-response', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        interactionId: this.id,
        response: this.getResponse(),
        timestamp: Date.now()
    })
});

// 読み込み
fetch('/api/load-response?id=' + this.id)
    .then(response => response.json())
    .then(data => this.setState(data));
```

## 15. 関連ドキュメント

- [システム概要設計書](./01_overview.md)
- [アーキテクチャ設計書](./02_architecture.md)
- [Creator詳細設計書](./03_creator_design.md)
- [Runtime詳細設計書](./04_runtime_design.md)

## 16. 改訂履歴

| バージョン | 日付 | 変更内容 | 作成者 |
|-----------|------|---------|--------|
| 1.0 | 2026-01-11 | 初版作成 | Claude |
