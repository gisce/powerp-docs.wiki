By default, mkdocs has no translation engine.

We added the [Markdown-I18n](https://github.com/gisce/markdown-i18n) as a translation engine. Running the docs with this extension enabled in the configuration file (_mkdocs.yml_), the "_locales/messages.pot_ " file will be generated/updated. And if there is one, the specified language in the extension load will charge the translations in the "_locales/language/LC_MESSAGES/messages.po_".

You can load this extension with this sample code:
