# MageSuite_QuoteAdditionalData

## Overview

- Module: `MageSuite_QuoteAdditionalData`
- Namespace: `MageSuite\QuoteAdditionalData`
- Package: `creativestyle/magesuite-quote-additional-data`
- GitLab repo: `magesuite/quote-additional-data`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Checkout`: the `cart` customer data section it extends
  - not declared: `Magento_Tax` (price display setting), `Magento_ConfigurableProduct` (child product lookup)
- Admin config: MageSuite tab, section `quote_additional_data`
- ACL: `MageSuite_QuoteAdditionalData::config_quote_additional_data`
- Config reader: `Helper/Configuration.php`

## Summary

Adds price fields to the `cart` customer data section so the minicart can show crossed-out prices and discounts: the regular (original) product price per item, the row total of the final and of the original price, and the discount percentage. The data is produced by pluggable processors that projects can disable or extend through `di.xml`; theme-creativeshop's minicart item template uses the row totals.

## Features

### 1. Item and cart processors (IPET-375)

- Why: style special and promotion prices in the minicart according to the design
- Entry: `Plugin/Checkout/CustomerData/AbstractItem/AddAdditionalDataToQuoteItem.php` `afterGetItemData` on `\Magento\Checkout\CustomerData\AbstractItem` (sortOrder 10) and `Plugin/Checkout/CustomerData/Cart/AddAdditionalDataToQuote.php` `afterGetSectionData` on `\Magento\Checkout\CustomerData\Cart` (sortOrder 20), both in `etc/frontend/di.xml`; processor lists in `etc/di.xml` (`additionalDataProcessors`)
- Config: `quote_additional_data/general/is_enabled`, default `0`, read in default scope only
- Logic:
  - item processors implement `Api/QuoteItemAdditionalDataProcessorInterface` and return keys merged into the item data; cart processors implement `Api/QuoteAdditionalDataProcessorInterface` and get and return the whole section
  - each processor has an `isEnabled` constructor argument (default `true`), so a project switches one off with a `di.xml` argument; items of the wrong interface are skipped silently
  - item processors run before cart processors, which read the item keys
- Gotchas:
  - the fields reach the frontend only through customer data, i.e. the minicart and checkout sidebar, not server-rendered cart pages

### 2. Product original price (IPET-2642)

- Entry: `Model/Checkout/CustomerData/QuoteItemAdditionalDataProcessor/ProductOriginalPrice.php`
- Logic:
  - adds `product_original_price` (formatted) and `product_original_price_value`
  - regular price of the item product (the child for configurables) compared with `base_price_incl_tax` of the quote item; equal within `EPSILON` means no original price (`null`); IPET-2642 added the float-safe comparison after a bundle without special price showed two prices
  - with the tax display "excl. tax" it returns the regular price base amount, with "incl. tax" the regular price; with "both" it returns `null`
- Gotchas:
  - the excl. tax branch reads the regular price of `$product` (the configurable parent), not of the child used for the comparison
  - the comparison uses base-currency item price against the product's regular price, so in a non-base display currency the values are not comparable

### 3. Row totals and discount percentage (MGS-5420, FR-174, IPET-1148)

- Entry: `Model/Checkout/CustomerData/QuoteAdditionalDataProcessor/RowTotalProductPrice.php`, `.../DiscountPercentage.php`, in this order in `etc/di.xml`
- Logic:
  - `row_total_product_price(_value)` = `product_price_value` × qty; `row_total_product_original_price(_value)` only when the original price is greater than the final price (MGS-5420: non-discounted items showed as 0 % discount)
  - `discount_percentage` = rounded `(original − final) / original × 100`, `null` without an original price or when both are equal (FR-174: guard against a zero original price of a free product)
  - `calculateDiscountPercentage()` is public so projects can change the rounding (IPET-1148: shown discount 1 % lower than the catalog price rule)
- Gotchas:
  - `DiscountPercentage` does not check that the original price is greater than the final price, unlike the row totals, so a negative percentage is possible
  - theme-creativeshop `src/Magento_Checkout/web/template/minicart/item/default.html` uses `row_total_product_price` and `row_total_product_original_price`; renaming keys breaks it

## Known inaccuracies

- `README.md` only links to a Confluence page
- `composer.json` license is `GPL-3.0`, other MageSuite modules use OSL-3.0

## Tests

- `Test/Integration/Model/Checkout/CustomerData/`: original price, discount percentage and row totals for a product with and without special price, through the real `cart` section
- Tests still use `@magento*` docblock annotations
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-quote-additional-data/Test/Integration/` (run as in `mgs-cli`)
- Not covered: configurable and bundle products, tax display modes, non-base currency
