This guide describes how to use this template. But before you create new language pack, make sure that there are no existing and maintained language packs for your language - there is no point in creating multiple concurrent language pack for the same language, it is better to focus on creating one complete language pack.

This guide will assume that you will use [Weblate](https://github.com/rob006-software/flarum-translations) for translation. While you can use this template without Weblate, this guide will not cover this use case.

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

On GitHub you can upload files using "Add file" -> "Upload files" option.

[![](https://i.rob006.net/345c532a.png)](https://i.rob006.net/345c532a.png)


### 2.3. `locale/config.js`

This file should contain [dayjs](https://github.com/iamkun/dayjs) translations. Fortunately dayjs is already translated for most of languages. If you can find your language [here](https://github.com/iamkun/dayjs/tree/dev/src/locale), you can use these translations in your language pack. In order to do this, you should:

1. Go to `locale/config.js` and replace all occurrences of `xx` by ISO code of your language.
2. Read TODO comment and replace it by content of file linked in comment. Make sure you use correct language code - for some languages dayjs may use different convention (for example `en-us` instead of `en_US`). 

As a result file should look similar to [this](https://github.com/rob006-software/flarum-lang-polish/blob/v0.4.9/locale/config.js).


### 2.4. `composer.json`

`composer.json` is a [JSON](https://en.wikipedia.org/wiki/JSON) file containing your Composer package meta data. You need to follow JSON format rules while editing this file, since JSON does not forgive any minor mistakes (like trailing comma) and [Packagist](https://packagist.org/) will reject any package with invalid JSON. You may use [this tool](https://jsonformatter.curiousconcept.com/) to validate and automatically fix some minor mistakes.

Fields you should edit:

1. `name` - this is full name of your package. It contains vendor name and project name separated by `/` - this name will be used while installing or updating your extension. You need to replace `xxish` by lowercased textual name of your language, and `yourname` by  your vendor name.  The name must be lowercased and consist of words separated by `-`, `.` or `_`. While it is not necessary, it is good to keep your vendor name in sync with your GitHub username. It also needs to be unique - Packagist will not allow you to publish package with vendor name, that is already used by someone else - you may want to use [search](https://packagist.org/) to ensure that name you pick is available.
2. `description` - replace `Xxish` with textual name of your language.
3. `homepage` - replace it with link to your GitHub repository. 
4. `authors` - replace available fields with information about you. You can remove `email` and `homepage` sections if you don't want to share these information, but remember to remove trailing comma from last element in this array. You may also link to your GitHub profile as `homepage`.
5. `support` - adjust URLs to link to your GitHub repository.
6. `extra` - replace `Xxish` by textual name of your language, and `xx` with language code. You can also fill `flagrow.discuss` with link to discussion about your language pack on [official forum](https://discuss.flarum.org/) (you can fill that field later - you need to publish package first before you will be able to announce it on forum).


### 2.5. `README.md`

This file should contain basic information about package and how to install/update it. In order to adjust this file:

1. Remove everything above `---------` line (including line itself).
2. Replace all occurrences of `Xxish` with capitalized textual name of your language (like `Polish` or `English`).
3. Replace all occurrences of `yourname/flarum-lang-xxish` with your package name (`name` field from `composer.json`).
4. Replace all remaining occurrences of `xx` with your language code.

It may be also a good idea to translate this to your language.


## 3. Publishing package on Packagist

In order to make your package visible by Composer, you need to publish it on [Packagist](https://packagist.org/). You can submit new package [here](https://packagist.org/packages/submit) (you may need to log in using using GitHub), just paste URL to GitHub repository with your language pack and press "Check" button. If detected name of package is correct, you can submit it using "Submit" button.


[![](https://i.rob006.net/78ff64ff.png)](https://i.rob006.net/78ff64ff.png)

That's it, your package should be recognized by Composer, but you still need to make some translations and tag stable release in order to make is usable.


## 4. Translation

The most convenient way of translating Flarum is to use [Weblate](https://weblate.rob006.net/projects/flarum/). Follow [these instructions](https://github.com/rob006-software/flarum-translations/wiki/How-to-start) in order to integrate your language pack with Weblate. After this bot will automatically commit translations to your repository. It will also update list of translated extensions in `README.md`.

> Hint: `validation` component contains translations for Laravel validation. You can use translations from [Laravel Lang repository](https://github.com/Laravel-Lang/lang/tree/8.1.3/src) to simplify translation of these messages.


## 5. Release

By default Composer only installs stable releases of packages. After you made some translations (you don't need to translate everything - even partial translation is better than nothing) you can create such release on GitHub in "Releases" section.

[![](https://i.rob006.net/1cd19459.png)](https://i.rob006.net/1cd19459.png)

Only one field is required in form for creating new release: "Tag version". It is a good practice to follow [semver](https://semver.org/) rule while naming your releases. If you're not sure how to start, you can name your first release as `v0.1.0` and increase last number for each next release (as `v0.1.1`, `v0.1.2`, ... `v0.1.42`, ... `v0.1.123`, etc). You may also fill description field and describe changes made in this release. After you press "Publish release", new release is created and Packagist should detect it short after that. 

[![](https://i.rob006.net/0ff2047a.png)](https://i.rob006.net/0ff2047a.png)

Now your language pack is ready to use - `composer require` command described in README of your package should install your extension. Just remember to tag new release after you made some changes in translations - by default Composer installs only releases, so your changes may be ignored until you create new release with them.

