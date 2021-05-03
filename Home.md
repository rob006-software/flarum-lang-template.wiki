This guide describes how to use this template. But before you create new language pack, make sure that there are no existing and maintained language packs for your language - there is no point in creating multiple concurrent language pack for the same language, it is better to focus on creating one complete language pack.

## 1. Creating GitHub repository

Language packs are [Composer](https://getcomposer.org/) packages. In order to create such package, you need to create git repository (usually hosted on GitHub). You can do this by clicking "Use this template" button in [this repository](https://github.com/rob006-software/flarum-lang-template).

[![](https://i.rob006.net/f8ea178c.png)](https://i.rob006.net/f8ea178c.png)

As repository name you can use format `flarum-lang-xxish`, where `xxish` is textual name of your language (like "polish" or "english"). Make sure that your repository is public, so other people will be able to use your package.

[![](https://i.rob006.net/5a6a519e.png)](https://i.rob006.net/5a6a519e.png)

Now you have your git repository with basic template files.

## 2. Template adjustments

After creating repository from template, you need to edit some files to adjust template for your extensions. There are some conventions that may help you find string that need to be adjusted:

* `xxish` should be replaced by textual name of your language (like `polish` or `english`). Case matters, so `Xxish` should be replaced by capitalized name of your language (like `Polish` or `English`).
* `xx` should be replaced by [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of your language (like `pl` or `en`). If you want to target specific dialect, you can add an underscore followed by an [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes) country code (for example `en_US` for "English (United States)").
* `your` is usually used in places where you should place information about you, so `Your Name` should be replaced by your actual name, and `your@email.net` by your actual email address.

Cloning repository locally and using some IDE may be the most convenient way of replacing these strings, but if you don't have any advanced editor or don't know how to use git, you may do this directly in GitHub in your browser, by clicking "Edit this file" icon.

[![](https://i.rob006.net/81b1f54b.png)](https://i.rob006.net/81b1f54b.png)

Bellow you can find detailed instruction which files and how should be adjusted.


### 2.1. `LICENSE`

First, replace `Robert Korulczyk <robert@korulczyk.pl>` in `LICENSE` file by your name and email. You can skip email part if you don't want to share your email in this way - your name or nick should be enough.


### 2.2. `icon.svg`

Find square icon in SVG format for your language and save it as `icon.svg` in root of your repository. You should be able to use one of [these flags](https://github.com/joielechong/iso-country-flags-svg-collection/tree/master/svg/country-squared).

On GitHub you can upload files using Add file -> Upload files option.

[![](https://i.rob006.net/345c532a.png)](https://i.rob006.net/345c532a.png)


### 2.3. `locale/config.js`

This file should contain [dayjs](https://github.com/iamkun/dayjs) translations. Fortunately dayjs is already translated for most of languages. If you can find your language [here](https://github.com/iamkun/dayjs/tree/dev/src/locale), you can use these translations in your language pack. In order to do this, you should:

1. Go to `locale/config.js` and replace all occurrences of `xx` by ISO code of your language.
2. Read TODO comment and replace it by content of file linked in comment. Make sure you use correct language code - for some languages dayjs may use different convention (for example `en-us` instead of `en_US`). 

As a result file should look similar to [this](https://github.com/rob006-software/flarum-lang-polish/blob/v0.4.9/locale/config.js).


### 2.4. `composer.json`


### 2.5. `README.md`

