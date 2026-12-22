# Changelog

## Unreleased

- Add a `clear_faq_block_schema_allowed_html` filter so developers can choose which HTML tags are kept in the FAQ schema answers.
- Print every answer, including the ones that are closed on screen, and hide the plus/minus icon, so a printed or saved-as-PDF FAQ is complete.
- Give the design picker in the block settings an accessible name, so screen readers announce "Design" when they reach the Cards / Lines / Minimal options.
- Keep the plus/minus icon visible in Windows High Contrast (forced colours) mode, where background colours are overridden and the icon used to disappear.
- List each question once in the FAQ schema when the same FAQ is rendered more than once in a request (for example by an excerpt or feed that runs the content filters again), instead of printing duplicate entries.
- Fix *Paste a list* stripping real text from the start of a line: a question such as "A-Z of shipping" or "A.I. tools" lost its first letters because they looked like an "A:" prefix. Dot, bracket and dash prefixes now need a following space; "Q:" and "A:" work as before.
- Load the plugin text domain and register script translations, so the editor UI (buttons, labels, placeholders) can be translated, not just the PHP strings.
- Add a GitHub Actions workflow that lints the PHP, runs `npm run build` and fails if the committed `build/` is out of date.
- Add a WordPress.org-format `readme.txt` (already listed in `package.json` files, but missing), covering description, installation, FAQ and the `clear_faq_block_schema` filter.
