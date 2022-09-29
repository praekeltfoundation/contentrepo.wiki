# Contentrepo ContentPages View

The ContentPages  view is a spreadsheet view that shows a spreadsheet view of the `ContentPage` objects in the Contentrepo. This gives the user a good overview of all the content currently available on the Contentrepo  
The view has the headings `Title`, `Web Body`, `Subtitle`, `Whatsapp Body`, `Messenger Body`, `Quick Replies`, `Triggers` `Tags`, `Related pages`, `Parent`  
This view is managed in `home/wagtail_hooks.py` under the class `ContentPageAdmin`, which is a `ModelAdmin` with methods to convert the object's attributes to string.  
The content sheet in this view can also be exported to either `XLSX` or `CSV` format.  
The export logic resides in the `home/utils.py` and is further discussed in [Export ContentPage](#export-contentpage).
The custom spreadsheet export logic is implemented by adding a `CustomIndexView` this index view then makes use of the `SpreadsheetExportMixin` that is custom written for the content sheets  
