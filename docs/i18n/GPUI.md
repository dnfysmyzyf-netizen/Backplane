# The GPUI client's language

`native/gpui/src/i18n.rs` loads four compiled catalogs in `i18n/` (English, Japanese, Spanish and Simplified Chinese).
Settings → Language stores the choice in `local::Local::lang` on this device. `i18n::set_choice` applies it immediately.
Automatic follows LC_ALL, LC_MESSAGES, LANGUAGE or LANG, then AppleLanguages on macOS or the Windows user locale.

The desktop option **简体中文** stores `zh-Hans`. Automatic recognizes `zh`, `zh-Hans`, `zh-CN` and `zh-SG` (including
underscore and encoding variants). An explicit script takes precedence over a region. Traditional Chinese locales
keep the existing English fallback. The desktop does not change the hub's language or the language of agent replies.

`i18n/zh-Hans.msg` is a partial desktop translation. Add translated keys in the order of `en.msg`, preserving
argument names. Omit untranslated entries so the English text stays current. Run `python3 scripts/i18n-check.py`
to check for unknown keys, duplicate keys and mismatched arguments. The mobile language menus are unchanged.
Linux needs an installed font with Simplified Chinese coverage, such as Noto Sans CJK SC, for glyphs outside the bundled Japanese subset.

How a string reaches the screen:

- **English written in the code, or sent by the hub for display** goes through `tr(text)` / `trs(text)` at the place it is drawn. The catalog is
  searched by its English words: an exact message, or a message with `{args}`, `plural` and `select` matched as a template and rendered in
  the selected language with what it captured (`tr("12 threads")` finds `thread.count`). Text the catalog does not know (agent words, titles, file names)
  comes back unchanged, so chrome and content can share a widget as long as only the chrome is passed through `tr`.
- **A message by key**: `t("settings.lang")`, `tf("gpui.keys.fixed", &[("key", k.into())])`. Use it where one English text has two meanings
  (the reverse lookup picks the first key in order) or where the arguments are not worth a template match.
- Never translate: ids, action names, registered control labels (`ctl` entries and `ui:` ids are what the e2e drivers press), strings compared with hub data,
  log lines, file names, thread titles, agent text, URLs, and what is sent to the hub (a thread's title made by the client stays English).
- Use ICU `plural` where the number changes the wording. Japanese and Chinese can use just `other` or a single placeholder.

Add new source keys to the corresponding sections of `i18n/en.msg`, `i18n/ja.msg` and `i18n/es.msg`. The existing helper is
`scripts/i18n-add.py <section> gpui < entries.tsv` (key, English, 日本語 per line; key `-` makes one from the words; an English text already in the
catalog is not added twice). `python3 scripts/i18n-check.py` is the catalog gate (all keys in ja and es, matching arguments for every translation); the client's tests run it too
(`i18n::tests::every_key_has_a_japanese_and_spanish_entry_and_the_same_arguments`).

Tests that keep it so (`native/gpui/src/i18n_scan.rs`):

- every `tr("..")`/`trs("..")` literal in the source is a catalog message (or template) with a Japanese entry; every `t("key")`/`tf("key", ..)` is a key in both;
- no file outside `PENDING` has an English screen string that bypasses the catalog; a literal that is not for a person says so with a
  `/* i18n-ok: why */` at the start of its line. `PENDING` only shrinks: a lane removes its files when it has moved them.

Rig: `BACKPLANE_GPUI_I18N_MISSES=<file>` appends each English text `tr` could not find (in Japanese) once; walk the screens and read it.
The font is Noto Sans Mono CJK JP by default (`local::FONTS`), with the system's CJK fallback behind JetBrains Mono: Linux (fontconfig), macOS (Hiragino),
Windows (Yu Gothic / Meiryo). The Linux client also compiles in Noto Sans CJK JP Regular and Bold, subset to JIS X 0208 and every character of `ja.msg`
(`assets/fonts/noto-sans-cjk-jp`, `scripts/fetch-cjk-font.sh`, `art::load_fonts`), so a Linux machine with no CJK font still draws Japanese; an installed one comes first.
A new character in `ja.msg` outside JIS X 0208: run `scripts/fetch-cjk-font.sh` again (the `bundled_cjk_font_covers_the_catalog` test fails until then).
