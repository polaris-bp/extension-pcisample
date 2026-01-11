# Math Entry Interaction - インターフェース設計書

## 1. ドキュメント情報

| 項目 | 内容 |
|------|------|
| ドキュメント名 | Math Entry Interaction インターフェース設計書 |
| バージョン | 2.8.0 |
| 作成日 | 2026-01-11 |

## 2. インターフェース概要

本ドキュメントでは、Math Entry Interactionの以下のインターフェースについて定義します：

1. **PCI API** - TAOプラットフォームとのインターフェース
2. **Creator API** - Creator固有のインターフェース
3. **Runtime API** - Runtime固有のインターフェース
4. **外部ライブラリAPI** - MathQuill等の外部ライブラリとのインターフェース
5. **イベントAPI** - イベントベースの通信インターフェース

## 3. PCI標準API

### 3.1 IMS PCI インターフェース仕様

#### 3.1.1 Creator インターフェース

**TypeScript定義**:
```typescript
interface PCICreator {
    /**
     * PCI タイプ識別子を取得
     */
    getTypeIdentifier(): string;

    /**
     * Widget プロトタイプを取得
     */
    getWidget(): any;

    /**
     * デフォルトプロパティを取得
     */
    getDefaultProperties(): MathEntryProperties;

    /**
     * インスタンス作成後のコールバック
     */
    afterCreate(pci: PCIInstance): void;

    /**
     * マークアップテンプレートを取得
     */
    getMarkupTemplate(): Function;

    /**
     * マークアップデータを取得
     */
    getMarkupData(pci: PCIInstance, defaultData: any): any;
}
```

**実装例**:
```javascript
var mathEntryInteractionCreator = {
    getTypeIdentifier: function() {
        return 'mathEntryInteraction';
    },

    getWidget: function() {
        return Widget;
    },

    getDefaultProperties: function() {
        return {
            reviewMode: true,
            authorizeWhiteSpace: false,
            // ...その他のプロパティ
        };
    },

    afterCreate: function(pci) {
        // 作成後の処理
    },

    getMarkupTemplate: function() {
        return markupTpl;
    },

    getMarkupData: function(pci, defaultData) {
        return _.extend(defaultData, {
            prompt: pci.data('prompt')
        });
    }
};
```

#### 3.1.2 Runtime インターフェース

**TypeScript定義**:
```typescript
interface PCIRuntime {
    /**
     * インタラクションを初期化
     * @param id インタラクションID
     * @param config 設定オブジェクト
     * @param state 状態オブジェクト
     */
    initialize(id: string, config: MathEntryProperties, state?: MathEntryState): void;

    /**
     * レスポンスを取得
     */
    getResponse(): MathEntryResponse;

    /**
     * 状態を設定
     * @param state 状態オブジェクト
     */
    setState(state: MathEntryState): void;

    /**
     * 状態を取得
     */
    getState(): MathEntryState;

    /**
     * レスポンスをリセット
     */
    resetResponse(): void;

    /**
     * インタラクションを破棄
     */
    destroy(): void;

    /**
     * イベントリスナーを登録
     * @param event イベント名
     * @param callback コールバック関数
     */
    on(event: string, callback: Function): void;

    /**
     * イベントリスナーを解除
     * @param event イベント名
     * @param callback コールバック関数
     */
    off(event?: string, callback?: Function): void;

    /**
     * イベントを発火
     * @param event イベント名
     * @param data イベントデータ
     */
    trigger(event: string, data?: any): void;
}
```

**実装例**:
```javascript
var mathEntryInteraction = {
    initialize: function(id, config, state) {
        this.id = id;
        this.config = config;
        this.initMathQuill();
        this.initToolbar();
        if (state) {
            this.setState(state);
        }
    },

    getResponse: function() {
        return {
            base: {
                string: this.mathField.latex()
            }
        };
    },

    setState: function(state) {
        if (state && state.response) {
            this.mathField.latex(state.response.base.string);
        }
    },

    getState: function() {
        return {
            response: this.getResponse()
        };
    },

    resetResponse: function() {
        this.mathField.latex('');
    },

    destroy: function() {
        this.off();
        $(this.mathField.el()).remove();
        this.mathField = null;
    },

    on: function(event, callback) {
        // イベントリスナー登録
    },

    off: function(event, callback) {
        // イベントリスナー解除
    },

    trigger: function(event, data) {
        // イベント発火
    }
};
```

## 4. Creator API

### 4.1 Widget API

**TypeScript定義**:
```typescript
interface WidgetAPI {
    /**
     * Widgetを初期化
     */
    initCreator(): void;

    /**
     * 状態を登録
     * @param states 状態オブジェクト
     */
    registerStates(states: any): void;

    /**
     * 状態を変更
     * @param stateName 状態名
     */
    changeState(stateName: string): void;

    /**
     * プロパティを更新
     * @param name プロパティ名
     * @param value プロパティ値
     */
    updateProperty(name: string, value: any): void;

    /**
     * フォームを初期化
     */
    initForm(): void;

    /**
     * フォームを破棄
     */
    destroyForm(): void;

    /**
     * バリデーションエラーを表示
     * @param errors エラー配列
     */
    showValidationErrors(errors: string[]): void;

    /**
     * エラーメッセージを表示
     * @param message エラーメッセージ
     */
    showError(message: string): void;
}
```

**使用例**:
```javascript
// Widget初期化
widget.initCreator();

// 状態変更
widget.changeState('question');

// プロパティ更新
widget.updateProperty('tool_matrix', true);

// エラー表示
widget.showError('プロパティの更新に失敗しました');
```

### 4.2 State API

**TypeScript定義**:
```typescript
interface StateAPI {
    /**
     * 状態に入る時の処理
     */
    enter(): void;

    /**
     * 状態から出る時の処理
     */
    exit(): void;

    /**
     * フォームを初期化
     */
    initForm(): void;

    /**
     * フォームイベントを初期化
     */
    initFormEvents(): void;

    /**
     * フォームを破棄
     */
    destroyForm(): void;
}
```

**実装例**:
```javascript
var QuestionState = {
    enter: function() {
        this.initForm();
    },

    exit: function() {
        this.destroyForm();
    },

    initForm: function() {
        var $form = this.widget.$form;
        $form.html(formTpl(this.widget.element.properties));
        this.initFormEvents();
    },

    initFormEvents: function() {
        var widget = this.widget;
        widget.$form.on('change', 'input', function() {
            var name = $(this).attr('name');
            var value = $(this).val();
            widget.updateProperty(name, value);
        });
    },

    destroyForm: function() {
        this.widget.$form.empty();
    }
};
```

## 5. Runtime API

### 5.1 MathField API

**TypeScript定義**:
```typescript
interface MathFieldAPI {
    /**
     * LaTeXを取得
     */
    latex(): string;

    /**
     * LaTeXを設定
     * @param latex LaTeX文字列
     */
    latex(latex: string): void;

    /**
     * コマンドを挿入
     * @param latex LaTeXコマンド
     */
    cmd(latex: string): void;

    /**
     * テキストを入力
     * @param text テキスト
     */
    write(text: string): void;

    /**
     * フォーカスを設定
     */
    focus(): void;

    /**
     * フォーカスを解除
     */
    blur(): void;

    /**
     * 選択範囲を取得
     */
    getSelection(): string;

    /**
     * すべて選択
     */
    selectAll(): void;

    /**
     * クリア
     */
    clear(): void;

    /**
     * 要素を取得
     */
    el(): HTMLElement;
}
```

**使用例**:
```javascript
// LaTeX取得
var latex = mathField.latex();
// "x^2 + y^2 = r^2"

// LaTeX設定
mathField.latex('\\frac{1}{2}');

// コマンド挿入
mathField.cmd('\\sqrt');

// テキスト入力
mathField.write('x + y');

// フォーカス
mathField.focus();

// クリア
mathField.clear();
```

### 5.2 Toolbar API

**TypeScript定義**:
```typescript
interface ToolbarAPI {
    /**
     * ツールバーを初期化
     */
    initToolbar(): void;

    /**
     * ツールボタンを追加
     * @param tool ツール定義
     */
    addTool(tool: ToolDefinition): void;

    /**
     * ツールボタンを削除
     * @param name ツール名
     */
    removeTool(name: string): void;

    /**
     * ツールを有効化
     * @param name ツール名
     */
    enableTool(name: string): void;

    /**
     * ツールを無効化
     * @param name ツール名
     */
    disableTool(name: string): void;

    /**
     * LaTeXを挿入
     * @param latex LaTeXコマンド
     */
    insertLatex(latex: string): void;
}
```

**使用例**:
```javascript
// ツールバー初期化
this.initToolbar();

// ツール追加
this.addTool({
    name: 'custom',
    label: '∑',
    latex: '\\sum',
    enabled: true
});

// LaTeX挿入
this.insertLatex('\\sqrt{}');

// ツール無効化
this.disableTool('matrix');
```

### 5.3 Helper API

#### 5.3.1 mathInPrompt API

**TypeScript定義**:
```typescript
interface MathInPromptAPI {
    /**
     * プロンプト内の数式をレンダリング
     * @param $container コンテナ要素
     */
    render($container: JQuery): void;
}
```

**使用例**:
```javascript
// プロンプト内の数式をレンダリング
mathInPrompt.render($('.prompt'));
```

#### 5.3.2 ambiguousSymbols API

**TypeScript定義**:
```typescript
interface AmbiguousSymbolsAPI {
    /**
     * 曖昧な記号を処理
     * @param latex LaTeX文字列
     * @param config 設定オブジェクト
     */
    process(latex: string, config: MathEntryProperties): string;

    /**
     * 表示記号を取得
     * @param operator 演算子
     * @param config 設定オブジェクト
     */
    getDisplaySymbol(operator: string, config: MathEntryProperties): string;
}
```

**使用例**:
```javascript
// 曖昧な記号を処理
var processed = ambiguousSymbols.process('x \\times y', config);

// 表示記号を取得
var symbol = ambiguousSymbols.getDisplaySymbol('*', config);
// "\\times" または "\\cdot"
```

## 6. 外部ライブラリAPI

### 6.1 MathQuill API

**公式ドキュメント**: http://mathquill.com/

**基本使用法**:
```javascript
var MQ = MathQuill.getInterface(2);

// MathField作成
var mathField = MQ.MathField(element, {
    handlers: {
        edit: function() {
            // 編集イベント
        }
    }
});

// StaticMath作成（読み取り専用）
var staticMath = MQ.StaticMath(element);
staticMath.latex('x^2 + y^2 = r^2');
```

### 6.2 mathml-to-latex API

**基本使用法**:
```javascript
// MathMLをLaTeXに変換
var latex = MathMLToLaTeX.convert(mathmlString);

// 例
var mathml = '<math><mfrac><mn>1</mn><mn>2</mn></mfrac></math>';
var latex = MathMLToLaTeX.convert(mathml);
// 結果: "\\frac{1}{2}"
```

### 6.3 Lodash API

**主要使用関数**:
```javascript
// オブジェクト拡張
_.extend(target, source);

// ディープクローン
_.cloneDeep(obj);

// 配列フィルタ
_.filter(array, predicate);

// オブジェクトマップ
_.mapValues(obj, iteratee);

// デバウンス
_.debounce(func, wait);
```

### 6.4 Handlebars API

**テンプレート使用法**:
```javascript
// テンプレートコンパイル
var template = Handlebars.compile(templateString);

// レンダリング
var html = template(data);

// ヘルパー登録
Handlebars.registerHelper('if_eq', function(a, b, opts) {
    if (a === b) {
        return opts.fn(this);
    } else {
        return opts.inverse(this);
    }
});
```

## 7. イベントAPI

### 7.1 イベント種類

#### 7.1.1 responseChange

**発火タイミング**: レスポンスが変更された時

**イベントデータ**:
```typescript
{
    response: MathEntryResponse;
}
```

**使用例**:
```javascript
interaction.on('responseChange', function(e) {
    console.log('Response changed:', e.response);
});
```

#### 7.1.2 propertiesChange

**発火タイミング**: プロパティが変更された時

**イベントデータ**:
```typescript
{
    properties: Partial<MathEntryProperties>;
}
```

**使用例**:
```javascript
widget.on('propertiesChange', function(e) {
    console.log('Properties changed:', e.properties);
});
```

#### 7.1.3 stateChange

**発火タイミング**: Widget の状態が変更された時

**イベントデータ**:
```typescript
{
    from: string;
    to: string;
}
```

**使用例**:
```javascript
widget.on('stateChange', function(e) {
    console.log('State changed from', e.from, 'to', e.to);
});
```

#### 7.1.4 ready

**発火タイミング**: 初期化完了時

**イベントデータ**: なし

**使用例**:
```javascript
interaction.on('ready', function() {
    console.log('Interaction is ready');
});
```

#### 7.1.5 error

**発火タイミング**: エラー発生時

**イベントデータ**:
```typescript
{
    error: MathEntryError;
}
```

**使用例**:
```javascript
interaction.on('error', function(e) {
    console.error('Error occurred:', e.error);
});
```

### 7.2 イベントリスナー管理

**登録**:
```javascript
// 単一イベント
interaction.on('responseChange', handler);

// 複数イベント
interaction.on('responseChange stateChange', handler);

// 名前空間付き
interaction.on('responseChange.myNamespace', handler);
```

**解除**:
```javascript
// 特定のハンドラを解除
interaction.off('responseChange', handler);

// すべてのハンドラを解除
interaction.off('responseChange');

// すべてのイベントを解除
interaction.off();

// 名前空間で解除
interaction.off('.myNamespace');
```

**一度だけ実行**:
```javascript
interaction.one('ready', function() {
    console.log('This will be called only once');
});
```

## 8. HTTP API（将来の拡張）

### 8.1 レスポンス保存API

**エンドポイント**: `POST /api/interactions/{id}/response`

**リクエスト**:
```json
{
    "response": {
        "base": {
            "string": "x^2 + y^2 = r^2"
        }
    },
    "timestamp": 1736583600000
}
```

**レスポンス**:
```json
{
    "success": true,
    "id": "response_123"
}
```

### 8.2 レスポンス読み込みAPI

**エンドポイント**: `GET /api/interactions/{id}/response`

**レスポンス**:
```json
{
    "response": {
        "base": {
            "string": "x^2 + y^2 = r^2"
        }
    },
    "timestamp": 1736583600000
}
```

### 8.3 プロパティ保存API

**エンドポイント**: `PUT /api/interactions/{id}/properties`

**リクエスト**:
```json
{
    "properties": {
        "tool_matrix": true,
        "mathStyle": "display"
    }
}
```

**レスポンス**:
```json
{
    "success": true
}
```

## 9. AMD モジュールAPI

### 9.1 モジュール定義

```javascript
define([
    'dependency1',
    'dependency2'
], function(dep1, dep2) {
    'use strict';

    var myModule = {
        // モジュール実装
    };

    return myModule;
});
```

### 9.2 モジュール読み込み

```javascript
require(['module1', 'module2'], function(mod1, mod2) {
    // モジュール使用
});
```

### 9.3 モジュール設定

```javascript
requirejs.config({
    baseUrl: '/js',
    paths: {
        'mathEntryInteraction': 'pciCreator/ims/mathEntryInteraction',
        'jquery': 'lib/jquery-2.1.1'
    }
});
```

## 10. CSS API

### 10.1 CSSクラス

| クラス名 | 説明 |
|---------|------|
| .math-entry-container | メインコンテナ |
| .math-toolbar | ツールバー |
| .tool-btn | ツールボタン |
| .math-editor | 数式エディタ |
| .mq-focused | フォーカス状態 |
| .mq-cursor | カーソル |
| .mq-selection | 選択範囲 |
| .auto-wrap | 自動折り返し |
| .review-mode | レビューモード |

### 10.2 カスタムプロパティ

```css
:root {
    --math-primary-color: #4a90e2;
    --math-border-color: #ccc;
    --math-background-color: #fff;
    --math-toolbar-bg: #f5f5f5;
    --math-font-size: 18px;
}
```

### 10.3 スタイルカスタマイズ

```css
/* カスタムスタイル */
.math-entry-container {
    --math-primary-color: #2196f3;
    --math-font-size: 20px;
}
```

## 11. データ属性API

### 11.1 設定用データ属性

| 属性 | 型 | 説明 |
|-----|-----|------|
| data-review-mode | boolean | レビューモード |
| data-authorize-whitespace | boolean | 空白許可 |
| data-tool-config | string | ツール設定JSON |
| data-math-style | string | 数式スタイル |
| data-auto-wrap | boolean | 自動折り返し |

### 11.2 使用例

```html
<div class="math-entry-container"
     data-review-mode="true"
     data-authorize-whitespace="false"
     data-tool-config='{"sqrt": true, "frac": true}'
     data-math-style="default"
     data-auto-wrap="true">
</div>
```

## 12. コールバックAPI

### 12.1 初期化コールバック

```javascript
initialize: function(id, config, state, callbacks) {
    this.callbacks = callbacks || {};

    // 初期化完了通知
    if (this.callbacks.onReady) {
        this.callbacks.onReady();
    }
}
```

### 12.2 変更通知コールバック

```javascript
onEdit: function() {
    var response = this.getResponse();

    // レスポンス変更通知
    if (this.callbacks.onResponseChange) {
        this.callbacks.onResponseChange(response);
    }
}
```

### 12.3 エラーコールバック

```javascript
handleError: function(error) {
    // エラー通知
    if (this.callbacks.onError) {
        this.callbacks.onError(error);
    }
}
```

## 13. バリデーションAPI

### 13.1 レスポンスバリデーション

```javascript
/**
 * レスポンスを検証
 * @param response レスポンスオブジェクト
 * @returns 検証結果
 */
validateResponse: function(response) {
    return {
        valid: boolean,
        errors: string[]
    };
}
```

### 13.2 LaTeX検証

```javascript
/**
 * LaTeXを検証
 * @param latex LaTeX文字列
 * @returns 検証結果
 */
validateLatex: function(latex) {
    return {
        valid: boolean,
        errors: string[]
    };
}
```

## 14. ユーティリティAPI

### 14.1 フォーマット変換

```javascript
/**
 * MathMLをLaTeXに変換
 */
convertMathMLToLaTeX(mathml: string): string

/**
 * LaTeXをテキストに変換（音声読み上げ用）
 */
latexToText(latex: string): string

/**
 * MathMLかどうか判定
 */
isMathML(str: string): boolean
```

### 14.2 文字列操作

```javascript
/**
 * 空白を削除
 */
removeWhitespace(str: string): string

/**
 * LaTeXをクリーンアップ
 */
cleanupLatex(latex: string): string

/**
 * エスケープ処理
 */
escapeLatex(str: string): string
```

## 15. デバッグAPI

### 15.1 ログ出力

```javascript
/**
 * デバッグログを出力
 */
debug(message: string, data?: any): void

/**
 * 警告ログを出力
 */
warn(message: string, data?: any): void

/**
 * エラーログを出力
 */
error(message: string, data?: any): void
```

### 15.2 状態ダンプ

```javascript
/**
 * 現在の状態をダンプ
 */
dumpState(): {
    id: string;
    config: MathEntryProperties;
    state: MathEntryState;
    response: MathEntryResponse;
}
```

## 16. 関連ドキュメント

- [システム概要設計書](./01_overview.md)
- [アーキテクチャ設計書](./02_architecture.md)
- [Creator詳細設計書](./03_creator_design.md)
- [Runtime詳細設計書](./04_runtime_design.md)
- [データモデル設計書](./05_data_model.md)

## 17. 改訂履歴

| バージョン | 日付 | 変更内容 | 作成者 |
|-----------|------|---------|--------|
| 1.0 | 2026-01-11 | 初版作成 | Claude |
