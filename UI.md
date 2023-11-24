## Comparison of Translation Platform UI (2023)

***Transifex*** and ***Crowdin*** can display all strings and translation history, comments, etc. in 1 page via Ajax. In particular, Crowdin can display the list of strings, history, comments, and candidates within a single page. On the other hand, ***Weblate*** requires one window to be open to view the comments associated with a single string. So, Huge number of windows open to To view history and others' comments in Weblate. So, Weblate may not be suitable for team translation, There may be no essential improvement, Because the Weblate's web editor needs to be radically redesigned.

Weblate can display all translation rates at 1 page. Excellent. Not so with Transifex and Crowdin, which requires many steps to detect additional translation strings. However, They could be improved in the future, Because these are feature requests are already made.

In general, it would be convenient if your language is displayed first. I'm Japanese.

* Related: [Translation Platform Comparison for Open Source softwares](https://github.com/maboroshin/translation/blob/master/TranslationPlatform.md)

## Transifex Editor

[Editor](https://app.transifex.com/transmissionbt/): All information can be aggregated on 1 page, List, Filter, Sort, Input field. However, The following must be clicked to switch : History, Suggestions, Comments, Context. The presence or absence is clearly indicated by a numeric badge. Context includes: variable name, file name. 

![image](https://github.com/maboroshin/translation/assets/41102508/e20c2603-39f8-4902-9d16-70df3a10265a)

## Crowdin Editor

[Editor](https://crowdin.com/project/crowdintest/fr): All information is aggregated. List, Filter, Sort, History, machine translation, Comments, Context, Used in other languages. Context includes: variable name only. If there are many participants, we can vote plus or minus. Crowdsourced voting systems are excellent. However, Since the list is a page system, If there are a large number of items, it will take time to return to the previous item. 50 items per page. Perhaps more strings per page would be good.

![image](https://github.com/maboroshin/translation/assets/41102508/2d2d4fc8-9c10-4486-a7b3-e9882324b052)

## Weblate Editor

Changes are easily recognizable, highlighted in red and green in Weblate.

[Editor](https://hosted.weblate.org/translate/weblate/glossary/en/?checksum=87224c7ac48037a0): **Single mode** : Translation mode for one string at a time. Context includes: variable name, file name, 

One item at a time, no other platform or editor has this. Very inefficient. It is unlikely that a skilled translation contributor would use it. This mode is difficult to use if you want to unify terminology. You can't easily go back 10 units. There are many margins and information is not aggregated. There is 2-3 times more space than Crowdin to display one history.

![image](https://github.com/maboroshin/translation/assets/41102508/f9209469-4238-451c-b392-643207b6dc34)

Editor: **List mode** (Zen mode) : There is only variable names. Skilled translation contributors will primarily use this mode. Because even when editing a file with a text editor, it is in list mode. However, I don't know if suggestions or comments exist. If you want additional information, you will need to open more windows. Looking at comments and history is an enormous amount of work. So, more users will miss the comments. Not suited for collaborative work.

This list gives relative URLs when opening each string. e.g. 3rd untranslated string. So when opening many windows, if this 3rd string is translated, zen mode windows will refer to a different string. [I filed a bug report](https://github.com/WeblateOrg/weblate/issues/8882). But they just added a button to copy the absolute URL. So now I need to do the following for each string. (1) Copy URL. (2) Open a new window. (3) Copy to address.

![image](https://github.com/maboroshin/translation/assets/41102508/3c9f47b1-65e3-4147-803f-a3be31ba334a)

## Transifex Project list

[Project search](https://explore.transifex.com/) targets include descriptions. 

Project list: To see the progress (translation percentage), you need to open each part of the project. There is no list of projects in which I participate. It takes a huge number of clicks just to find a project to join. It's crazy.

The list I joined is on the mini-menu.

![image](https://github.com/maboroshin/translation/assets/41102508/0d5ea185-7e67-49ed-ab80-19c164177156)

Top page of non-participating projects.

![image](https://github.com/maboroshin/translation/assets/41102508/85906c0d-1372-4dff-a886-e4055eb258c9)

Project list next page: Because they are listed in percentage order, it is difficult to find them if they are low. The Joined Project Top is similar to this, But there are untranslated numbers.

![image](https://github.com/maboroshin/translation/assets/41102508/99729822-a502-4813-bb2b-a44ebb4e8f97)

I have created a forum to improve these and am awaiting a completion report from the Transifex team in 2023.
* [User’s dashboard : List of translation rates for projects](https://community.transifex.com/t/users-dashboard-list-of-translation-rates-for-projects/3710)
* [Project dashboard prioritizes languages of interest](https://community.transifex.com/t/project-dashboard-prioritizes-languages-of-interest/3555)

## Crowdin Project list

[Project search](https://crowdin.com/projects#showcases) targets include descriptions.

[Project list](https://crowdin.com/profile): Crowdin will notify you of the addition of new strings. But I only know the update time in the list. This update time doesn't mean adding a new string.

![image](https://github.com/maboroshin/translation/assets/41102508/63f34d40-6806-48c0-aedc-52171e64b34a)

Project list next page: Your language will be displayed at first.

![image](https://github.com/maboroshin/translation/assets/41102508/f822bd51-3e76-40a1-82b0-587bae2cde55)

There is a feature request for this list issue in 2021, And not yet completed in late 2023.

* [Translation indicator into preferred language](https://portal.productboard.com/qzmwn63we6angchg59zdisxw/c/264-translation-indicator-into-preferred-language) (2021, Crowdin: feature requests )

## Weblate Project list

[Project search](https://hosted.weblate.org/) targets is only project name.

Progress is very clear. You can recognize more before you click. One click from this list opens the untranslated string.

![image](https://github.com/maboroshin/translation/assets/41102508/464c69df-0571-41cb-92ee-8746c711e418)

----

## Wordpress.org Editor

Wordpress.org is for blog software and its plugins, so it differs slightly from the above. However, there are characteristics that I would like to explain.

[Editor](https://translate.wordpress.org/projects/wp-plugins/just-test-email/dev/zul/default/): Translation memory shows changes in red and green. This displays differences from similar source texts. Include changes from the previous original text.

The list, history, translation memory, Comment, and Context (References) are aggregated on 1 page. Context is excellent, and the actual code can be showed by clicking on the file name. However, There are only 15 items per page and it takes time to navigate. I open about 20 pages at a time to address the listing issue. There is no string search function. An external editor is required for searching. Must work with an external editor. My extension to partially assist with this is to put sequential numbers within the site. [Wordpress.orgTranslationCount.js](https://github.com/maboroshin/translation/blob/master/Wordpress.orgTranslationCount.js)

![image](https://github.com/maboroshin/translation/assets/41102508/ad0c6e8f-ec8b-4db4-af5f-86fdc9d0735b)

## Wordpress.org Project list

[Project search](https://wordpress.org/plugins/) targets include descriptions. You will not know if it is eligible for translation until you open the page several times.

https://translate.wordpress.org/locale/ja/default/stats/plugins/ :

![image](https://github.com/maboroshin/translation/assets/41102508/e41bc692-fa9d-4d26-a8d8-1c1f232d684d)

