=== UCF Content Blocks ===
Contributors: ucfwebcom
Requires at least: 6.6
Tested up to: 6.8
Stable tag: 1.0.0-alpha.1
Requires PHP: 8.1
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

General UCF content blocks for the block editor: sections, highlights, heroes, cards, section navigation and quick links.


== Description ==

General content blocks for UCF sites. The blocks appear in the **UCF** category of the block inserter.

* **Section** (`ucf-content/section`): A full-width band with its own background. Every block inside it takes on its colors.
* **Highlight** (`ucf-content/highlight`): A fact, key figure or ranking pulled out of the page, with its source.
* **Hero** (`ucf-content/hero`): A page-opening band with an image, and its copy and buttons placed inside.
* **Card** (`ucf-content/card`): A box with any blocks inside, in a choice of designs (story, next step, audience tile, pathway, media tile) or plain.
* **Section Nav** (`ucf-content/section-nav`): A bar of links to the page's sections that stays at the top of the window.
* **Quick Links** (`ucf-content/quick-links`): Up to four task links, each a question a visitor arrives with.

The blocks are styled for the UCF WordPress block theme (UCF/ucf-wordpress-block-theme) and take their colors and type from it.


== Installation ==

= Manual installation =
1. Download the latest release from GitHub (https://github.com/UCF/ucf-content-blocks-plugin/releases) and unzip it into `wp-content/plugins/`.
2. Activate the plugin under **Plugins**.

= Composer installation =
1. Run `composer require ucf/ucf-content-blocks-plugin`. The package is on Packagist (https://packagist.org/packages/ucf/ucf-content-blocks-plugin).
2. Activate the plugin under **Plugins**.

= WP CLI installation =
1. `wp plugin install https://github.com/UCF/ucf-content-blocks-plugin/archive/main.zip --activate`.

Requires WordPress 6.6 and PHP 8.1.


== Changelog ==

= 1.0.0-alpha.1 =
* First release of the `ucf-content` blocks: Section, Highlight, Hero, Card, Section Nav and Quick Links.
* Blocks built from `@ucf/components` v1.0.0-alpha.2.

= 0.0.0 =
* Plugin set up as the release repo for the `ucf-content` blocks. No blocks released yet.


== Upgrade Notice ==

n/a


== Development ==

The blocks are built in UCF/ucf-react-component-library, not here. Its release workflow writes them into `blocks/` and opens a pull request in this repo. Don't edit `blocks/`: the next release overwrites it. See README.md.
