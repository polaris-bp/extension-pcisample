# CLAUDE.md - AI Assistant Guide for extension-pcisample

This document provides comprehensive guidance for AI assistants working with the extension-pcisample codebase.

## Project Overview

**Name:** extension-pcisample
**Type:** TAO Extension (tao-extension)
**Extension Name:** pciSamples
**License:** GPL-2.0-only
**Organization:** Open Assessment Technologies (OAT)
**Purpose:** Provides sample Portable Custom Interaction (PCI) implementations for the TAO testing platform

This extension demonstrates how to build PCIs for TAO and includes tooling to migrate from legacy PCI formats to IMS-compliant formats.

## Codebase Structure

```
/extension-pcisample/
├── .github/                    # GitHub workflows and templates
│   ├── workflows/              # CI/CD pipelines
│   └── PULL_REQUEST_TEMPLATE.md
├── locales/                    # Internationalization (30+ locales)
│   └── {locale}/messages.po    # Gettext translation files
├── migrations/                 # Doctrine database migrations (15 files)
├── model/                      # PHP business logic
│   ├── LegacyPciHelper/        # Migration tooling (legacy → IMS)
│   ├── ServiceProvider/        # Dependency injection configuration
│   └── update/                 # Update-related models
├── scripts/                    # Installation and maintenance scripts
│   ├── install/                # Extension installation scripts
│   ├── tool/                   # CLI utilities
│   └── update/                 # Deprecated updater (use migrations)
├── test/                       # Test directory
│   ├── data/                   # Test fixtures
│   └── unit/                   # PHP unit tests (currently empty)
├── views/                      # Frontend assets
│   ├── build/grunt/            # Grunt task configurations
│   └── js/pciCreator/          # PCI implementations
│       ├── dev/                # OAT/dev version (LEGACY - v0.9.2)
│       └── ims/                # IMS version (CURRENT - v1.3.3)
├── composer.json               # PHP dependencies
├── manifest.php                # TAO extension manifest
├── crowdin.yml                 # Translation management config
└── sonar-project.properties    # Code quality configuration
```

## Key Technologies and Dependencies

### Backend (PHP)
- **PHP Version:** 8.1, 8.2, 8.3 (tested)
- **Framework:** TAO Platform
- **Autoloading:** PSR-4 (`oat\pciSamples\` namespace)
- **Dependencies:**
  - `oat-sa/tao-core` >= 54.26.0
  - `oat-sa/generis` >= 16.0.0
  - `oat-sa/extension-tao-testqti` >= 41.0.0
  - `oat-sa/extension-tao-itemqti-pci` >= 7.0.0
  - `oat-sa/extension-tao-mediamanager` >= 12.0.0

### Frontend (JavaScript)
- **Module System:** AMD (RequireJS)
- **Libraries:**
  - jQuery
  - Lodash
  - CKEditor (WYSIWYG editor)
  - Handlebars (templating)
  - qTip2 (tooltips)
- **Build Tool:** Grunt
- **Styling:** SCSS → CSS compilation

### Testing
- **PHP:** TAO extension CI action
- **JavaScript:** QUnit (via Grunt)
- **CI/CD:** GitHub Actions

## PCI Architecture - CRITICAL INFORMATION

### Two Parallel PCI Implementations

**⚠️ IMPORTANT:** This extension maintains TWO versions of the textReaderInteraction PCI:

1. **OAT/Dev Version** (`views/js/pciCreator/dev/textReaderInteraction/`)
   - Version: 0.9.2
   - Status: **LEGACY - Being phased out**
   - Type: Custom OAT format
   - Use: Backward compatibility only

2. **IMS Version** (`views/js/pciCreator/ims/textReaderInteraction/`)
   - Version: 1.3.3
   - Status: **CURRENT - Actively maintained**
   - Type: IMS-compliant PCI
   - Use: All new development

**Default Rule:** Always work with the IMS version unless explicitly told otherwise.

### PCI Components

Each PCI implementation has two main parts:

#### Creator (Authoring Interface)
Located in: `{version}/textReaderInteraction/creator/`

```
creator/
├── css/                        # Compiled styles
├── scss/                       # Source SASS files
├── js/                         # JavaScript utilities
├── media/                      # Icons (icon.svg)
├── tpl/                        # Handlebars templates
│   ├── markup.tpl              # QTI markup template
│   ├── propertiesForm.tpl      # Configuration form
│   ├── navigation.tpl          # Navigation buttons
│   ├── pages.tpl               # Page/tab structure
│   └── userTooltips/           # Tooltip authoring
└── widget/
    ├── Widget.js               # Main widget class
    └── states/                 # State machine implementation
        ├── Question.js         # Editing state (444 lines - complex!)
        ├── Sleep.js            # Inactive state (IMS only)
        └── states.js           # State registry
```

**State Machine Pattern:**
- **Question State:** Active editing mode, CKEditor initialized
- **Sleep State:** Inactive, editor destroyed to prevent memory leaks
- **State Transitions:** Managed by TAO's state machine framework

#### Runtime (Test-taker Interface)
Located in: `{version}/textReaderInteraction/runtime/`

```
runtime/
├── css/                        # Compiled styles
├── scss/                       # Source SASS files
├── js/
│   ├── textReaderInteraction.js  # Main runtime logic
│   ├── renderer.js             # Rendering engine (358 lines)
│   └── tabs.js                 # Tab/page navigation
└── textReaderInteraction.min.js  # Minified bundle
```

### PCI Features
- Multi-page/tab support with configurable navigation
- Flexible layouts (tabs, buttons, or both)
- Column layouts within pages
- CKEditor integration for rich HTML content
- User-defined tooltips with authoring interface
- Image support via base64 encoding
- State persistence across sessions
- Boolean response type (always returns true)

## Development Workflows

### Setup

```bash
# Install PHP dependencies
composer install

# The TAO platform will automatically run installation scripts:
# - scripts/install/RegisterPciTextReaderOAT.php
# - scripts/install/RegisterPciTextReaderIMS.php
```

### Frontend Development

```bash
# Compile SCSS to CSS (one-time)
grunt pcisamplessass

# Watch SCSS files for changes (recommended during development)
grunt watch:pcisamplessass

# Run JavaScript tests
grunt pcisamplestest

# Watch tests for changes
grunt watch:pcisamplestest
```

**Files to Edit:**
- SCSS: `views/js/pciCreator/ims/textReaderInteraction/creator/scss/` or `runtime/scss/`
- JavaScript: `views/js/pciCreator/ims/textReaderInteraction/creator/` or `runtime/`
- Templates: `views/js/pciCreator/ims/textReaderInteraction/creator/tpl/`

**Build Output:**
- CSS: `views/js/pciCreator/ims/textReaderInteraction/creator/css/` or `runtime/css/`

### Backend Development

**Namespace:** All PHP classes use PSR-4 autoloading with namespace `oat\pciSamples\`

**Common Tasks:**

1. **Adding New Services:**
   - Create class in appropriate `/model/` subdirectory
   - Register in `model/ServiceProvider/UpgradeProcessServiceProvider.php` if needed
   - Use dependency injection via Symfony DI

2. **Creating CLI Scripts:**
   - Add to `/scripts/tool/`
   - Extend appropriate TAO action classes
   - Follow existing patterns (see `UpgradeTextReaderInteraction.php`)

3. **Modifying PCI Logic:**
   - Update migration helpers in `/model/LegacyPciHelper/`
   - Use task queue pattern for bulk operations

### Creating a New PCI Version

**⚠️ CRITICAL:** PCI version updates MUST be done through migrations, not just code changes.

```bash
# Step 1: Update version in config
# Edit: views/js/pciCreator/ims/textReaderInteraction/imsPciCreator.json
# Change: "version": "1.3.4"

# Step 2: Create migration
# Create new file: migrations/Version{YYYYMMDDHHMMSS}4106_pciSamples.php

# Step 3: Migration content (example)
<?php
declare(strict_types=1);

namespace oat\pciSamples\migrations;

use Doctrine\DBAL\Schema\Schema;
use oat\tao\scripts\update\OntologyUpdater;
use oat\pciSamples\scripts\install\RegisterPciTextReaderIMS;

final class Version{TIMESTAMP}4106_pciSamples extends AbstractMigration
{
    public function getDescription(): string
    {
        return 'Register textReaderInteraction PCI v1.3.4';
    }

    public function up(Schema $schema): void
    {
        $this->runAction(new RegisterPciTextReaderIMS(), ['1.3.4']);
    }

    public function down(Schema $schema): void
    {
        throw new IrreversibleMigration('Cannot downgrade PCI version');
    }
}

# Step 4: Run migration
php index.php 'oat\tao\scripts\tools\Migrate'
```

## Migration System

### Overview
- **Framework:** Doctrine Migrations (TAO wrapper)
- **Location:** `/migrations/`
- **Naming:** `Version{YYYYMMDDHHMMSS}4106_pciSamples.php`
- **Status:** Most migrations are **irreversible**

### Migration Patterns

**PCI Version Update (Most Common):**
```php
public function up(Schema $schema): void
{
    $this->runAction(new RegisterPciTextReaderIMS(), ['1.3.4']);
}
```

**Complex Migration with Logic:**
```php
public function up(Schema $schema): void
{
    $itemPciSample = $this->getServiceManager()->get(ItemPciSample::class);

    // Perform data transformation

    $this->getServiceManager()->register(ItemPciSample::SERVICE_ID, $itemPciSample);
}
```

### Running Migrations

```bash
# Run all pending migrations
php index.php 'oat\tao\scripts\tools\Migrate'

# Check migration status
php index.php 'oat\tao\scripts\tools\Migrate' --status
```

## Legacy to IMS Migration Workflow

The extension includes sophisticated tooling to upgrade items from legacy PCI format to IMS-compliant format.

### Migration Process

```bash
# Run the upgrade tool
php index.php 'oat\pciSamples\scripts\tool\UpgradeTextReaderInteraction'

# Options:
# --task-queue=<name>     Specify task queue name
# --skip-noimage          Skip items without images
```

### What Happens During Migration

1. **Detection:** `TextReaderLegacyDetection` identifies items using legacy PCI
2. **Task Creation:** System creates async queue tasks for each item
3. **Processing:** `UpgradeTextReaderInteractionTask` processes each item:
   - Reads item QTI XML
   - Detects legacy PCI usage pattern
   - Extracts images from HTML content
   - Converts images to base64 data URLs
   - Stores images in PCI properties
   - Updates namespace to IMS format (`http://www.imsglobal.org/xsd/portableCustomInteraction`)
   - Saves updated item
4. **Completion:** Task queue processes all items asynchronously

### Key Classes
- `model/LegacyPciHelper/TextReaderLegacyDetection.php` - Detection logic
- `model/LegacyPciHelper/LegacyTextReaderItemUpdate.php` - Orchestration
- `model/LegacyPciHelper/Task/UpgradeTextReaderInteractionTask.php` - Worker task
- `model/LegacyPciHelper/ImageToPropertiesHelper.php` - Image conversion

## Code Conventions

### PHP Standards

```php
<?php
/**
 * This program is free software; you can redistribute it and/or
 * modify it under the terms of the GNU General Public License
 * as published by the Free Software Foundation; under version 2
 * of the License (non-upgradable).
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 */

declare(strict_types=1);

namespace oat\pciSamples\model\Example;

use oat\tao\model\Example\SomeInterface;

class ExampleClass implements SomeInterface
{
    // Type hints and return types are mandatory
    public function doSomething(string $input): array
    {
        // Implementation
    }
}
```

**PHP Conventions:**
- Strict types: `declare(strict_types=1);`
- GPL-2.0 license header on all files
- PSR-4 autoloading
- Type hints and return types required
- Dependency injection preferred
- Service-oriented architecture

### JavaScript Standards

```javascript
define([
    'jquery',
    'lodash',
    'taoQtiItem/portableLib/jquery_2_1_1'
], function($, _, jqueryOld) {
    'use strict';

    var example = {
        init: function() {
            // Implementation
        }
    };

    return example;
});
```

**JavaScript Conventions:**
- AMD module pattern (RequireJS)
- jQuery for DOM manipulation
- Lodash for utilities
- Promises for async operations
- Event-driven architecture
- Namespaced event handlers

### CSS/SCSS Standards

**Naming:**
- BEM-like patterns: `.tr-wrap`, `.tr-nav-container`
- JavaScript hooks: `.js-page-container`, `.js-save`
- State classes: `.active`, `.disabled`

**Files:**
- Source: `scss/` directory
- Compiled: `css/` directory (committed to repo)
- Compilation: via Grunt

### Naming Conventions

- **Migrations:** `Version{YYYYMMDDHHMMSS}4106_pciSamples.php`
- **PCI Type Identifier:** `textReaderInteraction`
- **CSS Classes:** `.tr-*` prefix for Text Reader components
- **JS Behavior Hooks:** `.js-*` prefix
- **Services:** `{ClassName}::SERVICE_ID` constant

## Testing

### Current State
⚠️ **Limited test coverage** - The test infrastructure exists but is minimally populated.

### PHP Testing

```bash
# Tests run automatically via CI/CD
# GitHub Actions matrix: PHP 8.1, 8.2, 8.3

# Local testing (if configured)
vendor/bin/phpunit test/unit/
```

**Test Location:** `/test/unit/` (currently empty - only `.gitkeep`)

### JavaScript Testing

```bash
# Run QUnit tests via Grunt
grunt pcisamplestest

# Watch for changes
grunt watch:pcisamplestest
```

**Test Files:**
- `/views/js/pciCreator/dev/textReaderInteraction/test/test.js`
- `/views/js/pciCreator/ims/textReaderInteraction/test/test.js`

**Test Data:**
- QTI XML samples in `/views/js/pciCreator/*/textReaderInteraction/test/data/`

### CI/CD Testing

**Workflows:**
1. **Continuous Integration** (`.github/workflows/continuous-integration.yaml`)
   - Triggers: Push to master/develop, PRs to develop
   - PHP versions: 8.1, 8.2, 8.3
   - Uses: `oat-sa/tao-extension-ci-action@v1`
   - Coverage: Enabled for PHP 8.3

2. **SonarQube Analysis** (`.github/workflows/sonarqube_pull_request.yml`)
   - Triggers: Push to master/main/release, PRs with "sonar_check" label
   - Quality gate enforcement
   - Reports to: `sonarqube.taotesting.info`

3. **Conventional Commits** (`.github/workflows/conventional_commits_check.yml`)
   - Enforces commit message standards
   - Runs on all PRs

## Architecture Patterns

### Design Patterns Used

1. **State Machine Pattern**
   - Location: `creator/widget/states/`
   - States: Question (active), Sleep (inactive)
   - Purpose: Manage CKEditor lifecycle and prevent memory leaks

2. **Event-Driven Architecture**
   - jQuery events for UI interactions
   - Custom events for PCI communication
   - Namespaced event handlers (`.textreader`)

3. **Factory Pattern**
   - PCI creation and registration
   - Service instantiation via DI container

4. **Observer Pattern**
   - CKEditor change listeners
   - Property change observers
   - Widget state change notifications

5. **Task Queue Pattern**
   - Asynchronous bulk operations
   - Used in legacy → IMS migration
   - Prevents timeout on large datasets

6. **Service Provider Pattern**
   - Dependency injection configuration
   - Service registration and retrieval
   - Located in `/model/ServiceProvider/`

### Data Flow

**Creator (Authoring):**
```
User Input
  ↓
Widget.js (State Machine)
  ↓
Question.js State (Active Editing)
  ↓
Properties/Templates Updates
  ↓
QTI XML Generation
  ↓
TAO Item Save
```

**Runtime (Test-taker):**
```
QTI XML Load
  ↓
textReaderInteraction.js Initialize
  ↓
renderer.js Render Content
  ↓
tabs.js Handle Navigation
  ↓
State Persistence
  ↓
Response Submission (always true)
```

## Internationalization

### Translation System

- **Format:** Gettext (`.po` files)
- **Source Locale:** `en-US`
- **Supported Locales:** 30+ (ar-SA, de-DE, en-US, es-ES, fr-FR, ja-JP, zh-CN, etc.)
- **Management:** Crowdin (see `crowdin.yml`)

### Location
```
locales/
├── en-US/
│   └── messages.po          # Source translations
├── fr-FR/
│   └── messages.po
└── {locale}/
    └── messages.po
```

### Usage

**JavaScript:**
```javascript
var __ = require('i18n');
var translatedText = __('Text to translate');
```

**PHP:**
```php
use common_Translate;
$translated = common_Translate::translate('Text to translate');
```

## Common Tasks and Commands

### Daily Development

```bash
# Start SCSS watch task
grunt watch:pcisamplessass

# Make changes to SCSS files
# Changes auto-compile to CSS

# Run tests before committing
grunt pcisamplestest
```

### PCI Configuration Changes

```bash
# Edit PCI metadata
vim views/js/pciCreator/ims/textReaderInteraction/imsPciCreator.json

# Edit creator properties form
vim views/js/pciCreator/ims/textReaderInteraction/creator/tpl/propertiesForm.tpl

# Edit creator state logic
vim views/js/pciCreator/ims/textReaderInteraction/creator/widget/states/Question.js
```

### Running Maintenance Scripts

```bash
# Upgrade legacy PCIs to IMS format
php index.php 'oat\pciSamples\scripts\tool\UpgradeTextReaderInteraction'

# Fix default value issues
php index.php 'oat\pciSamples\scripts\tool\FixTextReaderDefaultValue'

# Run migrations
php index.php 'oat\tao\scripts\tools\Migrate'
```

### Debugging

```bash
# Check TAO logs
tail -f /path/to/tao/data/log/tao.log

# Check web server logs
tail -f /var/log/apache2/error.log  # or nginx

# Enable JavaScript debugging
# Add to browser console:
localStorage.setItem('tao/debug', 'true');
```

## Important Gotchas and Pitfalls

### 1. CKEditor Memory Leaks
**Problem:** CKEditor instances persist across state changes causing memory leaks.
**Solution:** Always destroy editors in Sleep state, reinitialize in Question state.
**Code:** See `Question.js:exit()` and `Question.js:init()` (lines ~100-150)

### 2. Image Handling in IMS Version
**Problem:** Images must be base64-encoded in properties, not inline HTML.
**Solution:** Use `ImageToPropertiesHelper` to convert images during migration.
**Why:** IMS PCI specification requires portable, self-contained interactions.

### 3. Dual PCI Registration
**Problem:** Both OAT and IMS versions can be registered simultaneously.
**Solution:** Be explicit about which version you're working with.
**Check:** See `RegisterPciTextReaderOAT.php` vs `RegisterPciTextReaderIMS.php`

### 4. Property Serialization
**Problem:** Some properties stored as JSON strings, others as objects.
**Solution:** Always check property type before use; parse if needed.
**Example:** `customProperties` in Question.js (line ~300)

### 5. Migration Irreversibility
**Problem:** Most migrations cannot be rolled back.
**Solution:** Test migrations thoroughly in dev environment first.
**Why:** Data transformations are one-way (e.g., namespace changes)

### 6. SCSS Compilation Required
**Problem:** Editing SCSS doesn't immediately affect running site.
**Solution:** Always run `grunt pcisamplessass` after SCSS changes.
**Best:** Use watch task during development.

### 7. State Machine Complexity
**Problem:** Widget state transitions can be confusing.
**Solution:** Study `states/states.js` and understand Question ↔ Sleep cycle.
**Debug:** Add logging to `enter()` and `exit()` methods.

### 8. AMD Module Loading
**Problem:** RequireJS module paths must be exact.
**Solution:** Check module ID in `define()` and `require()` calls.
**Config:** Module paths configured in TAO platform, not this extension.

### 9. Deprecated Updater
**Problem:** `scripts/update/Updater.php` exists but is deprecated.
**Solution:** Always use migrations for version updates, not the updater.
**Why:** Migrations are the TAO standard and provide better tracking.

### 10. Empty Test Suite
**Problem:** Limited test coverage means refactoring is risky.
**Solution:** Test manually in TAO platform before committing changes.
**Caution:** Breaking changes may not be caught until runtime.

## Quick Reference

### File Locations Cheat Sheet

```
# Current PCI implementation (IMS v1.3.3)
views/js/pciCreator/ims/textReaderInteraction/

# PCI config/metadata
views/js/pciCreator/ims/textReaderInteraction/imsPciCreator.json

# Creator widget states
views/js/pciCreator/ims/textReaderInteraction/creator/widget/states/Question.js

# Creator SCSS
views/js/pciCreator/ims/textReaderInteraction/creator/scss/

# Runtime logic
views/js/pciCreator/ims/textReaderInteraction/runtime/js/textReaderInteraction.js

# Migration helpers
model/LegacyPciHelper/

# Migrations
migrations/

# CLI tools
scripts/tool/

# Installation scripts
scripts/install/
```

### Common File Types

| Extension | Purpose | Tool |
|-----------|---------|------|
| `.php` | Backend logic | PHP 8.1+ |
| `.js` | Frontend logic | AMD/RequireJS |
| `.scss` | Styles (source) | Grunt SASS |
| `.css` | Styles (compiled) | Auto-generated |
| `.tpl` | Templates | Handlebars |
| `.json` | Configuration | JSON |
| `.po` | Translations | Gettext |
| `.svg` | Icons | Inline SVG |

### Key URLs and Resources

- **TAO Platform:** https://www.taotesting.com/
- **PCI Specification:** https://www.imsglobal.org/question/index.html
- **Issue Tracker:** GitHub Issues (this repository)
- **SonarQube:** https://sonarqube.taotesting.info/
- **License:** GPL-2.0-only

## Working with AI Assistants

### Best Practices for AI-Assisted Development

1. **Always specify which PCI version** you're working with (OAT vs IMS)
2. **Read before editing** - Always read existing files before making changes
3. **Use migrations for PCI updates** - Never update PCI versions without creating a migration
4. **Test SCSS changes** - Always compile SCSS and check output
5. **Understand state machine** - Study Question.js state before modifying creator
6. **Check both creator and runtime** - Changes often affect both components
7. **Preserve CKEditor lifecycle** - Don't break editor init/destroy pattern
8. **Respect namespace requirements** - IMS PCIs must use IMS namespace
9. **Use task queue for bulk ops** - Don't process large datasets synchronously
10. **Add translations** - Update `en-US/messages.po` for new strings

### Common AI Assistant Tasks

**"Add a new property to the PCI":**
1. Update `imsPciCreator.json` (add to properties)
2. Update `propertiesForm.tpl` (add form field)
3. Update `Question.js` (add property handler)
4. Update `renderer.js` (use property in runtime)
5. Compile SCSS if styling needed
6. Test in TAO platform

**"Fix a bug in the creator":**
1. Read `Question.js` state file
2. Identify the bug location
3. Make minimal fix
4. Test state transitions still work
5. Verify CKEditor lifecycle intact

**"Update PCI to new version":**
1. Make code changes
2. Update version in `imsPciCreator.json`
3. Create migration file
4. Test migration in dev environment
5. Run migration

**"Add styling changes":**
1. Edit SCSS files (creator or runtime)
2. Run `grunt pcisamplessass`
3. Verify CSS output
4. Test in browser

## Conclusion

This extension demonstrates:
- TAO extension architecture
- PCI development (both creator and runtime)
- Migration from legacy to standards-compliant formats
- Task queue patterns for bulk operations
- State machine patterns for complex UIs
- Build system integration (Grunt)
- Internationalization in TAO

When working with this codebase:
- **Prefer IMS version** for all new work
- **Use migrations** for data/version changes
- **Test thoroughly** due to limited automated tests
- **Follow existing patterns** established in the codebase
- **Consider CKEditor lifecycle** when modifying creator

For questions or issues, refer to the TAO platform documentation and the IMS PCI specification.

---

**Document Version:** 1.0.0
**Last Updated:** 2026-01-11
**Codebase Version:** v1.3.3 (IMS PCI)
