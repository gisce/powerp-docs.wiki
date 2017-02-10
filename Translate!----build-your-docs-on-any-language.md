# The Markdown-I18n Extension

By default, mkdocs has no translation engine.

We added the [Markdown-I18n](https://github.com/gisce/markdown-i18n) as a translation engine. Running the docs with this extension enabled in the configuration file (_mkdocs.yml_), the "_locales/messages.pot_ " file will be generated/updated. And if there is one, the specified language in the extension load will charge the translations in the "_locales/language/LC_MESSAGES/messages.po_".

You can load this extension with this sample code:

```yml
markdown_extensions:
  - markdown_i18n:
      i18n_lang:  es_ES
      i18n_dir:   locales
```

This will specify:

- The language as "_es_ES_"
- The default directory as "_locales/_ "

# Steps to translate

We are using the sample code of the last section as the configuration file.

The default language doesn't need to be specified.

Running _build_ or _serve_ using the configuration file with the extension will generate/update the _locales/messages.pot_, that has all the translatable strings.

You may use "_msgmerge -U locales/messages.pot locales/es_ES/LC_MESSAGES/messages.po_" to update the translated strings file.

Then edit the pofile (_locales/es_ES/LC_MESSAGES/messages.po_) using any editor. The Edit date must be updated.

It's recommended to use _poedit_ as it's user-friendly

When you are done translating, build again using the configuration file with the extension and it'll load the translated strings.

# The translate.sh

We've done a script to make it easier to translate. As you should see if you open it, it does the steps  of the section above.

It also deletes the old pot file to avoid cache problems, and runs the test after editing the pofile.