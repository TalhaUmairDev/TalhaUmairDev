# Muhammad Talha Umair Jan

**Senior WordPress Developer · WooCommerce · PHP · JavaScript**

I build WordPress sites and tools for the people who run them. I’m particularly interested in the work that happens behind a storefront, from preparing a product catalog to tracking a deposit and collecting the balance on delivery.

## Project directory

| Project | What to look for |
| --- | --- |
| [WooCommerce Stock Cover](https://github.com/TalhaUmairDev/woo-stock-cover) | Reorder estimates from 30 days of sales, quantity refunds and shared variation stock |
| [WordPress Media Audit](https://github.com/TalhaUmairDev/wp-media-audit) | A read-only WP-CLI command with paginated image queries and CSV or JSON output |
| [Case Study Library](https://github.com/TalhaUmairDev/custom-post) | Custom post types, service taxonomies and an Elementor-friendly shortcode |
| [Catalog Check](https://github.com/TalhaUmairDev/catalog-check) | An offline JavaScript tool for checking WooCommerce CSV files |
| [PDF Generation](https://github.com/TalhaUmairDev/PDF-Generation-) | PDF generation project |

[Browse all public repositories](https://github.com/TalhaUmairDev?tab=repositories)

## Code walkthroughs

### [Stock Cover](https://github.com/TalhaUmairDev/woo-stock-cover/blob/main/woo-stock-cover.php)

Two variations may sell separately but draw from the same inventory. The report groups demand by the product that owns the stock before calculating a reorder quantity. [The tests](https://github.com/TalhaUmairDev/woo-stock-cover/blob/main/tests/run.php) simulate a shared stock pool across two pages of orders.

### [Media Alt Review](https://github.com/TalhaUmairDev/wp-media-audit/blob/main/wp-media-audit.php)

This command separates missing metadata from empty descriptions so editors can check each image in context. It leaves the media library unchanged.

```sh
wp media-alt review --format=json --batch=100
```

### [Catalog Check](https://github.com/TalhaUmairDev/catalog-check)

A browser tool for reviewing a WooCommerce CSV before import. It points duplicate SKUs back to the original record and checks regular and sale prices. Catalog data stays on the device.

[Download the project](https://github.com/TalhaUmairDev/catalog-check/archive/refs/heads/main.zip), unzip it and open `index.html`. Choose **Try sample data** to find three issues in five products.

### [Case Study Library](https://github.com/TalhaUmairDev/custom-post)

A WordPress plugin for agencies that want to publish a case study once and show it on several service pages. It combines a custom post type, a hierarchical taxonomy and a responsive grid. A service page can request its three latest store projects with one shortcode.

```text
[tud_studies service="woocommerce" limit="3"]
```

[Plugin source](https://github.com/TalhaUmairDev/custom-post/blob/main/custom-post.php) · [Shortcode tests](https://github.com/TalhaUmairDev/custom-post/blob/main/tests/shortcode.php)

## What I work on

- **WooCommerce operations** — advance deposits, cash on delivery, payment verification and order notifications
- **Storefronts** — dynamic product archives, custom fields, Elementor templates and mobile layouts
- **Site maintenance** — performance profiling, caching, migrations and content integrity checks

I work with PHP, JavaScript, MySQL, WordPress hooks, REST APIs, ACF, Elementor and Git. I’m open to remote WordPress and WooCommerce engineering roles.
