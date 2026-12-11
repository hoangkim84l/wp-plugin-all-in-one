# My Woo All In One (My Woo AIO)

**My Woo All In One** is a modular WordPress/WooCommerce plugin that lets site administrators enable or disable individual storefront and admin features independently without bloating the website.

---

## 🌟 Available Features (Modules)

You can enable or disable modules from the **My Woo AIO → Modules** admin page (`myaio_active_modules`). Only activated modules whose implementation files exist are loaded at runtime.

### Implemented Modules

- **💬 Chat Bubble (`chat-bubble`)**: Adds a floating chat widget on the frontend (`wp_footer`) where visitors can submit their name, email, and message via AJAX. Messages (along with IP and user-agent metadata) are stored in a custom `{prefix}myaio_chat_messages` table and managed from **My Woo AIO → Tin nhắn** in WP Admin.
- **📸 Comment Image Upload (`comment-upload`)**: Adds a multi-file upload field (up to 3 images, max 2MB each, JPG/PNG) to WooCommerce product review forms by injecting `enctype="multipart/form-data"` via JS. Uploaded image URLs are saved in `myaio_comment_images` comment meta and displayed on both frontend product reviews and WP Admin comment lists.
- **📖 Change "Read More" text (`read-more`)**: Filters `the_content_more_link` and `excerpt_more` on the frontend to standardize the link text to localized `"Read More"`.
- **⬆️ "Scroll to Top" Button (`scroll-to-top`)**: Injects a floating "Scroll to Top" button on the frontend that appears after scrolling 300px and smoothly scrolls back to the top.

### Planned / Registered Modules (Not Yet Implemented)

The following module slugs are registered in `MyAIO_Module_Manager` and appear on the **My Woo AIO → Modules** settings screen, but their `modules/*.php` files have not been implemented yet:

- **⚙️ Permalink Settings (`permalink`)**: Advanced customization of static URL structures.
- **📁 Category Page Optimization (`category-page`)**: Interface and UX optimizations for product category pages.
- **🏷️ Tags Enhancements (`tags`)**: Expands and customizes WooCommerce tags.
- **🔄 Load More Button (`loadmore`)**: Adds a "Load More" button or infinite scroll to replace traditional pagination.
- **💰 Price Engine (`price-engine`)**: Rule-based product price customization and recalculation.

---

## 📁 Project Structure

```text
├── my-woo-all-in-one.php   # Plugin entry point, constants, and bootstrapper
├── core/
│   ├── loader.php          # Initializes i18n, core, admin, ajax, and active modules
│   ├── module-manager.php  # Registers modules and loads active modules/*.php files
│   ├── i18n.php            # Loads the my-woo-aio text domain
│   ├── ChatService.php     # DB table setup and CRUD for chat messages
│   └── CommentImageService.php # Upload validation, wp_handle_upload, and comment meta
├── admin/
│   ├── admin.php           # Loads admin menu, settings, and admin assets
│   ├── menu.php            # Registers My Woo AIO & Modules admin pages
│   ├── settings.php        # Registers and sanitizes myaio_active_modules option
│   ├── assets-loader.php   # Enqueues admin CSS/JS on plugin pages
│   └── pages/              # Dashboard and Modules settings templates
├── modules/                # Individual feature modules loaded when enabled
├── frontend/assets/        # Frontend CSS/JS for Chat Bubble and Comment Upload
├── ajax/ajax.php           # Reserved for centralized AJAX endpoint registration
├── languages/              # Translation files (includes Vietnamese: vi)
└── tests/                  # PHPUnit unit tests with mocked WordPress dependencies
```

---

## 💻 System Requirements

- **WordPress:** Version 5.8 or higher.
- **WooCommerce:** Version 6.0 or higher (required for product review features).
- **PHP:** PHP 7.4 or PHP 8.x recommended.
- **Database:** Compatible with WordPress's default MySQL/MariaDB.

---

## 🛠️ Installation Guide

You can install this plugin using 2 methods:

### Method 1: Install via Git (For Developers)
1. Open your Terminal and navigate to the WordPress plugins directory: `cd wp-content/plugins/`
2. Clone the repository: `git clone git@github.com:hoangkim84l/wp-plugin-all-in-one.git my-woo-all-in-one`
3. Go to the WordPress admin dashboard → **Plugins** and click **Activate** for `My Woo All In One`.

### Method 2: Install via ZIP file
1. Download the source code as a `.zip` file.
2. Go to the WordPress admin dashboard → **Plugins** → **Add New** → **Upload Plugin**.
3. Choose the downloaded `.zip` file, install, and click **Activate**.

---

## 🚀 How to Use

1. After activation, a **My Woo AIO** menu appears in the WordPress admin sidebar.
2. Go to **My Woo AIO → Modules** to view all registered modules.
3. Check the boxes next to the features you want to enable and click **Save Changes** (saving also flushes WordPress rewrite rules).
4. Enabled modules are loaded automatically from `modules/{slug}.php`.

### 💡 Note on the Chat Bubble feature
- When the **Chat Bubble (`chat-bubble`)** module is enabled, a **Tin nhắn** (Messages) submenu appears under **My Woo AIO**.
- From this page, administrators can view customer messages, sender email/IP, status, and click **Đã xem** (Mark as Read) to update a message's status.

---

## 🧪 Testing & Code Style

Unit tests use **PHPUnit** with mocked WordPress functions and `$wpdb` (no live database required):

```bash
# Run all unit tests
phpunit tests

# Or run individual test suites
phpunit tests/ChatServiceTest.php
phpunit tests/CommentImageServiceTest.php
```

PHP code style configuration is provided via [`.php-cs-fixer.dist.php`](.php-cs-fixer.dist.php) using `@auto` rules.

---
*Developed by 7_les.*
