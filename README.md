<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/about/logo-dark.svg">
    <img src="docs/about/logo.svg" height="84" alt="KW-OS">
  </picture>
</p>
<!-- /logo -->

# KW-OS

A directory of projects that developers in Kuwait have published on GitHub. It lists 253 projects by 167 people, sorted by field, with their language and star count. You can search it, filter it and open each project where its code is.

Open it at [siteq8.github.io/KW-OS](https://siteq8.github.io/KW-OS/).

![The directory, with its fields at the side and the projects beside them](docs/about/shot-en.webp)

## How the list was made

1. GitHub's search for accounts with `location:Kuwait` and five repositories or more gave 507 accounts.
2. The top repositories of each were read, 1,576 in all, with those that carry the `kuwait` topic or name Kuwait in their description.
3. Forks, empty repositories and duplicates were taken out.
4. A script gave each project a field from its language, words and topics, and the ones it misplaced were moved by hand.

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
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="docs/about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

KW-OS is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). When an edition is prepared, the local examples in the chapter on people come from here, because a reader can open each project and read its code. It adds:

- The payment and shop code that developers here write, good material for exercises in code review (chapter 9, Application Security and Open Banking)
- Local projects whose code a student can read before publishing a first one (chapter 21, People, Culture and Workforce)
- How the projects divide by field and language, which shows the skills in the country and the gaps (chapter 21, People, Culture and Workforce)

The [About page](https://siteq8.github.io/KW-OS/about/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="docs/about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

دليل للمشاريع التي نشر مطورون في الكويت شيفرتها على GitHub، لمن يريد أن يتعلم منها أو يعرف ما يعمل عليه كل مطور.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

عند إعداد كل طبعة تؤخذ الأمثلة المحلية في فصل المسيرة المهنية من هنا، لأن القارئ يستطيع أن يفتح كل مشروع منها ويقرأ شيفرته.

- شيفرة الدفع والمتاجر التي يكتبها المطورون هنا، وهي مادة جيدة لتمارين مراجعة الشيفرة (الفصل 9، أمن التطبيقات والتطوير الآمن)
- مشاريع محلية يقرأ الطالب شيفرتها قبل أن ينشر مشروعه الأول (الفصل 19، المسيرة المهنية في أمن المعلومات)
- توزيع المشاريع على المجالات واللغات، ومنه تظهر المهارات الموجودة في البلد وما ينقصها (الفصل 19، المسيرة المهنية في أمن المعلومات)

في [صفحة عن الأداة](https://siteq8.github.io/KW-OS/about/ar/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT for the directory. Each project carries its own licence.
