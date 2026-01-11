# Math Entry Interaction - Creator詳細設計書

## 1. ドキュメント情報

| 項目 | 内容 |
|------|------|
| ドキュメント名 | Math Entry Interaction Creator詳細設計書 |
| バージョン | 2.8.0 |
| 作成日 | 2026-01-11 |

## 2. Creator概要

Creator は、評価項目の作成者が Math Entry Interaction を設定・カスタマイズするための環境です。作成者はこのインターフェースを通じて、受験者に提供する数式入力の動作や外観を制御できます。

## 3. コンポーネント詳細

### 3.1 imsPciCreator.js

#### 3.1.1 目的
PCI Creator のメインエントリーポイントとして、TAO プラットフォームと Creator コンポーネント間のインターフェースを提供します。

#### 3.1.2 モジュール構造

```javascript
define([
    'lodash',
    'mathEntryInteraction/creator/widget/Widget',
    'tpl!mathEntryInteraction/creator/tpl/markup'
], function(_, Widget, markupTpl) {
    'use strict';

    var mathEntryInteractionCreator = {
        // 実装
    };

    return mathEntryInteractionCreator;
});
```

#### 3.1.3 公開メソッド

##### getTypeIdentifier()
```javascript
/**
 * PCI のタイプ識別子を返す
 * @returns {string} 'mathEntryInteraction'
 */
getTypeIdentifier: function() {
    return 'mathEntryInteraction';
}
```

##### getWidget()
```javascript
/**
 * Widget プロトタイプを返す
 * @returns {Object} Widget オブジェクト
 */
getWidget: function() {
    return Widget;
}
```

##### getDefaultProperties()
```javascript
/**
 * デフォルトのプロパティ設定を返す
 * @returns {Object} デフォルトプロパティオブジェクト
 */
getDefaultProperties: function() {
    return {
        // レスポンス設定
        reviewMode: true,
        authorizeWhiteSpace: false,

        // 数式機能
        useGapExpression: false,

        // 数学ツール有効化フラグ
        tool_sqrt: true,          // 平方根
        tool_frac: true,          // 分数
        tool_exp: true,           // 指数
        tool_log: true,           // 対数
        tool_ln: true,            // 自然対数
        tool_e: true,             // 自然対数の底
        tool_infinity: true,      // 無限大
        tool_lbrack: true,        // 左括弧
        tool_rbrack: true,        // 右括弧
        tool_pi: true,            // 円周率
        tool_cos: true,           // コサイン
        tool_sin: true,           // サイン
        tool_lte: true,           // 以下
        tool_gte: true,           // 以上
        tool_times: true,         // 乗算
        tool_divide: true,        // 除算
        tool_plusminus: true,     // プラスマイナス

        // 行列・ベクトル
        tool_matrix: false,       // 行列

        // 表示設定
        autoWrap: true,           // 自動折り返し
        enableLineBreaks: false,  // 改行許可

        // スタイル
        mathStyle: 'default'
    };
}
```

##### afterCreate(pci)
```javascript
/**
 * PCI インスタンス作成後に呼び出されるフック
 * @param {Object} pci - PCIインスタンス
 */
afterCreate: function(pci) {
    // 初期化処理
    // 必要に応じてプロパティの調整や検証を実行
}
```

##### getMarkupTemplate()
```javascript
/**
 * QTI マークアップテンプレートを返す
 * @returns {Function} Handlebars テンプレート関数
 */
getMarkupTemplate: function() {
    return markupTpl;
}
```

##### getMarkupData(pci, defaultData)
```javascript
/**
 * テンプレートデータを拡張
 * @param {Object} pci - PCIインスタンス
 * @param {Object} defaultData - デフォルトデータ
 * @returns {Object} 拡張されたデータ
 */
getMarkupData: function(pci, defaultData) {
    return _.extend(defaultData, {
        prompt: pci.data('prompt'),
        // その他のカスタムデータ
    });
}
```

### 3.2 Widget

#### 3.2.1 目的
インタラクションの編集用UIを提供し、プロパティの変更やプレビューを管理します。

#### 3.2.2 Widget クラス構造

```javascript
define([
    'taoQtiItem/qtiCreator/widget/Widget',
    'mathEntryInteraction/creator/widget/states/states'
], function(Widget, states) {

    var MathEntryInteractionWidget = Widget.clone();

    MathEntryInteractionWidget.initCreator = function() {
        this.registerStates(states);
        Widget.initCreator.call(this);
    };

    return MathEntryInteractionWidget;
});
```

#### 3.2.3 主要機能

##### 初期化
```javascript
initCreator: function() {
    // 状態の登録
    this.registerStates(states);

    // 親クラスの初期化
    Widget.initCreator.call(this);

    // イベントリスナーの設定
    this.initEventHandlers();
}
```

##### イベントハンドラ
```javascript
initEventHandlers: function() {
    var self = this;

    // プロパティ変更イベント
    this.on('propertyChange', function(property, value) {
        self.updateProperty(property, value);
    });

    // 状態変更イベント
    this.on('stateChange', function(state) {
        self.changeState(state);
    });
}
```

### 3.3 States（状態管理）

#### 3.3.1 Question 状態

**目的**: アクティブな編集状態を管理

**states/Question.js**:
```javascript
define([
    'taoQtiItem/qtiCreator/widget/states/factory',
    'taoQtiItem/qtiCreator/widget/interactions/blockInteraction/states/Question',
    'tpl!mathEntryInteraction/creator/tpl/propertiesForm'
], function(stateFactory, Question, formTpl) {

    var MathEntryInteractionStateQuestion = stateFactory.extend(
        Question,
        function() {
            // 初期化
            this.initForm();
        },
        function() {
            // クリーンアップ
            this.destroyForm();
        }
    );

    MathEntryInteractionStateQuestion.prototype.initForm = function() {
        var widget = this.widget;
        var interaction = widget.element;
        var $form = widget.$form;

        // フォームをレンダリング
        $form.html(formTpl({
            properties: interaction.properties
        }));

        // フォームイベントの設定
        this.initFormEvents();
    };

    MathEntryInteractionStateQuestion.prototype.initFormEvents = function() {
        var widget = this.widget;
        var interaction = widget.element;
        var $form = widget.$form;

        // チェックボックスの変更
        $form.on('change', 'input[type="checkbox"]', function() {
            var name = $(this).attr('name');
            var value = $(this).prop('checked');
            interaction.prop(name, value);
        });

        // テキスト入力の変更
        $form.on('change blur', 'input[type="text"]', function() {
            var name = $(this).attr('name');
            var value = $(this).val();
            interaction.prop(name, value);
        });
    };

    return MathEntryInteractionStateQuestion;
});
```

#### 3.3.2 Sleep 状態

**目的**: 非アクティブ状態を管理

**states/Sleep.js**:
```javascript
define([
    'taoQtiItem/qtiCreator/widget/states/factory',
    'taoQtiItem/qtiCreator/widget/interactions/blockInteraction/states/Sleep'
], function(stateFactory, SleepState) {

    return stateFactory.create(
        SleepState,
        function() {
            // Sleep 状態への遷移時の処理
        },
        function() {
            // Sleep 状態からの退出時の処理
        }
    );
});
```

#### 3.3.3 states.js（状態定義）

```javascript
define([
    'mathEntryInteraction/creator/widget/states/Question',
    'mathEntryInteraction/creator/widget/states/Sleep'
], function(Question, Sleep) {
    return {
        question: Question,
        sleep: Sleep
    };
});
```

### 3.4 Templates

#### 3.4.1 markup.tpl (QTIマークアップテンプレート)

**目的**: QTI XML マークアップを生成

```handlebars
<div class="qti-customInteraction" data-type-identifier="mathEntryInteraction">
    {{#if prompt}}
    <div class="prompt">{{{prompt}}}</div>
    {{/if}}

    <div class="math-entry-container"
         data-review-mode="{{reviewMode}}"
         data-authorize-whitespace="{{authorizeWhiteSpace}}"
         data-use-gap-expression="{{useGapExpression}}"
         data-tool-config="{{toolConfig}}"
         data-math-style="{{mathStyle}}"
         data-auto-wrap="{{autoWrap}}"
         data-enable-line-breaks="{{enableLineBreaks}}">
        <!-- Runtime でレンダリングされる -->
    </div>
</div>
```

#### 3.4.2 propertiesForm.tpl (プロパティフォーム)

**目的**: プロパティ編集UIを提供

```handlebars
<div class="panel">
    <h3>基本設定</h3>

    <div class="form-group">
        <label>
            <input type="checkbox" name="reviewMode" {{#if reviewMode}}checked{{/if}}>
            レビューモードを有効にする
        </label>
    </div>

    <div class="form-group">
        <label>
            <input type="checkbox" name="authorizeWhiteSpace" {{#if authorizeWhiteSpace}}checked{{/if}}>
            空白文字を許可
        </label>
    </div>

    <div class="form-group">
        <label>
            <input type="checkbox" name="useGapExpression" {{#if useGapExpression}}checked{{/if}}>
            ギャップ式を使用
        </label>
    </div>
</div>

<div class="panel">
    <h3>数学ツール</h3>

    <div class="tool-grid">
        <label>
            <input type="checkbox" name="tool_sqrt" {{#if tool_sqrt}}checked{{/if}}>
            平方根 (√)
        </label>

        <label>
            <input type="checkbox" name="tool_frac" {{#if tool_frac}}checked{{/if}}>
            分数
        </label>

        <label>
            <input type="checkbox" name="tool_exp" {{#if tool_exp}}checked{{/if}}>
            指数 (x^n)
        </label>

        <!-- その他のツール -->
    </div>
</div>

<div class="panel">
    <h3>表示設定</h3>

    <div class="form-group">
        <label>
            <input type="checkbox" name="autoWrap" {{#if autoWrap}}checked{{/if}}>
            自動折り返し
        </label>
    </div>

    <div class="form-group">
        <label>
            <input type="checkbox" name="enableLineBreaks" {{#if enableLineBreaks}}checked{{/if}}>
            改行を許可
        </label>
    </div>

    <div class="form-group">
        <label>スタイル:</label>
        <select name="mathStyle">
            <option value="default" {{#if_eq mathStyle "default"}}selected{{/if_eq}}>デフォルト</option>
            <option value="text" {{#if_eq mathStyle "text"}}selected{{/if_eq}}>テキスト</option>
            <option value="display" {{#if_eq mathStyle "display"}}selected{{/if_eq}}>ディスプレイ</option>
        </select>
    </div>
</div>
```

### 3.5 Assets

#### 3.5.1 icon.svg

**目的**: Creator UI でのアイコン表示

**仕様**:
- フォーマット: SVG
- サイズ: 64x64px 推奨
- カラー: モノクロまたは2色
- 内容: 数式を表現するシンボル（例: Σ、∫、√など）

## 4. プロパティ詳細仕様

### 4.1 基本プロパティ

| プロパティ名 | 型 | デフォルト値 | 説明 |
|-------------|-----|------------|------|
| reviewMode | Boolean | true | レビューモードの有効化 |
| authorizeWhiteSpace | Boolean | false | 空白文字の許可 |
| useGapExpression | Boolean | false | ギャップ式の使用 |

### 4.2 ツールプロパティ

| プロパティ名 | 型 | デフォルト値 | 対応記号/機能 |
|-------------|-----|------------|--------------|
| tool_sqrt | Boolean | true | 平方根 √ |
| tool_frac | Boolean | true | 分数 a/b |
| tool_exp | Boolean | true | 指数 x^n |
| tool_log | Boolean | true | 対数 log |
| tool_ln | Boolean | true | 自然対数 ln |
| tool_e | Boolean | true | 自然対数の底 e |
| tool_infinity | Boolean | true | 無限大 ∞ |
| tool_lbrack | Boolean | true | 左括弧 ( [ { |
| tool_rbrack | Boolean | true | 右括弧 ) ] } |
| tool_pi | Boolean | true | 円周率 π |
| tool_cos | Boolean | true | コサイン cos |
| tool_sin | Boolean | true | サイン sin |
| tool_lte | Boolean | true | 以下 ≤ |
| tool_gte | Boolean | true | 以上 ≥ |
| tool_times | Boolean | true | 乗算 × |
| tool_divide | Boolean | true | 除算 ÷ |
| tool_plusminus | Boolean | true | プラスマイナス ± |
| tool_matrix | Boolean | false | 行列 |

### 4.3 表示プロパティ

| プロパティ名 | 型 | デフォルト値 | 説明 |
|-------------|-----|------------|------|
| autoWrap | Boolean | true | 自動折り返し |
| enableLineBreaks | Boolean | false | 改行の許可 |
| mathStyle | String | 'default' | 数式スタイル (default/text/display) |

## 5. 処理フロー

### 5.1 初期化フロー

```
TAO Platform 起動
    ↓
PCI Creator 読み込み
    ↓
getTypeIdentifier() 呼び出し
    ↓
getWidget() 呼び出し
    ↓
Widget インスタンス化
    ↓
状態マシン初期化
    ↓
Question 状態へ遷移
    ↓
プロパティフォーム表示
```

### 5.2 プロパティ変更フロー

```
ユーザーがフォーム操作
    ↓
change イベント発火
    ↓
イベントハンドラ処理
    ↓
interaction.prop(name, value) 呼び出し
    ↓
プロパティ更新
    ↓
propertiesChange イベント発火
    ↓
TAO Platform へ通知
    ↓
変更の永続化
```

### 5.3 マークアップ生成フロー

```
保存操作
    ↓
getMarkupData() 呼び出し
    ↓
データ準備
    ↓
getMarkupTemplate() 呼び出し
    ↓
テンプレートにデータ適用
    ↓
QTI XML 生成
    ↓
保存
```

## 6. バリデーション

### 6.1 プロパティバリデーション

```javascript
validateProperties: function(properties) {
    var errors = [];

    // 必須プロパティチェック
    if (typeof properties.reviewMode === 'undefined') {
        errors.push('reviewMode is required');
    }

    // 型チェック
    if (typeof properties.reviewMode !== 'boolean') {
        errors.push('reviewMode must be a boolean');
    }

    // mathStyle の値チェック
    var validStyles = ['default', 'text', 'display'];
    if (validStyles.indexOf(properties.mathStyle) === -1) {
        errors.push('mathStyle must be one of: ' + validStyles.join(', '));
    }

    return errors;
}
```

### 6.2 ツール設定バリデーション

```javascript
validateToolConfig: function(properties) {
    var errors = [];
    var toolCount = 0;

    // 少なくとも1つのツールが有効であることを確認
    Object.keys(properties).forEach(function(key) {
        if (key.startsWith('tool_') && properties[key] === true) {
            toolCount++;
        }
    });

    if (toolCount === 0) {
        errors.push('At least one math tool must be enabled');
    }

    return errors;
}
```

## 7. エラーハンドリング

### 7.1 初期化エラー

```javascript
try {
    this.initCreator();
} catch (error) {
    console.error('Failed to initialize creator:', error);
    this.showError('初期化に失敗しました。ページを再読み込みしてください。');
}
```

### 7.2 プロパティ更新エラー

```javascript
updateProperty: function(name, value) {
    try {
        var errors = this.validateProperty(name, value);
        if (errors.length > 0) {
            this.showValidationErrors(errors);
            return;
        }

        this.element.prop(name, value);
    } catch (error) {
        console.error('Failed to update property:', name, value, error);
        this.showError('プロパティの更新に失敗しました。');
    }
}
```

## 8. テスト設計

### 8.1 ユニットテスト対象

- getTypeIdentifier()
- getDefaultProperties()
- getMarkupData()
- Widget 初期化
- 状態遷移
- プロパティバリデーション

### 8.2 統合テスト対象

- TAO Platform との連携
- QTI マークアップ生成
- プロパティの永続化
- Widget ライフサイクル

## 9. 関連ドキュメント

- [システム概要設計書](./01_overview.md)
- [アーキテクチャ設計書](./02_architecture.md)
- [Runtime詳細設計書](./04_runtime_design.md)
- [データモデル設計書](./05_data_model.md)

## 10. 改訂履歴

| バージョン | 日付 | 変更内容 | 作成者 |
|-----------|------|---------|--------|
| 1.0 | 2026-01-11 | 初版作成 | Claude |
