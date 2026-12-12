# GDMacros translations

[Website](Website/default.json) and [Mod](Mod/default.json) each have an English source template. The keys are the original English text. Empty values mark strings that still need a translation. Use the English key as the fallback when a value is blank.

## Add or update a language

1. Open the language file in `Website/` or `Mod/`. For a new translation, copy that folder's `default.json` to a file named after the language tag, such as `nl.json` for Dutch or `pt-BR.json` for Brazilian Portuguese.
2. Translate the values and preserve the English keys. Leave entries blank until they are ready. Keep placeholders such as `{levelName}` and `{}`, inline tags such as `<link>` and `</link>`, and line breaks that carry meaning.
3. If the language is new to the repository, add its tag, English name, and native name to [languages.json](languages.json). Open a pull request with your changes.

Each folder's `categories.json` maps category IDs to a label and a list of English keys. A key can appear in more than one category when the same message is used in several places.
