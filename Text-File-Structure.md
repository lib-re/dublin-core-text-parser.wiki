The text file format I’ve decided upon is broken up into a header and a body. 
Those elements in the header (enumerated in `options.txt`) are more rigidly 
specified and statically determined by line number. Those in the body are more 
programmatically determined as they are parsed, according to the starting character
and capitalization of each line.

##Header##

####Ex) Header Structure####
| Line# | Config.txt key | Sample item.txt value (content) |
|:-------|:--------|:--------------------------------------|
| 1 | TITLE  | The Title of the Item |
| 2 | SERIES | Volume 123, Number 04 | 
| 3 | DATE_ISSUED | 1990-10-23 | 
| 4 | TITLE_ALTERNATIVE | The Subtitle of the item |
| 5 | FILENAME | Filename_of_given_type.pdf | 


##Body##

#### Parsing Triggers Key ####
| Match | Name | Description | Effect |
|:-----------|:---------|:-------------------------------|:--------------------|
| // | Comment/Note | Note by worker about item's accuracy | (optionally) add note to `dc.description` | 
| -  | Element Mode | Change element type by what is found in inner text | switch which element is being added (contributor to article) |
| [A-Z\s]+ | All Caps | Refine qualifier by the ALL CAPS text | switch qualifiers within elements (author to illustrator) | 


## Config ##

| Option | DublinCore Metadata field | 
|:------------------|:-----------------------|
| DATE_ISSUED | `dc.date.issued` |
| DESCRIPTION | `dc.description` | 
| FILENAME | [internal filename for upload] |
| FORMAT | `dc.format` | 
| IDENTIFIER | `dc.identifier` |
| LANGUAGE | `dc.language.iso`| 
| LICENSE | [internal (?)] | 
| NOTE | `dc.description.note` | 
| PUBLISHER | `dc.publisher` | 
| SERIES | `dc.description.tableofcontents` |
| SUBJECT | `dc.subject` |
| TITLE | `dc.title` | 
| TITLE_ALT | `dc.title.alternative` | 
| TYPE | `dc.type` |

## Shared ##

#### Example Shared.csv ####
```
TITLE,Title of the Item
PUBLISHER,The Publisher's Name and perhaps address
TYPE,Magazine
DESCRIPTION,A basic description that applies to each item in the collection, and is added to each.
```