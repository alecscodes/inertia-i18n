# 🌍 inertia-i18n

[![Latest Version on Packagist](https://img.shields.io/packagist/v/alecscodes/inertia-i18n.svg?style=flat-square)](https://packagist.org/packages/alecscodes/inertia-i18n)
[![Total Downloads](https://img.shields.io/packagist/dt/alecscodes/inertia-i18n.svg?style=flat-square)](https://packagist.org/packages/alecscodes/inertia-i18n)
[![License](https://img.shields.io/packagist/l/alecscodes/inertia-i18n.svg?style=flat-square)](LICENSE.md)

Minimal i18n bridge for **Laravel + Inertia.js** — share your PHP and JSON translation files with the frontend.

## Requirements

- PHP `^8.2`
- Laravel `^10.0 || ^11.0 || ^12.0 || ^13.0`
- Inertia Laravel `^2.0 || ^3.0`

## Install

```bash
composer require alecscodes/inertia-i18n
```

## Publish

```bash
php artisan vendor:publish --tag=inertia-i18n-js
php artisan vendor:publish --tag=inertia-i18n-config
```

## Configure

In `config/inertia-i18n.php`, set `shared` to only the groups used on every page (e.g. `common`, `nav`) and load everything else per-page with `->withTranslations()`.

```php
'shared' => ['common', 'nav'];
```

You can also use `['*']` in `config/inertia-i18n.php` to load all translation files on every page. This is a convenient quickstart for small apps (no need to touch each controller), but it can become heavy if you have a lot of translations.

```php
'shared' => ['*'],
```

## Frontend

```ts
import { useTranslation } from '@/vendor/inertia-i18n/useTranslation';

const page = /* get the Inertia page object from your adapter */
const { t, tc, locale } = useTranslation(page.props);

t('settings.two_factor.title') // Two-factor authentication
```

## Backend

When using `['*']` in the config to load all translations globally, the `->withTranslations()` calls are not required.

```php
return Inertia::render('Dashboard')
    ->withTranslations('dashboard', 'widgets');
```

## Localization

Translation files are loaded from:

- `lang/{locale}/**/*.php`
- `lang/{locale}/**/*.json`  
  (subdirectories are supported)

Language switching can be implemented using any method you prefer
(e.g., route parameters, session, cookies, etc.).

Set the locale before rendering the Inertia response:

```php
app()->setLocale($locale);
```

---

## 📄 License

Anyone may use, change and share this project free of charge, at home or at work. **Nobody may sell it** or charge money for it, including paid hosting or support: [MIT License with the Commons Clause](LICENSE.md).

You may use it inside an application that you sell. You may not sell the package itself. Versions released before this change stay under the MIT License.

## ⚠️ Disclaimer

Inertia i18n is provided **"as is"**, without warranty of any kind. You use it at your own risk, and the authors are not liable for any loss or damage, to the maximum extent permitted by law. By installing or running it, you confirm that you have read and accept the [disclaimer](DISCLAIMER.md) and the license, and that you have checked the code yourself. If you do not agree, do not use it.

---

<p align="center">Made with ♥ for the Laravel community</p>
