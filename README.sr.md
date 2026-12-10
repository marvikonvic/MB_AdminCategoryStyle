# MB_AdminCategoryStyle

![MB_AdminCategoryStyle - Neaktivne kategorije u Magento 2 Adminu](docs/images/admin-category-style-banner-sr.png)

[![Version](https://img.shields.io/badge/version-1.0.0-0A66C2.svg)](https://github.com/marvikonvic/MB_AdminCategoryStyle)
[![Magento](https://img.shields.io/badge/Magento-2.4.9%20tested-EE672F.svg?logo=magento&logoColor=white)](https://github.com/marvikonvic/MB_AdminCategoryStyle)
[![PHP](https://img.shields.io/badge/PHP-8.5.4%20tested-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-2EA44F.svg)](LICENSE)

**Srpski** · [English](README.md)

Magento 2 Admin modul koji olakšava razlikovanje neaktivnih kategorija u stablu kategorija.

## Sadržaj

- [1. O modulu](#mb_admincategorystyle)
- [3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost](#3-ključne-funkcije-tehnologije-preduslovi-i-kompatibilnost)
  - [3.1 Zašto je modul koristan za Magento administratore?](#31-zašto-je-modul-koristan-za-magento-administratore)
  - [Ključne funkcije](#ključne-funkcije)
  - [Tehnologije](#tehnologije)
  - [Preduslovi](#preduslovi)
  - [Kompatibilnost](#kompatibilnost)
- [4. Instalacija](#4-instalacija)
  - [Instalacija putem Composera](#instalacija-putem-composera)
  - [Ručna instalacija](#ručna-instalacija)
  - [Aktiviranje modula](#aktiviranje-modula)
- [5. Ažuriranje](#5-ažuriranje)
- [6. Uklanjanje](#6-uklanjanje)
- [7. Upotreba](#7-upotreba)
- [8. Konfiguracija](#8-konfiguracija)
- [Demo](#demo)
- [9. Snimci ekrana](#9-snimci-ekrana)
- [10. Preuzimanje arhive](#10-preuzimanje-arhive)
- [12. Licenca](#12-licenca)

## 3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost

### 3.1 Zašto je modul koristan za Magento administratore?

Administratori kataloga odmah vide koje su kategorije neaktivne dok uređuju stablo kategorija.

### Ključne funkcije

Na stranici **Catalog > Categories**:

- aktivne kategorije zadržavaju originalni Magento izgled;
- neaktivne kategorije dobijaju svetliju boju fonta (`#777`);
- klik, izmena, proširivanje stabla i prevlačenje kategorija ostaju nepromenjeni.

Modul koristi postojeću Magento CSS klasu `not-active-category`. Ne menja Magento core, podatke kategorija niti ponašanje prodavnice. Nema JavaScript, bazne tabele, cron poslove ni Admin konfiguraciju.

### Tehnologije

Magento Admin layout XML učitava CSS samo na stranici **Catalog → Categories**. CSS koristi Magento klase stabla `no-active-category` i `not-active-category`.

### Preduslovi

Magento instalacija sa paketima `magento/framework` i `magento/module-catalog`, pristup komandnoj liniji i Composer ili Git/ZIP.

### Kompatibilnost

Dokumentovani ciljni opseg obuhvata Magento Open Source i Adobe Commerce 2.4.5+. Snimak sa staginga predstavlja Magento Open Source 2.4.7-p3. Projekat takođe beleži proveru na Magento 2.4.9 i PHP 8.5.4. Stil se primenjuje u Magento Admin panelu nezavisno od storefront teme.

## 4. Instalacija

Komande pokrenite iz korena Magento projekta. Izaberite jedan način instalacije.

### Instalacija putem Composera

Instalirajte razvojnu verziju sa [Packagista](https://packagist.org/packages/marvikonvic/module-admin-category-style). Paket trenutno nema stabilno izdanje, pa navedite `dev-main`.

```bash
composer require marvikonvic/module-admin-category-style:dev-main
```

Za instalaciju direktno sa GitHub-a, dodajte VCS repozitorijum pre pokretanja iste komande.

```bash
composer config repositories.mb-admin-category-style vcs https://github.com/marvikonvic/MB_AdminCategoryStyle.git
composer require marvikonvic/module-admin-category-style:dev-main
```

### Ručna instalacija

Klonirajte repozitorijum u direktorijum modula ili tu raspakujte [ZIP grane main](https://github.com/marvikonvic/MB_AdminCategoryStyle/archive/refs/heads/main.zip), tako da se `registration.php` nalazi direktno u njemu.

```bash
git clone https://github.com/marvikonvic/MB_AdminCategoryStyle.git app/code/MB/AdminCategoryStyle
```

### Aktiviranje modula

```bash
bin/magento module:enable MB_AdminCategoryStyle
bin/magento setup:upgrade
bin/magento cache:clean layout block_html
```

U produkcionom režimu ponovo izgradite Admin statičke resurse kroz redovan proces objave.

## 5. Ažuriranje

Za Composer instalaciju pokrenite `composer update marvikonvic/module-admin-category-style`. Za ručnu instalaciju ažurirajte klon komandom `git -C app/code/MB/AdminCategoryStyle pull --ff-only` ili zamenite fajlove modula kopijom iz novije arhive.

Zatim pokrenite `bin/magento setup:upgrade` i `bin/magento cache:clean layout block_html`.

U produkcionom režimu ponovo izgradite Admin statičke resurse kroz redovan proces objave.

## 6. Uklanjanje

Najpre pokrenite `bin/magento module:disable MB_AdminCategoryStyle`, pa uklonite Composer paket komandom `composer remove marvikonvic/module-admin-category-style` ili premestite direktorijum ručno instaliranog modula van projekta.

Posle uklanjanja modula pokrenite `bin/magento setup:upgrade` i `bin/magento cache:clean layout block_html`.

U produkcionom režimu ponovo izgradite Admin statičke resurse kroz redovan proces objave.

## 7. Upotreba

Otvorite **Catalog → Categories** da biste videli stablo kategorija. Neaktivne kategorije prikazane su svetlijom bojom.

## 8. Konfiguracija

Boja se nalazi u fajlu:

[`view/adminhtml/web/css/category-tree.css`](view/adminhtml/web/css/category-tree.css).

Podrazumevana vrednost je `#777`. Aktivne kategorije nemaju dodatno CSS pravilo i zato ostaju nepromenjene.

## Demo

[Otvorite Stagento demo Admin](https://demo.stagento.com/admin_hooi9oz/)

## 9. Snimci ekrana

![Prikaz aktivnih i neaktivnih kategorija u Magento Admin panelu](docs/images/admin-category-tree-stage.png)

## 10. Preuzimanje arhive

[Preuzmite ZIP arhivu grane main](https://github.com/marvikonvic/MB_AdminCategoryStyle/archive/refs/heads/main.zip). Verzija u Composer manifestu je `1.0.0`.

## 12. Licenca

[GNU General Public License, verzija 3 ili novija](LICENSE) (`GPL-3.0-or-later`).
