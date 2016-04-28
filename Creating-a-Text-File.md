1. Create new, empty text file according to any given naming convention (same 
 name as the file you’re intending to uploading with the .txt extension
 highly recommended)

2. Add header information according to decided upon standard (with new line
 after for convention/readability)

3. Construct Body
 1. Add comments
    * Begin the line with two forward slashes (`//`):If you have comments about 
    the item (something out of the ordinary, date changes, explained 
    typos/corrections, etc),
    * Type out comment. Whatever follows these characters will be added to the 
      `dc.description.note` field.
    * Each separate line will be added as a distinct comment
 2. Add Contributors [a]
    * Mark the beginning of the contributors section by adding `-CONTRIBUTORS-`. 
      The parser will be looking for the `-` character, and for ‘contribut’ or 
      `collaborator` in the text following it.
    * Set the type of contributor by writing out the job title in all caps 
      (e.g. “EXECUTIVE EDITOR”, “ILLUSTRATORS”). Don’t worry about pluralization.
    * Enter (or copy/paste) the full name (in the form: “firstName middleNames 
      lastName”) of all the associated 
 3. Add Articles [b]
    * Mark the beginning of the articles section by adding `-ARTICLES-`. The 
      parser will find the `-` character, read it as changing the adding mode,
      and look for the text 'article' to change the mode.
    * Enter the full title name for each title, one title per line.

4. Quality check
 1. Check for any unexpected characters introduced by the the OCR [c,d]
 2. Check for common typos or naming errors [e]
 3. Check header and body against standard.

------
[a]
Well-formed Contributors segment
``` 
-CONTRIBUTORS-
NEWS EDITOR
Edward R. Murrow
NEWS WRITERS
James Agee
Christiane Amanpour
```

[b]
Well-formed Articles segment
```
-ARTICLES-
Article 1 Name
This is the Second Article
The Third Article is One Which has a Very Long Title: And a Subtitle to Boot
```

[c] 
Unexpected Characters (OCR Errors)
```
-CONTRIBUTORS-
P3RF0RME~R
Marlc Wahtborg
```

[d]
Common OCR Errors 

| | |  
|:--------|:---------|
|rn,m | m,rn | 
|lc | k |
| c,e,o | c,e,o |
| l,1,I | l,1,I |
| B,R | B, R | 
| O | 0 | 
| ... | ... |


[e]
Spelling Mistakes/Typos
```
-CONTRIBUTORS-
PERFORMER
Marc Wallbergg
```