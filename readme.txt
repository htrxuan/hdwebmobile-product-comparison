=== HDWebmobile Product Comparison ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: product comparison, compare products, comparison table, side by side, compare
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let shoppers compare products side by side in a simple table, for guests and logged-in customers, showing only published, visible products.

== Description ==

HDWebmobile Product Comparison lets shoppers add products to a comparison list from the shop or a product page, then view them side by side with the `[hdcmp_compare]` shortcode.

= Key Features =
* A simple "Add to comparison" / "Remove" link on shop and product pages
* A `[hdcmp_compare]` shortcode for a side-by-side comparison table
* Works for guests (a cookie) and logged-in customers (their own account) alike
* A configurable maximum number of products to compare at once

= Technical & Security Highlights =
* **Only visible products.** Each product is checked every time the list loads: drafts, private, trashed or hidden products never appear.
* **Self-cleaning list.** Products you unpublish or hide disappear from saved comparisons automatically.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Compares name, image, and price only in this version -- no custom attribute rows
* No AJAX "compare" widget/popup -- the toggle link and shortcode table are plain page content

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-product-comparison/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-product-comparison/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-product-comparison` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Add `[hdcmp_compare]` to any page, then go to **WooCommerce > HDWebmobile > Product Comparison** to set the maximum number of products.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
The Compare button uses WooCommerce's standard shop and product-page hooks, and the table is placed with a shortcode. Classic themes and block themes using WooCommerce templates are supported.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add products to compare =
Click "Add to comparison" on any shop or product page.

= 2. View the comparison =
Visit the page where you've placed the `[hdcmp_compare]` shortcode.

== Screenshots ==

1. The "Add to comparison" link on a product.
2. The comparison table from the [hdcmp_compare] shortcode.

== Changelog ==

= 1.0.0 =
* Initial release: guest- and account-based product comparison, with every listed product re-validated on every read.
