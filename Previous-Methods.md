## Introduction ##

Uploading digitized items from a given collection into the Digital Archive according to 
the protocol that existed prior to this, required adding each item individually using 
the web interface. This could be done with or without the help of an editable template.

### Manual Entry ###

#### Process ####

1. Log into the Digital Archive
2. Select the collection you would like to add to
3. Click “submit a new item from the collection”
4. Follow prompts, inputting, selecting and adding appropriate information
5. Select and upload file.
6. Review, add License, and Submit

#### Benefits ####

#####Form Suggestions#####
After typing the same string in a given field a number of times, the browser 
starts to remember what you wrote, so there is a crude sort of error-checking 
that allows you to notice and avoid any names which are spelled incorrectly 
between each successive item in the collection. Additionally, it helps prevent 
you from introducing any new typing errors.

#####Simplicity#####
The prompts and progress are very simple and require little to no knowledge of 
the underlying metadata schema of dublin core or of the template underneath. 
Adding items to the collection, then, requires very little training (ideal for 
intermittent student or otherwise low-wage workers).

#####Direct Addition#####
There is a steady and consistent flow from entering metadata about an item to 
adding it to the archive for everyone to see. This makes for measurable and 
consistent progress which can be easily tracked and monitored (again ideal 
for low-wage workers). 


####Drawbacks####

#####Imprecise or Incorrect#####
The first easily perceptible problem you find when you go through this method 
is the limit placed on the specificity of the metadata you can select. For 
the _project in question_ (a weekly college magazine), this meant that 
writers, editors, photographers, illustrators, etc. were all to be grouped 
and added equally as "authors" (`dc.contributor.author`) in the dublin core 
standard. Additionally, the volume and number information 
(`dc.relation.ispartofseries`) logged under `dc.description`.

#####Obscured and Uncontrolled#####
Relating with the first, the web interface leaves you with very little idea at 
first glance what the information entered into each field is eventually 
catalogued as in relation to the dublin core standard qualifier set. The 
listed Title field in our item submission form wrote to `dc.title.alternative`, 
and there was only one ‘Description’ field which went to the generic `dc.description`. 

#####Redundant#####
The next problem you encounter after you've done more than three of these is the 
amount of duplicate information you have to input doing these for hours on end. 
Each item required you to rewrite 5-15 contributor names, the publisher, the title, 
the type, the description string, and the copyright information each time. 

#####Direct Addition#####
Though also a benefit, directly adding an item after just finishing up the first 
pass requires constant authentication, a steady stream of small, new changes to 
the database, and without review and relation between articles around the same time, 
possibly misses out on cross-referencing. It also makes editing past entries or 
mistakes en masse very, very difficult (submissions page has poor usability).


### Using a Template ###
Advanced use of the software affords the worker with the ability to set predefined, 
shared values which will pre-populate the aforementioned fields upon the creation 
of each new submission to the collection. The use of the template helped to fix 
many of the issues (especially the redundancy), but also introduced some of its own.

#### Process ####
1. Go to `Context > Edit Collection` on the right sidebar
2. Go to `Item Template > Edit/Create Template`
3. Select desired dublin core metadata qualifier, write in value, click “Add new metadata”
4. Add in shared contributors, publisher, alternative title, etc.
5. Click `Update` to save and return

#### Benefits ####

##### Decrease Duplication and Typing#####
Decreases the amount you need to remember to add and removes a few extra steps 
while maintaining consistency across items in the collection.

#####Increased Metadata Specificity#####
Dropdown at the top allows you to select exactly what qualifier is applied to the metadata
 value you’re trying to enter.

#### Drawbacks ####

##### Introduce Adding Irrelevant Data #####
Add the additional step of making sure to remove those entries that added by the template
that don’t actually appear in the item you’re cataloging. It is additionally hard to 
tell at times what will be shared between the entire collection and what is unique to a 
smaller set of issues.

##### Additional Overhead #####
Gives you another thing to check and update occasionally between issues within collections.