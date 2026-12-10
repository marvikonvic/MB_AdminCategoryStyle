# MB_AdminCategoryStyle

![MB_AdminCategoryStyle - Spot inactive categories in Magento 2 Admin](docs/images/admin-category-style-banner-en.png)

[![Version](https://img.shields.io/badge/version-1.0.0-0A66C2.svg)](https://github.com/marvikonvic/MB_AdminCategoryStyle)
[![Magento](https://img.shields.io/badge/Magento-2.4.9%20tested-EE672F.svg?logo=magento&logoColor=white)](https://github.com/marvikonvic/MB_AdminCategoryStyle)
[![PHP](https://img.shields.io/badge/PHP-8.5.4%20tested-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-2EA44F.svg)](LICENSE)

[Srpski](README.sr.md) · **English**

A Magento 2 Admin module that makes inactive categories easier to distinguish in the category tree.

## Table of contents

- [1. Overview](#mb_admincategorystyle)
- [3. Key features, tech stack, prerequisites and compatibility](#3-key-features-tech-stack-prerequisites-and-compatibility)
  - [3.1 Why is the module useful for Magento administrators?](#31-why-is-the-module-useful-for-magento-administrators)
  - [Key features](#key-features)
  - [Tech stack](#tech-stack)
  - [Prerequisites](#prerequisites)
  - [Compatibility](#compatibility)
- [4. Installation](#4-installation)
  - [Composer installation](#composer-installation)
  - [Manual installation](#manual-installation)
  - [Enable the module](#enable-the-module)
- [5. Updating](#5-updating)
- [6. Removing](#6-removing)
- [7. Usage](#7-usage)
- [8. Configuration](#8-configuration)
- [Demo](#demo)
- [9. Screenshots](#9-screenshots)
- [10. Download](#10-download)
- [12. License](#12-license)

## 3. Key features, tech stack, prerequisites and compatibility

### 3.1 Why is the module useful for Magento administrators?

Catalog administrators can spot inactive categories at a glance while editing the category tree.

### Key features

On **Catalog > Categories**:

- active categories retain Magento's original appearance;
- inactive categories use a lighter font color (`#777`);
- clicking, editing, expanding the tree, and dragging categories remain unchanged.

The module uses Magento's existing `not-active-category` CSS class. It does not modify Magento core, category data, or storefront behavior. It contains no JavaScript, database tables, cron jobs, or Admin configuration.

### Tech stack

A Magento Admin layout XML file loads the CSS only on **Catalog → Categories**. The CSS targets Magento's `no-active-category` and `not-active-category` tree classes.

### Prerequisites

A working Magento installation with `magento/framework` and `magento/module-catalog`, shell access and either Composer or Git/ZIP.

### Compatibility

The documented target is Magento Open Source and Adobe Commerce 2.4.5+. The staging screenshot records Magento Open Source 2.4.7-p3. The project also records a check on Magento 2.4.9 and PHP 8.5.4. The style runs in Magento Admin independently of the storefront theme.

## 4. Installation

Run the commands from the Magento project root. Choose one installation method.

### Composer installation

Install the development version from [Packagist](https://packagist.org/packages/marvikonvic/module-admin-category-style). The package currently has no stable release, so specify `dev-main`.

```bash
composer require marvikonvic/module-admin-category-style:dev-main
```

To install directly from GitHub instead, add the VCS repository before running the same command.

```bash
composer config repositories.mb-admin-category-style vcs https://github.com/marvikonvic/MB_AdminCategoryStyle.git
composer require marvikonvic/module-admin-category-style:dev-main
```

### Manual installation

Clone the repository into the module directory or extract the [main branch ZIP](https://github.com/marvikonvic/MB_AdminCategoryStyle/archive/refs/heads/main.zip) there so that `registration.php` is directly inside it.

```bash
git clone https://github.com/marvikonvic/MB_AdminCategoryStyle.git app/code/MB/AdminCategoryStyle
```

### Enable the module

```bash
bin/magento module:enable MB_AdminCategoryStyle
bin/magento setup:upgrade
bin/magento cache:clean layout block_html
```

In production mode, rebuild Admin static assets through your deployment process.

## 5. Updating

Run `composer update marvikonvic/module-admin-category-style` for a Composer installation. For a manual installation, update the clone with `git -C app/code/MB/AdminCategoryStyle pull --ff-only` or replace the module files with a copy from the newer archive.

Then run `bin/magento setup:upgrade` and `bin/magento cache:clean layout block_html`.

In production mode, rebuild Admin static assets through your deployment process.

## 6. Removing

Run `bin/magento module:disable MB_AdminCategoryStyle` first, then remove the Composer package with `composer remove marvikonvic/module-admin-category-style` or move the manual module directory out of the project.

Run `bin/magento setup:upgrade` and `bin/magento cache:clean layout block_html` after removing the module.

In production mode, rebuild Admin static assets through your deployment process.

## 7. Usage

Open **Catalog → Categories** to view the category tree. Inactive categories appear in a lighter color.

## 8. Configuration

The color is defined in:

[`view/adminhtml/web/css/category-tree.css`](view/adminhtml/web/css/category-tree.css).

The default value is `#777`. No additional CSS rule is applied to active categories, so their original appearance is preserved.

## Demo

[Open the Stagento demo Admin](https://demo.stagento.com/admin_hooi9oz/)

## 9. Screenshots

![Active and inactive categories in the Magento Admin panel](docs/images/admin-category-tree-stage.png)

## 10. Download

[Download the ZIP archive for main](https://github.com/marvikonvic/MB_AdminCategoryStyle/archive/refs/heads/main.zip). The Composer manifest identifies the module as version `1.0.0`.

## 12. License

[GNU General Public License, version 3 or later](LICENSE) (`GPL-3.0-or-later`).
