## 🚀 Installation
1. Download the plugin folder or zip file.
2. Upload it to `/wp-content/plugins/role-based-page-lock/`.
3. Activate the plugin through the **Plugins** menu in WordPress.
4. Go to **Settings → Page Lock** to configure your lock message.
5. Edit any **Page**, scroll to the **Page Access Control** box, and select which roles can view the page.


---


## 🧭 How It Works
- If no roles are selected, the page is public.
- If roles are selected, only users with those roles can see the content.
- Unauthorized visitors will see your **custom lock message** in place of the page content.
- The rest of your theme (header, menu, footer) will display normally.


---


## 🛠️ Developer Notes
- Uses the `the_content` filter to replace content safely.
- Settings stored via WordPress Options API.
- Page role access stored via post meta `_rbpl_allowed_roles`.
- Fully compatible with Gutenberg and Classic Editor.

## 🧱 Changelog
### 1.1.0
- Changed restriction method to only lock page content (header/footer visible).
- Improved compatibility with themes and plugins.


### 1.0.0
- Initial development.


---


## 🪪 License
This plugin is open-source software licensed under the [GPLv2 or later](https://www.gnu.org/licenses/gpl-2.0.html).
