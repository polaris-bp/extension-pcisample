# Math Entry Interaction - Runtime詳細設計書

## 1. ドキュメント情報

| 項目 | 内容 |
|------|------|
| ドキュメント名 | Math Entry Interaction Runtime詳細設計書 |
| バージョン | 2.8.0 |
| 作成日 | 2026-01-11 |

## 2. Runtime概要

Runtime は、受験者が実際に数式を入力・編集するための実行環境です。MathQuillライブラリを活用し、直感的な数式入力体験を提供します。

## 3. コンポーネント詳細

### 3.1 mathEntryInteraction.js

#### 3.1.1 目的
Runtime のメインロジックを実装し、数式入力インターフェースを提供します。

#### 3.1.2 モジュール構造

```javascript
define([
    'IMSGlobal/jquery_2_1_1',
    'mathEntryInteraction/runtime/mathquill/mathquill',
    'mathEntryInteraction/runtime/mathml-to-latex/mathml-to-latex',
    'mathEntryInteraction/runtime/helper/mathInPrompt',
    'mathEntryInteraction/runtime/helper/ambiguousSymbols',
    'css!mathEntryInteraction/runtime/css/mathEntryInteraction'
], function($, MathQuill, MathMLToLaTeX, mathInPrompt, ambiguousSymbols) {
    'use strict';

    var mathEntryInteraction = {
        // 実装
    };

    return mathEntryInteraction;
});
```

#### 3.1.3 主要メソッド

##### initialize(id, config, state)
```javascript
/**
 * インタラクションを初期化
 * @param {String} id - インタラクションID
 * @param {Object} config - 設定オブジェクト
 * @param {Object} state - 状態オブジェクト
 */
initialize: function(id, config, state) {
    this.id = id;
    this.config = config;
    this.state = state;
    this.container = document.getElementById(id);

    // MathQuillの初期化
    this.initMathQuill();

    // ツールバーの初期化
    this.initToolbar();

    // イベントハンドラの設定
    this.initEventHandlers();

    // プロンプト内の数式をレンダリング
    this.renderPromptMath();

    // 既存の回答を復元
    if (state && state.response) {
        this.setState(state);
    }
}
```

##### initMathQuill()
```javascript
/**
 * MathQuillエディタを初期化
 */
initMathQuill: function() {
    var self = this;
    var MQ = MathQuill.getInterface(2);

    // エディタ要素を作成
    var $editorContainer = $('<span class="math-editor"></span>');
    $(this.container).find('.math-entry-container').append($editorContainer);

    // MathQuillフィールドを初期化
    this.mathField = MQ.MathField($editorContainer[0], {
        spaceBehavesLikeTab: true,
        leftRightIntoCmdGoes: 'up',
        restrictMismatchedBrackets: true,
        sumStartsWithNEquals: true,
        supSubsRequireOperand: true,
        charsThatBreakOutOfSupSub: '+-=<>',
        autoSubscriptNumerals: true,

        handlers: {
            edit: function() {
                self.onEdit();
            },
            enter: function() {
                self.onEnter();
            }
        }
    });

    // カスタムスタイルの適用
    this.applyMathStyle();
}
```

##### initToolbar()
```javascript
/**
 * 数学ツールバーを初期化
 */
initToolbar: function() {
    var self = this;
    var $toolbar = $('<div class="math-toolbar"></div>');
    var config = this.config;

    // 各ツールボタンを作成
    var tools = [
        {name: 'sqrt', label: '√', latex: '\\sqrt{}', enabled: config.tool_sqrt},
        {name: 'frac', label: 'a/b', latex: '\\frac{}{}', enabled: config.tool_frac},
        {name: 'exp', label: 'x^n', latex: '^{}', enabled: config.tool_exp},
        {name: 'log', label: 'log', latex: '\\log', enabled: config.tool_log},
        {name: 'ln', label: 'ln', latex: '\\ln', enabled: config.tool_ln},
        {name: 'e', label: 'e', latex: 'e', enabled: config.tool_e},
        {name: 'infinity', label: '∞', latex: '\\infty', enabled: config.tool_infinity},
        {name: 'lbrack', label: '(', latex: '(', enabled: config.tool_lbrack},
        {name: 'rbrack', label: ')', latex: ')', enabled: config.tool_rbrack},
        {name: 'pi', label: 'π', latex: '\\pi', enabled: config.tool_pi},
        {name: 'cos', label: 'cos', latex: '\\cos', enabled: config.tool_cos},
        {name: 'sin', label: 'sin', latex: '\\sin', enabled: config.tool_sin},
        {name: 'lte', label: '≤', latex: '\\le', enabled: config.tool_lte},
        {name: 'gte', label: '≥', latex: '\\ge', enabled: config.tool_gte},
        {name: 'times', label: '×', latex: '\\times', enabled: config.tool_times},
        {name: 'divide', label: '÷', latex: '\\div', enabled: config.tool_divide},
        {name: 'plusminus', label: '±', latex: '\\pm', enabled: config.tool_plusminus},
        {name: 'matrix', label: '□', latex: '\\matrix', enabled: config.tool_matrix}
    ];

    tools.forEach(function(tool) {
        if (tool.enabled) {
            var $button = $('<button type="button" class="tool-btn" data-latex="' +
                          tool.latex + '">' + tool.label + '</button>');

            $button.on('click', function() {
                self.insertLatex(tool.latex);
            });

            $toolbar.append($button);
        }
    });

    $(this.container).find('.math-entry-container').prepend($toolbar);
}
```

##### insertLatex(latex)
```javascript
/**
 * LaTeXコマンドを挿入
 * @param {String} latex - 挿入するLaTeXコマンド
 */
insertLatex: function(latex) {
    this.mathField.cmd(latex);
    this.mathField.focus();
}
```

##### onEdit()
```javascript
/**
 * エディタの編集イベントハンドラ
 */
onEdit: function() {
    var latex = this.mathField.latex();

    // 曖昧な記号の処理
    latex = ambiguousSymbols.process(latex, this.config);

    // 空白文字の処理
    if (!this.config.authorizeWhiteSpace) {
        latex = latex.replace(/\s/g, '');
    }

    // 自動折り返し
    if (this.config.autoWrap) {
        this.applyAutoWrap();
    }

    // 変更通知
    this.trigger('responseChange', {
        response: latex
    });
}
```

##### onEnter()
```javascript
/**
 * Enterキー押下時のハンドラ
 */
onEnter: function() {
    if (this.config.enableLineBreaks) {
        // 改行を許可
        this.mathField.cmd('\\\\');
    } else {
        // 提出またはフォーカス移動
        this.trigger('enter');
    }
}
```

##### getResponse()
```javascript
/**
 * レスポンスデータを取得
 * @returns {Object} レスポンスオブジェクト
 */
getResponse: function() {
    var latex = this.mathField.latex();

    // 空白処理
    if (!this.config.authorizeWhiteSpace) {
        latex = latex.replace(/\s/g, '');
    }

    return {
        base: {
            string: latex
        }
    };
}
```

##### setState(state)
```javascript
/**
 * 状態を設定（既存の回答を復元）
 * @param {Object} state - 状態オブジェクト
 */
setState: function(state) {
    if (state && state.response && state.response.base) {
        var latex = state.response.base.string;

        // MathMLの場合はLaTeXに変換
        if (this.isMathML(latex)) {
            latex = MathMLToLaTeX.convert(latex);
        }

        this.mathField.latex(latex);
    }
}
```

##### getState()
```javascript
/**
 * 現在の状態を取得
 * @returns {Object} 状態オブジェクト
 */
getState: function() {
    return {
        response: this.getResponse()
    };
}
```

##### destroy()
```javascript
/**
 * インタラクションを破棄
 */
destroy: function() {
    // MathFieldを破棄
    if (this.mathField) {
        $(this.mathField.el()).remove();
        this.mathField = null;
    }

    // イベントリスナーを削除
    this.off();

    // コンテナをクリア
    $(this.container).empty();
}
```

##### resetResponse()
```javascript
/**
 * レスポンスをリセット
 */
resetResponse: function() {
    if (this.mathField) {
        this.mathField.latex('');
    }
}
```

### 3.2 Helper Modules

#### 3.2.1 mathInPrompt.js

**目的**: プロンプト内のLaTeX数式をレンダリング

```javascript
define(['mathEntryInteraction/runtime/mathquill/mathquill'], function(MathQuill) {
    'use strict';

    var MQ = MathQuill.getInterface(2);

    return {
        /**
         * プロンプト内の数式をレンダリング
         * @param {jQuery} $container - コンテナ要素
         */
        render: function($container) {
            // [latex]...[/latex] タグを検索
            $container.find('[data-math]').each(function() {
                var $elem = $(this);
                var latex = $elem.attr('data-math');

                // MathQuill StaticMathでレンダリング
                var mathField = MQ.StaticMath($elem[0]);
                mathField.latex(latex);
            });

            // インラインLaTeX記法 \( ... \) を処理
            $container.html($container.html().replace(
                /\\\((.*?)\\\)/g,
                function(match, latex) {
                    return '<span class="math-static" data-math="' +
                           latex + '"></span>';
                }
            ));

            // 新しく追加された要素をレンダリング
            $container.find('.math-static[data-math]').each(function() {
                var $elem = $(this);
                var latex = $elem.attr('data-math');
                var mathField = MQ.StaticMath($elem[0]);
                mathField.latex(latex);
            });
        }
    };
});
```

#### 3.2.2 ambiguousSymbols.js

**目的**: 曖昧な記号（×、÷など）の処理

```javascript
define([], function() {
    'use strict';

    return {
        /**
         * 曖昧な記号を処理
         * @param {String} latex - LaTeX文字列
         * @param {Object} config - 設定オブジェクト
         * @returns {String} 処理後のLaTeX文字列
         */
        process: function(latex, config) {
            // × 記号の処理
            if (config.tool_times) {
                // \times を × として扱う
            } else {
                // × を * として扱う
                latex = latex.replace(/\\times/g, '*');
            }

            // ÷ 記号の処理
            if (config.tool_divide) {
                // \div を ÷ として扱う
            } else {
                // ÷ を / として扱う
                latex = latex.replace(/\\div/g, '/');
            }

            return latex;
        },

        /**
         * 記号の表示形式を取得
         * @param {String} operator - 演算子
         * @param {Object} config - 設定オブジェクト
         * @returns {String} 表示用LaTeX
         */
        getDisplaySymbol: function(operator, config) {
            var symbolMap = {
                '*': config.tool_times ? '\\times' : '\\cdot',
                '/': config.tool_divide ? '\\div' : '/',
                '+-': config.tool_plusminus ? '\\pm' : '\\pm'
            };

            return symbolMap[operator] || operator;
        }
    };
});
```

### 3.3 Format Converter

#### 3.3.1 mathml-to-latex 統合

**目的**: MathMLからLaTeXへの変換

```javascript
/**
 * MathMLをLaTeXに変換
 * @param {String} mathml - MathML文字列
 * @returns {String} LaTeX文字列
 */
convertMathMLToLaTeX: function(mathml) {
    try {
        // mathml-to-latexライブラリを使用
        var latex = MathMLToLaTeX.convert(mathml);

        // 変換後の調整
        latex = this.cleanupConvertedLaTeX(latex);

        return latex;
    } catch (error) {
        console.error('MathML conversion failed:', error);
        return '';
    }
}

/**
 * 変換後のLaTeXをクリーンアップ
 * @param {String} latex - LaTeX文字列
 * @returns {String} クリーンアップ後のLaTeX文字列
 */
cleanupConvertedLaTeX: function(latex) {
    // 余分な空白を削除
    latex = latex.trim();

    // 特殊文字のエスケープ処理
    // ... 必要に応じて実装

    return latex;
}

/**
 * 文字列がMathMLかどうかを判定
 * @param {String} str - 判定する文字列
 * @returns {Boolean} MathMLの場合true
 */
isMathML: function(str) {
    return str && (
        str.indexOf('<math') !== -1 ||
        str.indexOf('<mml:math') !== -1
    );
}
```

## 4. MathQuill設定詳細

### 4.1 基本設定

```javascript
{
    // タブのような動作
    spaceBehavesLikeTab: true,

    // 左右矢印キーの動作
    leftRightIntoCmdGoes: 'up',

    // 括弧の不一致を制限
    restrictMismatchedBrackets: true,

    // Σ記号の初期値
    sumStartsWithNEquals: true,

    // 上付き/下付き文字にオペランドを要求
    supSubsRequireOperand: true,

    // 上付き/下付き文字から抜け出す文字
    charsThatBreakOutOfSupSub: '+-=<>',

    // 数字を自動的に下付き文字に
    autoSubscriptNumerals: true
}
```

### 4.2 イベントハンドラ設定

```javascript
handlers: {
    /**
     * 編集時に呼び出される
     */
    edit: function() {
        // 編集内容を処理
    },

    /**
     * Enterキー押下時に呼び出される
     */
    enter: function() {
        // Enter動作を処理
    },

    /**
     * フォーカス取得時に呼び出される
     */
    focus: function() {
        // フォーカスイベントを処理
    },

    /**
     * フォーカス喪失時に呼び出される
     */
    blur: function() {
        // ブラーイベントを処理
    },

    /**
     * 上矢印キー押下時に呼び出される
     */
    upOutOf: function() {
        // 上方向への移動を処理
    },

    /**
     * 下矢印キー押下時に呼び出される
     */
    downOutOf: function() {
        // 下方向への移動を処理
    }
}
```

### 4.3 キーボードショートカット

| ショートカット | 機能 |
|--------------|------|
| Space | 次の入力フィールドへ移動 |
| ^ | 上付き文字入力 |
| _ | 下付き文字入力 |
| / | 分数入力 |
| @ | 平方根入力 |
| Ctrl+Z | 元に戻す |
| Ctrl+Y | やり直し |
| Ctrl+A | すべて選択 |
| Ctrl+C | コピー |
| Ctrl+X | 切り取り |
| Ctrl+V | 貼り付け |

## 5. スタイリング

### 5.1 CSS構造

```css
/* メインコンテナ */
.math-entry-container {
    position: relative;
    padding: 10px;
    background: #fff;
    border: 1px solid #ccc;
    border-radius: 4px;
}

/* ツールバー */
.math-toolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
    margin-bottom: 10px;
    padding: 5px;
    background: #f5f5f5;
    border-radius: 3px;
}

.math-toolbar .tool-btn {
    min-width: 40px;
    padding: 5px 10px;
    background: #fff;
    border: 1px solid #ccc;
    border-radius: 3px;
    cursor: pointer;
    transition: all 0.2s;
}

.math-toolbar .tool-btn:hover {
    background: #e9e9e9;
    border-color: #999;
}

.math-toolbar .tool-btn:active {
    background: #ddd;
}

/* MathQuillエディタ */
.math-editor {
    display: block;
    min-height: 50px;
    padding: 10px;
    font-size: 18px;
    line-height: 1.5;
    background: #fff;
    border: 1px solid #ddd;
    border-radius: 3px;
}

.math-editor.mq-focused {
    border-color: #4a90e2;
    box-shadow: 0 0 5px rgba(74, 144, 226, 0.3);
}

/* 数式スタイル */
.math-editor.mq-math-mode {
    font-family: 'Symbola', 'Times New Roman', serif;
}

/* カーソル */
.mq-cursor {
    border-left: 1px solid #000;
    animation: blink 1s step-end infinite;
}

@keyframes blink {
    50% { opacity: 0; }
}

/* 選択範囲 */
.mq-selection {
    background: #b3d7ff;
}

/* 自動折り返し */
.math-editor.auto-wrap {
    white-space: normal;
    word-wrap: break-word;
}

/* レビューモード */
.math-entry-container.review-mode {
    pointer-events: none;
    opacity: 0.7;
}

.math-entry-container.review-mode .math-toolbar {
    display: none;
}
```

### 5.2 SCSS構造

```scss
$primary-color: #4a90e2;
$border-color: #ccc;
$background-color: #fff;
$toolbar-bg: #f5f5f5;

.math-entry-container {
    position: relative;
    padding: 10px;
    background: $background-color;
    border: 1px solid $border-color;
    border-radius: 4px;

    .math-toolbar {
        display: flex;
        flex-wrap: wrap;
        gap: 5px;
        margin-bottom: 10px;
        padding: 5px;
        background: $toolbar-bg;
        border-radius: 3px;

        .tool-btn {
            min-width: 40px;
            padding: 5px 10px;
            background: $background-color;
            border: 1px solid $border-color;
            border-radius: 3px;
            cursor: pointer;
            transition: all 0.2s;

            &:hover {
                background: darken($background-color, 5%);
                border-color: darken($border-color, 20%);
            }

            &:active {
                background: darken($background-color, 10%);
            }
        }
    }

    .math-editor {
        display: block;
        min-height: 50px;
        padding: 10px;
        font-size: 18px;
        line-height: 1.5;
        background: $background-color;
        border: 1px solid lighten($border-color, 10%);
        border-radius: 3px;

        &.mq-focused {
            border-color: $primary-color;
            box-shadow: 0 0 5px rgba($primary-color, 0.3);
        }

        &.auto-wrap {
            white-space: normal;
            word-wrap: break-word;
        }
    }

    &.review-mode {
        pointer-events: none;
        opacity: 0.7;

        .math-toolbar {
            display: none;
        }
    }
}
```

## 6. レスポンスデータ形式

### 6.1 基本形式

```javascript
{
    base: {
        string: "x^2 + y^2 = r^2"  // LaTeX形式
    }
}
```

### 6.2 複数行の場合

```javascript
{
    base: {
        string: "x + y = 10 \\\\ x - y = 2"  // \\\\ で改行
    }
}
```

### 6.3 空の場合

```javascript
{
    base: {
        string: ""
    }
}
```

## 7. 処理フロー

### 7.1 初期化フロー

```
QTI読み込み
    ↓
DOM解析
    ↓
initialize() 呼び出し
    ↓
設定の読み込み
    ↓
MathQuill初期化
    ↓
ツールバー生成
    ↓
イベントリスナー設定
    ↓
既存レスポンス復元（あれば）
    ↓
準備完了
```

### 7.2 入力フロー

```
ユーザー入力
    ↓
MathQuill edit イベント
    ↓
onEdit() 呼び出し
    ↓
LaTeX取得
    ↓
曖昧な記号処理
    ↓
空白処理
    ↓
自動折り返し
    ↓
responseChange イベント発火
    ↓
TAO Platform へ通知
```

### 7.3 提出フロー

```
提出ボタン押下
    ↓
getResponse() 呼び出し
    ↓
LaTeX取得
    ↓
データ整形
    ↓
レスポンスオブジェクト生成
    ↓
TAO Platform へ送信
    ↓
評価処理
```

## 8. エラーハンドリング

### 8.1 初期化エラー

```javascript
initialize: function(id, config, state) {
    try {
        if (!document.getElementById(id)) {
            throw new Error('Container element not found: ' + id);
        }

        if (!MathQuill) {
            throw new Error('MathQuill library not loaded');
        }

        // 初期化処理
        this.initMathQuill();
        this.initToolbar();
        // ...

    } catch (error) {
        console.error('Initialization failed:', error);
        this.showError('数式エディタの初期化に失敗しました。');
    }
}
```

### 8.2 変換エラー

```javascript
convertMathMLToLaTeX: function(mathml) {
    try {
        return MathMLToLaTeX.convert(mathml);
    } catch (error) {
        console.error('MathML conversion error:', error);
        console.error('MathML input:', mathml);

        // フォールバック: 元の文字列を返す
        return '';
    }
}
```

### 8.3 入力検証エラー

```javascript
validateInput: function(latex) {
    var errors = [];

    // 長さチェック
    if (latex.length > 1000) {
        errors.push('数式が長すぎます（最大1000文字）');
    }

    // 不正な文字チェック
    var invalidChars = /[<>]/;
    if (invalidChars.test(latex)) {
        errors.push('不正な文字が含まれています');
    }

    return errors;
}
```

## 9. パフォーマンス最適化

### 9.1 遅延読み込み

```javascript
// 大きなライブラリは必要時にのみロード
if (needsMatrixSupport) {
    require(['mathEntryInteraction/runtime/lib/matrix'], function(matrix) {
        // 行列機能を有効化
    });
}
```

### 9.2 デバウンス処理

```javascript
onEdit: function() {
    clearTimeout(this.editTimer);
    this.editTimer = setTimeout(function() {
        // 実際の処理
        this.processEdit();
    }.bind(this), 300);
}
```

### 9.3 メモリ管理

```javascript
destroy: function() {
    // イベントリスナーの削除
    this.off();

    // MathFieldの破棄
    if (this.mathField) {
        $(this.mathField.el()).remove();
        this.mathField = null;
    }

    // 参照のクリア
    this.container = null;
    this.config = null;
    this.state = null;
}
```

## 10. アクセシビリティ

### 10.1 キーボード操作

- すべての機能をキーボードで操作可能
- Tab キーでフォーカス移動
- ショートカットキーのサポート

### 10.2 スクリーンリーダー対応

```html
<div role="application" aria-label="数式入力エディタ">
    <div class="math-toolbar" role="toolbar" aria-label="数式ツール">
        <button aria-label="平方根を挿入">√</button>
        <button aria-label="分数を挿入">a/b</button>
    </div>
    <div class="math-editor" role="textbox" aria-label="数式入力欄"></div>
</div>
```

### 10.3 代替テキスト

```javascript
// MathQuillの内容を音声読み上げ用テキストに変換
getAccessibleText: function() {
    var latex = this.mathField.latex();
    return this.latexToText(latex);
}

latexToText: function(latex) {
    var text = latex
        .replace(/\\frac{([^}]+)}{([^}]+)}/g, '$1 分の $2')
        .replace(/\\sqrt{([^}]+)}/g, 'ルート $1')
        .replace(/\^{([^}]+)}/g, 'の $1 乗')
        .replace(/\\pi/g, 'パイ')
        .replace(/\\times/g, 'かける')
        .replace(/\\div/g, 'わる');

    return text;
}
```

## 11. ブラウザ互換性

### 11.1 対応ブラウザ

| ブラウザ | 最小バージョン |
|---------|---------------|
| Chrome | 60+ |
| Firefox | 55+ |
| Safari | 11+ |
| Edge | 79+ (Chromium版) |

### 11.2 Polyfill

```javascript
// ES6機能のPolyfill
if (!Array.prototype.find) {
    require(['mathEntryInteraction/runtime/polyfill/polyfill.min'], function() {
        // Polyfill読み込み後に初期化
    });
}
```

## 12. テスト設計

### 12.1 ユニットテスト対象

- initialize()
- getResponse()
- setState()
- LaTeX変換
- 入力検証
- エラーハンドリング

### 12.2 統合テスト対象

- MathQuill連携
- ツールバー操作
- キーボード入力
- レスポンス提出
- 状態復元

### 12.3 E2Eテスト対象

- 完全な入力フロー
- 様々な数式の入力
- ブラウザ互換性
- アクセシビリティ

## 13. 関連ドキュメント

- [システム概要設計書](./01_overview.md)
- [アーキテクチャ設計書](./02_architecture.md)
- [Creator詳細設計書](./03_creator_design.md)
- [データモデル設計書](./05_data_model.md)

## 14. 改訂履歴

| バージョン | 日付 | 変更内容 | 作成者 |
|-----------|------|---------|--------|
| 1.0 | 2026-01-11 | 初版作成 | Claude |
