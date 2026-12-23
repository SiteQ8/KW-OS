# <img src="docs/about/mark.svg" width="36" height="36" alt="" align="center"> KW-OS

<!-- film -->
![Ten seconds of KW-OS: a reader types weather and two weather apps are left of 234 projects, one in Dart and one in Swift, then picks Swift from the list of languages and sees the ten projects written in it](docs/about/flow.gif)

What developers in Kuwait publish on GitHub.

**[Open it](https://siteq8.github.io/KW-OS/)** | [How it works](https://siteq8.github.io/KW-OS/about/) | [بالعربية](#بالعربية)
<!-- /film -->

A directory of projects that developers in Kuwait have published on GitHub. It lists 234 projects by 159 people, sorted by field, with their language and star count. You can search it, filter it and open each project where its code is.

## How the list was made

1. GitHub's search for accounts with `location:Kuwait` and five repositories or more gave 507 accounts.
2. The top repositories of each were read, 1,576 in all, with those that carry the `kuwait` topic or name Kuwait in their description.
3. Forks, empty repositories and duplicates were taken out.
4. A script gave each project a field from its language, words and topics, and the ones it misplaced were moved by hand.
5. Adverts, profile pages without code and tools made to hide or run malware were taken out by hand.

A workflow refreshes the star counts every Sunday. The list itself changes only by hand, so a new project appears when someone sends it.

The location is what people wrote in their own profile. The list says that a developer is in Kuwait, and nothing about nationality.

## Send a project

Open an issue with the [project form](https://github.com/SiteQ8/KW-OS/issues/new?template=new-project.md). Give the address of the repository, one sentence about it and its field. Use the same form to correct an entry or to ask for yours to be taken out.

## The files

| File | What it holds |
| --- | --- |
| `docs/index.html` | The page, with its style and script |
| `docs/projects.js` | The projects and the names of the fields |

The page needs no build. Serve `docs/` with any web server, or open `docs/index.html` from a local copy.

The workflow reads `projects.js` and writes it again, so keep its shape: the comment lines, then `CAT_LABELS`, then `PROJECTS` as one JSON array.

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The local examples in the chapter on people, culture and workforce of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), come from this list, because a reader can open each of them and read its code.

KW-OS is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
ما ينشره المطورون في الكويت على GitHub.

**[افتحها](https://siteq8.github.io/KW-OS/)** | [شرحها](https://siteq8.github.io/KW-OS/about/ar/)
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

الأمثلة المحلية في فصل المسيرة المهنية من كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) تأتي من هذه القائمة، لأن القارئ يستطيع أن يفتح كل مشروع منها ويقرأ شيفرته.

&rlm;KW-OS من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT for the directory. Each project carries its own licence.
