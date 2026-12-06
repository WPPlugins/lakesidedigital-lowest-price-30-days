=== LakesideDigital Lowest Price 30 Days & Price History for Online Shops ===
Contributors: lakesidedigital
Tags: omnibus, lowest price, price history, sale price, woocommerce
Requires at least: 6.5
Tested up to: 7.1
Requires PHP: 7.4
Requires Plugins: woocommerce
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Records every price change and shows the lowest price of the last 30 days before a discount, as the EU Omnibus Directive requires.

== Description ==

Since May 2022, shops in the EU that announce a price reduction must also show the lowest price of the 30 days before the reduction (Omnibus Directive, Art. 6a of the Price Indication Directive). This plugin keeps a price history for every WooCommerce product and variation and shows that reference price next to the sale price.

**Price history**

* **Every price change recorded** – regular price, sale price and active price of simple products and each variation, whether you edit in the admin, use quick edit, bulk edit, an import, the REST API or scheduled sales.
* **Current prices recorded on activation** – in small batches in the background, so large catalogs stay fast.
* **Price History screen** – WooCommerce > Price History lists all changes, newest first, filterable by product.
* **Meta box on the product screen** – the last changes and the lowest price the shop shows right now, per variation.
* **Own database table** – fast lookups, no growth of your postmeta table, automatic clean-up after a period you choose.

**In your shop**

* **"Lowest price in the last 30 days before the discount: €19.99"** below the price of discounted products.
* **Variations** – the notice updates when a customer picks a variation.
* **Correct reference period** – the 30 days before the current price took effect, not the 30 days before today.
* **Shop, category and product pages** – choose where it appears. Block themes and classic themes are supported.
* **Your own text** with the placeholders {price} and {days}, and a period other than 30 days if you need it.
* **Shortcode** `[ldlp_lowest_price id="123"]` for custom layouts.
* **Tax display** follows your WooCommerce setting (prices including or excluding tax).
* **HPOS compatible.**

The free plugin is fully functional and has no limits on products or price changes.

**Pro version**

* Price chart per product in the admin and, optionally, in the shop
* Exceptions for new products and for gradual price reductions
* Different settings per product category
* Import of earlier prices from a CSV file
* Compliance report: discounted products without a known earlier price, CSV export

The plugin shows prices from your shop's own data. It does not give legal advice; check the rules that apply to your shop.

== Installation ==

1. Install and activate the plugin. WooCommerce is required.
2. Open WooCommerce > Settings > Products > Lowest price and adjust the text and where it appears.
3. Prices are recorded from now on. For discounts that started earlier, the regular price is shown until a history exists (or nothing, if you prefer).

== Frequently Asked Questions ==

= Why does a product show its regular price as the lowest price? =

The plugin can only know prices from the moment it was activated. Until a product has a recorded price before its current discount, the regular price is used. You can hide the notice in that case instead.

= Which period is used? =

The lowest price during the chosen number of days before the current price took effect. If the price changed several times during a sale, each change starts a new reference period.

= Does it work with variable products? =

Yes. Each variation has its own history, and the notice changes with the selected variation.

= Does it slow down my shop? =

The history is stored in its own indexed table and read once per product and page load.

== External services ==

The plugin includes the Freemius SDK. Only if you opt in on the activation screen, basic site and account data is sent to Freemius (freemius.com) for license management and product improvement. If you skip the opt-in, nothing is sent. Terms: https://freemius.com/terms/ – Privacy: https://freemius.com/privacy/

== Screenshots ==

1. Lowest price below the sale price on a product page.
2. Price History screen with all changes.
3. Lowest price settings.

== Changelog ==

= 1.0.0 =
* First release.
