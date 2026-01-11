# Math Entry Interaction - ビルド・デプロイ設計書

## 1. ドキュメント情報

| 項目 | 内容 |
|------|------|
| ドキュメント名 | Math Entry Interaction ビルド・デプロイ設計書 |
| バージョン | 2.8.0 |
| 作成日 | 2026-01-11 |

## 2. ビルドシステム概要

Math Entry Interactionでは、RollupをメインのビルドツールとしてJavaScriptのバンドル、ミニファイ、ソースマップ生成を行います。

## 3. 開発環境

### 3.1 必要なツール

| ツール | バージョン | 用途 |
|-------|-----------|------|
| Node.js | 14.x以上 | JavaScript実行環境 |
| npm | 6.x以上 | パッケージ管理 |
| Rollup | 2.x以上 | モジュールバンドラ |
| Sass | 1.x以上 | CSSプリプロセッサ |

### 3.2 開発環境セットアップ

```bash
# リポジトリクローン
git clone https://github.com/polaris-bp/extension-tao-itemqti-pci.git
cd extension-tao-itemqti-pci/views/js/pciCreator/ims/mathEntryInteraction

# 依存関係インストール
npm install

# 開発モードで起動
npm run dev

# ビルド
npm run build
```

## 4. package.json

### 4.1 基本設定

```json
{
  "name": "math-entry-interaction",
  "version": "2.8.0",
  "description": "PCI for math entry interaction",
  "main": "imsPciCreator.js",
  "scripts": {
    "build": "rollup -c",
    "build:watch": "rollup -c -w",
    "build:production": "NODE_ENV=production rollup -c",
    "dev": "rollup -c -w",
    "lint": "eslint .",
    "test": "jest",
    "clean": "rm -rf *.min.js *.min.js.map runtime/*.min.js runtime/*.min.js.map"
  },
  "keywords": ["pci", "math", "latex", "tao"],
  "author": "Christophe Noël <christophe@taotesting.com>",
  "license": "GPL-2.0",
  "dependencies": {
    "mathquill": "^0.10.1",
    "mathml-to-latex": "^1.2.0"
  },
  "devDependencies": {
    "@rollup/plugin-commonjs": "^21.0.0",
    "@rollup/plugin-node-resolve": "^13.0.0",
    "@rollup/plugin-terser": "^0.1.0",
    "rollup": "^2.60.0",
    "rollup-plugin-copy": "^3.4.0",
    "sass": "^1.45.0",
    "eslint": "^8.0.0",
    "jest": "^27.0.0"
  }
}
```

### 4.2 スクリプト詳細

| スクリプト | 説明 |
|-----------|------|
| build | 本番用ビルド（ミニファイあり） |
| build:watch | ファイル監視モードでビルド |
| build:production | 本番環境用最適化ビルド |
| dev | 開発モード（ソースマップあり） |
| lint | ESLintでコードチェック |
| test | Jestでテスト実行 |
| clean | ビルド成果物を削除 |

## 5. Rollup設定

### 5.1 rollup.config.js

```javascript
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';
import terser from '@rollup/plugin-terser';
import copy from 'rollup-plugin-copy';

const production = process.env.NODE_ENV === 'production';

export default [
    // Creator bundle
    {
        input: 'imsPciCreator.js',
        output: {
            file: 'imsPciCreator.min.js',
            format: 'amd',
            sourcemap: !production,
            amd: {
                id: 'mathEntryInteraction/imsPciCreator'
            }
        },
        external: [
            'lodash',
            'jquery',
            'taoQtiItem/qtiCreator/widget/Widget',
            'tpl!mathEntryInteraction/creator/tpl/markup',
            'tpl!mathEntryInteraction/creator/tpl/propertiesForm'
        ],
        plugins: [
            resolve(),
            commonjs(),
            production && terser({
                compress: {
                    drop_console: true
                }
            })
        ]
    },

    // Runtime bundle
    {
        input: 'runtime/mathEntryInteraction.js',
        output: {
            file: 'runtime/mathEntryInteraction.min.js',
            format: 'amd',
            sourcemap: !production,
            amd: {
                id: 'mathEntryInteraction/runtime/mathEntryInteraction'
            }
        },
        external: [
            'IMSGlobal/jquery_2_1_1'
        ],
        plugins: [
            resolve(),
            commonjs(),
            copy({
                targets: [
                    {
                        src: 'node_modules/mathquill/build/*',
                        dest: 'runtime/mathquill'
                    },
                    {
                        src: 'node_modules/mathml-to-latex/dist/*',
                        dest: 'runtime/mathml-to-latex'
                    }
                ]
            }),
            production && terser({
                compress: {
                    drop_console: true
                }
            })
        ]
    }
];
```

### 5.2 ビルドオプション

#### 5.2.1 開発ビルド
- ソースマップ生成: あり
- ミニファイ: なし
- コンソールログ: 保持

```bash
npm run dev
```

#### 5.2.2 本番ビルド
- ソースマップ生成: なし
- ミニファイ: あり
- コンソールログ: 削除

```bash
npm run build:production
```

## 6. ビルド成果物

### 6.1 ファイル構成

```
mathEntryInteraction/
├── imsPciCreator.min.js           # Creatorバンドル（ミニファイ）
├── imsPciCreator.min.js.map       # Creatorソースマップ
├── runtime/
│   ├── mathEntryInteraction.min.js      # Runtimeバンドル（ミニファイ）
│   ├── mathEntryInteraction.min.js.map  # Runtimeソースマップ
│   ├── css/
│   │   └── mathEntryInteraction.css     # コンパイル済みCSS
│   ├── mathquill/                       # MathQuillライブラリ
│   │   ├── mathquill.min.js
│   │   ├── mathquill.css
│   │   └── font/                        # 数学フォント
│   └── mathml-to-latex/                 # MathML変換ライブラリ
│       └── mathml-to-latex.js
├── creator/
│   ├── img/
│   │   └── icon.svg
│   └── tpl/
│       ├── markup.tpl
│       └── propertiesForm.tpl
└── imsPciCreator.json                   # メタデータ
```

### 6.2 ファイルサイズ目標

| ファイル | サイズ目標 |
|---------|-----------|
| imsPciCreator.min.js | < 50 KB |
| mathEntryInteraction.min.js | < 150 KB |
| mathEntryInteraction.css | < 20 KB |
| 合計 | < 220 KB |

## 7. スタイルシートビルド

### 7.1 SCSS構造

```
runtime/
└── scss/
    ├── mathEntryInteraction.scss    # メインファイル
    ├── _variables.scss              # 変数定義
    ├── _mixins.scss                 # Mixin定義
    ├── _container.scss              # コンテナスタイル
    ├── _toolbar.scss                # ツールバースタイル
    ├── _editor.scss                 # エディタスタイル
    └── _responsive.scss             # レスポンシブ対応
```

### 7.2 SCSS コンパイル

**package.json**:
```json
{
  "scripts": {
    "build:css": "sass runtime/scss/mathEntryInteraction.scss runtime/css/mathEntryInteraction.css",
    "build:css:watch": "sass --watch runtime/scss/mathEntryInteraction.scss runtime/css/mathEntryInteraction.css",
    "build:css:production": "sass runtime/scss/mathEntryInteraction.scss runtime/css/mathEntryInteraction.css --style compressed"
  }
}
```

**実行**:
```bash
# 開発ビルド
npm run build:css

# ファイル監視
npm run build:css:watch

# 本番ビルド（圧縮）
npm run build:css:production
```

## 8. 品質管理

### 8.1 ESLint設定

**.eslintrc.json**:
```json
{
  "env": {
    "browser": true,
    "amd": true,
    "es6": true
  },
  "extends": "eslint:recommended",
  "parserOptions": {
    "ecmaVersion": 2018,
    "sourceType": "module"
  },
  "rules": {
    "indent": ["error", 4],
    "linebreak-style": ["error", "unix"],
    "quotes": ["error", "single"],
    "semi": ["error", "always"],
    "no-console": "warn",
    "no-unused-vars": "warn"
  },
  "globals": {
    "define": "readonly",
    "require": "readonly"
  }
}
```

### 8.2 コードチェック

```bash
# ESLint実行
npm run lint

# 自動修正
npm run lint -- --fix
```

### 8.3 テスト

**jest.config.js**:
```javascript
module.exports = {
    testEnvironment: 'jsdom',
    collectCoverageFrom: [
        '**/*.js',
        '!**/node_modules/**',
        '!**/*.min.js'
    ],
    coverageThreshold: {
        global: {
            branches: 70,
            functions: 70,
            lines: 70,
            statements: 70
        }
    }
};
```

**テスト実行**:
```bash
# テスト実行
npm test

# カバレッジ付き
npm test -- --coverage

# 監視モード
npm test -- --watch
```

## 9. バージョン管理

### 9.1 セマンティックバージョニング

```
Major.Minor.Patch
  │     │     │
  │     │     └─ バグ修正、小さな変更
  │     └─────── 機能追加（後方互換性あり）
  └───────────── 破壊的変更
```

**例**:
- `2.8.0` → `2.8.1`: バグ修正
- `2.8.1` → `2.9.0`: 新機能追加
- `2.9.0` → `3.0.0`: API変更（破壊的）

### 9.2 バージョンアップ手順

```bash
# パッチバージョンアップ
npm version patch

# マイナーバージョンアップ
npm version minor

# メジャーバージョンアップ
npm version major

# タグ作成とプッシュ
git push --tags
```

### 9.3 CHANGELOG.md

```markdown
# Changelog

## [2.8.0] - 2026-01-11

### Added
- 行列入力サポート
- カスタムツールバー設定

### Changed
- MathQuillライブラリを0.10.1に更新
- パフォーマンス改善

### Fixed
- LaTeX変換時のバグ修正
- ブラウザ互換性問題の解決

## [2.7.0] - 2025-12-01
...
```

## 10. デプロイメント

### 10.1 デプロイ先

| 環境 | 説明 | URL |
|-----|------|-----|
| 開発環境 | 開発・テスト用 | https://dev.tao.example.com |
| ステージング環境 | 本番前検証 | https://staging.tao.example.com |
| 本番環境 | 本番運用 | https://tao.example.com |

### 10.2 デプロイ手順

#### 10.2.1 手動デプロイ

```bash
# 1. ビルド
npm run build:production

# 2. ファイル確認
ls -lh *.min.js runtime/*.min.js

# 3. TAOプラットフォームにアップロード
# extension-tao-itemqti-pci/views/js/pciCreator/ims/mathEntryInteraction/
# 配下のファイルをすべてアップロード

# 4. TAOキャッシュクリア
# TAO管理画面からキャッシュをクリア
```

#### 10.2.2 CI/CDデプロイ

**.github/workflows/deploy.yml**:
```yaml
name: Deploy

on:
  push:
    tags:
      - 'v*'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '14'

      - name: Install dependencies
        run: npm ci
        working-directory: views/js/pciCreator/ims/mathEntryInteraction

      - name: Run tests
        run: npm test
        working-directory: views/js/pciCreator/ims/mathEntryInteraction

      - name: Build
        run: npm run build:production
        working-directory: views/js/pciCreator/ims/mathEntryInteraction

      - name: Deploy to staging
        if: contains(github.ref, 'beta')
        run: |
          # ステージング環境へのデプロイ処理

      - name: Deploy to production
        if: "!contains(github.ref, 'beta')"
        run: |
          # 本番環境へのデプロイ処理
```

### 10.3 デプロイ前チェックリスト

- [ ] すべてのテストが成功している
- [ ] ESLintエラーがない
- [ ] ビルドが成功している
- [ ] ファイルサイズが目標値以内
- [ ] ブラウザ互換性テスト完了
- [ ] ドキュメントが更新されている
- [ ] CHANGELOGが更新されている
- [ ] バージョン番号が正しい

### 10.4 ロールバック手順

```bash
# 1. 前バージョンのタグに戻す
git checkout v2.7.0

# 2. 再ビルド
npm run build:production

# 3. デプロイ
# 通常のデプロイ手順に従う

# 4. TAOキャッシュクリア
```

## 11. 環境変数

### 11.1 ビルド時環境変数

| 変数 | 説明 | デフォルト値 |
|-----|------|------------|
| NODE_ENV | 環境識別子 | development |
| BUILD_TARGET | ビルドターゲット | all |
| SOURCEMAP | ソースマップ生成 | true |

**使用例**:
```bash
NODE_ENV=production SOURCEMAP=false npm run build
```

### 11.2 実行時設定

imsPciCreator.jsonで設定を管理:
```json
{
  "config": {
    "debug": false,
    "logLevel": "warn",
    "apiEndpoint": "/api/pci"
  }
}
```

## 12. パフォーマンス最適化

### 12.1 バンドルサイズ最適化

```javascript
// rollup.config.js
export default {
    plugins: [
        terser({
            compress: {
                drop_console: true,      // console削除
                drop_debugger: true,     // debugger削除
                pure_funcs: ['console.log'] // 特定関数削除
            },
            mangle: {
                reserved: ['MathQuill', 'MathMLToLaTeX'] // 名前維持
            }
        })
    ]
};
```

### 12.2 コード分割

```javascript
// 動的インポート
if (config.tool_matrix) {
    import('./modules/matrix').then(matrix => {
        matrix.init();
    });
}
```

### 12.3 キャッシング戦略

```
# .htaccess
<FilesMatch "\.(js|css|woff|woff2|ttf|eot|svg)$">
    Header set Cache-Control "max-age=31536000, public"
</FilesMatch>

<FilesMatch "\.min\.js$">
    Header set Cache-Control "max-age=31536000, immutable"
</FilesMatch>
```

## 13. モニタリング

### 13.1 エラー監視

```javascript
// エラートラッキング
window.addEventListener('error', function(e) {
    // エラーログをサーバーに送信
    fetch('/api/log/error', {
        method: 'POST',
        body: JSON.stringify({
            message: e.message,
            stack: e.error.stack,
            component: 'mathEntryInteraction',
            version: '2.8.0'
        })
    });
});
```

### 13.2 パフォーマンス監視

```javascript
// パフォーマンス計測
var t0 = performance.now();
this.initialize(id, config, state);
var t1 = performance.now();

console.log('Initialization took ' + (t1 - t0) + 'ms');
```

### 13.3 使用状況分析

```javascript
// 使用状況トラッキング
this.on('responseChange', function(e) {
    // 分析データを送信
    analytics.track('math_entry_edit', {
        latex_length: e.response.base.string.length,
        tools_used: this.getUsedTools()
    });
});
```

## 14. セキュリティ

### 14.1 依存関係の脆弱性チェック

```bash
# npm audit実行
npm audit

# 自動修正
npm audit fix

# 強制修正（破壊的変更含む）
npm audit fix --force
```

### 14.2 セキュアなビルド

```javascript
// rollup.config.js
export default {
    plugins: [
        terser({
            compress: {
                // デバッグ情報を削除
                drop_console: true,
                drop_debugger: true
            },
            output: {
                // コメントを削除
                comments: false
            }
        })
    ]
};
```

### 14.3 サブリソース整合性（SRI）

```html
<script src="mathEntryInteraction.min.js"
        integrity="sha384-hash..."
        crossorigin="anonymous"></script>
```

## 15. ドキュメント生成

### 15.1 JSDoc

```javascript
/**
 * インタラクションを初期化
 * @param {string} id - インタラクションID
 * @param {Object} config - 設定オブジェクト
 * @param {Object} [state] - 状態オブジェクト（オプション）
 * @returns {void}
 * @example
 * interaction.initialize('math1', {tool_sqrt: true}, null);
 */
initialize: function(id, config, state) {
    // 実装
}
```

**ドキュメント生成**:
```bash
npm install --save-dev jsdoc

# ドキュメント生成
npx jsdoc -c jsdoc.json
```

### 15.2 TypeScript型定義

**mathEntryInteraction.d.ts**:
```typescript
declare module 'mathEntryInteraction' {
    export interface MathEntryProperties {
        reviewMode: boolean;
        authorizeWhiteSpace: boolean;
        // ...
    }

    export interface MathEntryResponse {
        base: {
            string: string;
        };
    }

    export class MathEntryInteraction {
        initialize(id: string, config: MathEntryProperties, state?: any): void;
        getResponse(): MathEntryResponse;
        // ...
    }
}
```

## 16. トラブルシューティング

### 16.1 よくある問題

#### ビルドエラー

**問題**: `Module not found` エラー

**解決策**:
```bash
# 依存関係を再インストール
rm -rf node_modules package-lock.json
npm install
```

#### MathQuillが読み込まれない

**問題**: MathQuillライブラリが見つからない

**解決策**:
```bash
# MathQuillを再コピー
npm run build
```

#### ソースマップが生成されない

**問題**: デバッグ時にソースコードが表示されない

**解決策**:
```bash
# 開発モードでビルド
NODE_ENV=development npm run build
```

### 16.2 デバッグビルド

```bash
# 詳細ログ付きビルド
DEBUG=* npm run build

# Rollup警告を表示
ROLLUP_WATCH=1 npm run build
```

## 17. 関連ドキュメント

- [システム概要設計書](./01_overview.md)
- [アーキテクチャ設計書](./02_architecture.md)
- [Creator詳細設計書](./03_creator_design.md)
- [Runtime詳細設計書](./04_runtime_design.md)
- [データモデル設計書](./05_data_model.md)
- [インターフェース設計書](./06_interface_design.md)

## 18. 改訂履歴

| バージョン | 日付 | 変更内容 | 作成者 |
|-----------|------|---------|--------|
| 1.0 | 2026-01-11 | 初版作成 | Claude |
