---
language:
- bg
license: cc0-1.0
task_categories:
- text-generation
tags:
- bulgarian
- historical-text
- literature
- biography
- agriculture
pretty_name: "Apostles of Bulgarian Agriculture / Апостоли на българското земедѣлие / Апостоли на българското земеделие"
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: train
    path: chapters.jsonl
---

# Апостоли на българското земедѣлие. Часть първа / Apostles of Bulgarian Agriculture, Part One

**Author / Автор:** Velizari M. Pavlov / Велизари М. Павловъ  
**Original Publication Year / Година на издаване:** 1939  
**Place of Publication / Място на издаване:** Sofia / София  
**Language / Език:** Bulgarian / Български (`bg`)  
**Orthography / Правопис:** Pre-1945 Bulgarian orthography / Български правопис отпреди реформата от 1945 г.  
**License / Лиценз:** [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) for original dataset contributions only / само за оригиналния принос на съставителите на набора от данни
# apostles-of-the-bulgarian-agriculture_1939
apostles of the bulgarian agriculture, sofia 1939 
book, 
original name: апостоли на българското земеделие, 
автор: Велизари М. Павлов,   
[https://archive.org/details/apostles-of-the-bulgarian-agriculture_1939/]  
in Parquet format: [https://huggingface.co/datasets/weight-decay-my-patience/apostles-of-the-bulgarian-agriculture-1939] 

---

## Description (English)

In **Apostles of Bulgarian Agriculture, Part One** (Sofia, 1939), agronomist **Velizari M. Pavlov** profiles 128 people who helped shape Bulgarian agriculture. Their biographies trace the development of agricultural schools, research stations and farming practices, from viticulture and fruit growing to livestock breeding and beekeeping. Many entries open with a quotation from the subject’s letters, lectures or speeches.

The UTF-8 Markdown transcription preserves the historical spelling of the printed edition, including **Ѣ, ѣ, Ѫ, ѫ** and word-final **ъ**. It supports reading and research on historical Bulgarian, including natural language processing (NLP) and language modeling. OCR errors may remain. Check names, dates and quotations against the scan before citing them.

### Dataset Structure

* [`abz_1939.md`](abz_1939.md): The reading edition. Each biography has a `##` heading taken from the printed index on pages 191–192. The heading precedes the opening quotation, where present. Some names differ between the index and the article; the transcription retains both forms.
* [`chapters.jsonl`](chapters.jsonl): 128 UTF-8 JSON records in index order, one biography per line. The `train` split contains only the biographies, not the prefaces or index. The export removes PDF markers, page numbers and Markdown formatting while retaining quotations and internal section titles.

### Data Fields (`chapters.jsonl`)

* `book` (`string`): Bulgarian title, including the part number.
* `author` (`string`): Author of the book, `Велизари М. Павловъ`.
* `year` (`int`): Original publication year, `1939`.
* `chapter` (`string`): Person’s name as listed in the index, without the Markdown `##` prefix.
* `text` (`string`): Full UTF-8 text of the biography, including any opening quotation and its attribution.

### Copyright & Public Domain Status

Under Article 27 of Bulgaria’s Copyright and Neighbouring Rights Act (ЗАПСП), copyright generally lasts for the author’s lifetime plus 70 years. **Pavlov’s birth and death years have not been verified.** The publication year alone does not establish that the book is in the public domain.

The [CC0 1.0 dedication](https://creativecommons.org/publicdomain/zero/1.0/) covers only rights the dataset contributors hold in their own contributions, such as metadata and editorial additions. It does not clear rights in the underlying book. Verify those rights before redistributing the text or using it for model training.

---

## Описание (Български)

В **„Апостоли на българското земедѣлие. Часть първа“** (София, 1939 г.) агрономът **Велизари М. Павлов** представя 128 личности с принос към българското земеделие. Чрез биографиите им читателят проследява развитието на земеделските училища, опитните станции и практиките в лозарството, овощарството, животновъдството и пчеларството. Много от очерците започват с цитат от писмо, лекция или реч на представената личност.

Текстът е във формат Markdown с кодировка UTF-8. Запазен е правописът на печатното издание, включително буквите **Ѣ, ѣ, Ѫ, ѫ** и крайното **ъ**. Текстът е подходящ за четене и изследване на българския език отпреди правописната реформа, включително за обработка на естествен език (NLP) и езиково моделиране. Възможни са грешки при оптичното разпознаване на текста (OCR). Преди цитиране сверявайте имената, датите и цитатите със сканираното издание.

### Структура на файловете

* [`abz_1939.md`](abz_1939.md): Версия за четене. Всяка биография има заглавие от второ ниво (`##`), взето от именния указател на стр. 191–192. Когато очеркът започва с цитат, заглавието е поставено преди него. При разлики между имената в указателя и в основния текст са запазени и двата варианта.
* [`chapters.jsonl`](chapters.jsonl): 128 записа във формат JSON с кодировка UTF-8, по една биография на ред в последователността на указателя. Наборът `train` съдържа само биографиите, без предговорите и указателя. Премахнати са маркерите за PDF страниците, номерата на страниците и форматирането в Markdown. Запазени са цитатите и заглавията на вътрешните раздели.

### Полета в данните (`chapters.jsonl`)

* `book` (`string`): Заглавие на книгата на български език, включително номерът на частта.
* `author` (`string`): Автор на книгата — `Велизари М. Павловъ`.
* `year` (`int`): Година на оригиналното издание — `1939`.
* `chapter` (`string`): Име на представената личност според указателя, без знаците `##`.
* `text` (`string`): Пълен текст на биографията в UTF-8, включително встъпителния цитат и източника му, ако са посочени.

### Авторски права и статут на обществено достояние

Съгласно чл. 27 от Закона за авторското право и сродните му права (ЗАПСП) авторското право по правило се закриля през живота на автора и 70 години след смъртта му. **Годините на раждане и смърт на Велизари М. Павлов не са потвърдени.** Само по годината на издаване не може да се установи дали книгата е обществено достояние.

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) се отнася само до правата на съставителите върху собствения им принос към набора от данни, например метаданните и редакторските допълнения. Това не урежда правата върху самата книга. Преди разпространение на текста или използването му за обучение на езикови модели проверете статута на тези права.




