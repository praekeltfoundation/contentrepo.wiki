<style type="text/css">
    .td {
    border-right: 1px solid black;
    }
    table th {
   text-align:center;
   padding:5px;
  }
</style>

# Importing and Exporting Content

## Import content

Content can be imported in XLSX or CSV format. The importer has the option to purge all content, this will delete all `ContentPage` and `ContentPageIndex` objects from the database and replace them with the rows of the content sheet that is uploaded.

The XLSX format is exported with a side panel, this side panel is dynamically generated in the import and is removed dynamically. This is done by looking for the column in which the "messages" column header is located. The XLSX is exported with two rows of headers, the "messages" header will be located in the 2nd row. If there is no side panel, the import will not attempt to remove any columns.

<table>
    <thead>
        <tr>
            <th></th>
            <th colspan="3">Structure</th><th class=td></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th>
        </tr>
        <tr>
            <th></th>
            <th>1</th>
            <th>2</th>
            <th>3</th>
            <th class=td>Message</th>
            <th>parent</th>
            <th>web_title</th>
            <th>web_subtitle</th>
            <th>web_body</th>
            <th>whatsapp_title</th>
            <th>whatsapp_body</th>
            <th>messenger_title</th>
            <th>messenger_body</th>
            <th>viber_title</th>
            <th>viber_body</th>
            <th>translation_tag</th>
            <th>tags</th>
            <th>quick_replies</th>
            <th>triggers</th>
            <th>locale</th>
            <th>next_prompt</th>
            <th>image_link</th>
            <th>doc_link</th>
            <th>media_link</th>
            <th>related_pages</th>
        </tr>
    </thead>
</table>

The CSV format has no side panel and only has one header row.

```csv
parent,web_title,web_subtitle,web_body,whatsapp_title,whatsapp_body,messenger_title,messenger_body,viber_title,viber_body,translation_tag,tags,quick_replies,triggers,locale,next_prompt,image_link,doc_link,media_link,related_pages
```

The importer iterates over each row of the sheet. If the row does not have a `parent`, `web_body`, `whatsapp_body` and `messenger_body`, the page created will be a `ContentPageIndex`, and it will be added under the `HomePage` with the same locale.

If there is no `web_title` field in the row, the row will be skipped and not considered.

If the row has content and is not one of the two above cases, the row is cleaned by stringifying the content and striping any trailing white spaces.
The messages are then extracted and added to the `ContentPage` object along with their images, documents and media.
The contentpage then gets allocated tags, quick replies, triggers, the parent page
and we set the `translation_key` to match the `translation_tag`.

## Export ContentPage

As the content pages need to be exported with extra information in a side panel, a custom `SpreadsheetExportMixin` is written to manage the exporting logic.
The export functions for both `XLSX` and `CSV` are created by traversing the page tree from the home page, for each locale, using a depth first search algorithm to add the children pages below parent pages, adding to the side panel and keeping a nested structure to make it easier for visual inspection.  
The side panel of the `XLSX` sheet will allow someone reading the content sheet to easily understand the structure of the pages and what content is nested where. An example of a side panel can be seen below,

<table>
    <thead>
        <tr>
            <th></th>
            <th colspan="3" stle="text-align:center">Structure</th><th class=td></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th>
        </tr>
        <tr>
            <th></th>
            <th>1</th>
            <th>2</th>
            <th>3</th>
            <th class=td>Message</th>
            <th >parent</th>
            <th>web_title</th>
            <th>web_subtitle</th>
            <th>web_body</th>
            <th>whatsapp_title</th>
            <th>whatsapp_body</th>
            <th>messenger_title</th>
            <th>messenger_body</th>
            <th>viber_title</th>
            <th>viber_body</th>
            <th>translation_tag</th>
            <th>tags</th>
            <th>quick_replies</th>
            <th>triggers</th>
            <th>locale</th>
            <th>next_prompt</th>
            <th>image_link</th>
            <th>doc_link</th>
            <th>media_link</th>
            <th>related_pages</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td></td>
            <td>Menu 1</td>
            <td></td>
            <td></td>
            <td class=td>0</td>
            <td></td>
            <td>main menu</td>
            <td></td>
            <td></td>
            <td>main menu</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>f1ad5cfe</td>
            <td></td>
            <td></td>
            <td></td>
            <td>English</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td>Sub 1.1</td>
            <td></td>
            <td class=td>1</td>
            <td>main menu</td>
            <td>Animals</td>
            <td></td>
            <td></td>
            <td>Animals</td>
            <td> You can choose from the below articles on pets:<br>1. Dogs 🐶<br>2. Cats 🐱<br>3. Guinea Pigs 🐹 </td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>707c48a4</td>
            <td>animals,pets </td>
            <td>dog, cat, guinea-pig</td>
            <td></td>
            <td>English</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td>Sub 1.1.1</td>
            <td class=td>1</td>
            <td>Animals</td>
            <td>Dogs 🐶</td>
            <td></td>
            <td></td>
            <td>Dogs 🐶</td>
            <td> The dog or domestic dog is a domesticated descendant of the wolf.</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>b4bd2582</td>
            <td>dog</td>
            <td></td>
            <td>dog</td>
            <td>English</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td>Sub 1.1.2</td>
            <td class=td>1</td>
            <td>Animals</td>
            <td>Cats 🐱</td>
            <td></td>
            <td></td>
            <td>Cats 🐱</td>
            <td>The cat is a domestic species of small carnivorous mammal.</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>4f40b090</td>
            <td>cat</td>
            <td></td>
            <td>cat</td>
            <td>English</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td>Sub 1.1.3</td>
            <td class=td>1</td>
            <td>Animals</td>
            <td>Guinea Pigs 🐹</td>
            <td></td>
            <td></td>
            <td>Guinea Pigs 🐹</td>
            <td>The guinea pig or domestic guinea pig, also known as the cavy or domestic cavy, is a species of rodent belonging to the genus Cavia in the family Caviidae.</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>169b337f</td>
            <td>guinea-pig</td>
            <td></td>
            <td>guinea-pig</td>
            <td>English</td>
            <td>Read more ➡</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td class=td>2</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>Guinea pigs are very cute, look at this one</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td>guinea-pig</td>
            <td>English</td>
            <td></td>
            <td>/admin/images/usage/1/</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

For each page in the tree structure, one or more rows is added to the content sheet. This is because multiple messages will be over multiple rows, for example, Sub 1.1.3.

The `ContentSheetRow` class is a Python dataclass that creates a content sheet row from a page object, and adds all the relevant aspects of the page. The pages are either a content page or a content page index.  
Once a row object is created, the row can be returned as a list of strings with the `get_row` method, the rows can then be added to the content sheet.  
Each messaging platform can have multiple messages, the content sheet has a separate row for each new message. The `ContentSheetRow` object constructor adds these sparse rows to the `tuple_of_extra_rows` attribute. When adding the rows to the content sheet, a check is made for these extra rows and they are added to the content sheet directly below the base row.  
When an XLSX sheet is exported, after each row is added to the content sheet  
