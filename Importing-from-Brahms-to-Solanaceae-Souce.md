Brahms software has been updated to provide the export of taxonomies, locations, people and specimens into a .csv format which can be
imported into Scratchpads. This only provides a mechanism to import into Scratchpads. It does not write back to Brahms so any changes you make on your Scratchpad will not be reflected in Brahms.

## Importing your biological classification/taxonomy

The backbone of a Scratchpad is the biological classification. Follow these steps to import your classification from Brahms.

1. Enable 'Publish online' in Brahms by going to Utilities/My setup and under the 'Active modules' tab ticking Publishing online  
![](https://github.com/NaturalHistoryMuseum/scratchpads2-solanaceaesource/raw/wki-images/brahms-1.png)
2. Select 'Export to Scratchpads' from the Publish Online menu option  
![](https://github.com/NaturalHistoryMuseum/scratchpads2-solanaceaesource/raw/wki-images/brahms-2.png)
3. Select 'Taxa only' from 'Data category to process' and set any restrictions you require. Then click the 'Create
transfer files' button . This will create a comma delimited file (.csv) which can then be imported in to Excel.  
![](https://github.com/NaturalHistoryMuseum/scratchpads2-solanaceaesource/raw/wki-images/brahms-3.png)  
Once you have it in Excel, edit it as needed and save it as a .xls file, You can then import it into your scratchpad using the standard Excel import method.
![](https://github.com/NaturalHistoryMuseum/scratchpads2-solanaceaesource/raw/wki-images/brahms-4.png)
4. You can view a help video on using excel files for importing classifications at
http://help.scratchpads.eu/w/Create_an_excel_file_for_a_biological_classification_import_video
Other help videos are available including one on adding a classification (vocabulary) at http://help.scratchpads.eu/w/Add_a_vocabulary_video
and one on importing your own classification at
http://help.scratchpads.eu/w/Add_a_biological_classification:_Import_your_own_classification_video

## Importing locations, people and specimens
1. Select 'Export to Scratchpads' from the Publish Online menu option as above
2. Select 'Botanical records/specimens/localities' from 'Data category to process' and set any restrictions you
require. Then click the 'Create transfer files' button.  
![](https://github.com/NaturalHistoryMuseum/scratchpads2-solanaceaesource/raw/wki-images/brahms-5.png)

This will create three comma delimited files (.csv) which can then be imported into Excel, one for locations, one for people (collectors) and one for specimens.

 - locations.csv  
Open this in Excel, edit it as needed, making sure that all your countries are an ISO alpha 2 code, and save it as a .xls file, You can
then import it into your scratchpad using the standard Excel import method by going to Import->Nodes Excel file import ->
Location
 - people.csv  
Open this in Excel, edit it as needed, and save it as a .xls file, You can then import it into your scratchpad using the standard Excel
import method by going to Import- Users Excel file import. This will create people without login privileges.
 - specimens.csv  
Open this in Excel, edit it as needed, making sure your headers and columns match the required template, and save it as a .xls file.
   - If you have edited your content type this is particularly important.
   - Make sure your date columns are in the format of YYYY/MM/DD. If your dates don't seem to be importing properly you
may need to convert them in Excel from a date format into a text format using =TEXT($A1,"YYYY/MM/DD") where $A1 is
the column/row containing the date then 'pasting special' values into a new column with the appropriate header, and
deleting the old column.
   - If you have a lot of specimens (let's say 8000+) you may want to break the import up into multiple files.

You can then import it into your scratchpad using the standard Excel import method by going to Import->Nodes Excel file import ->
Specimen/Observation

## Import your bibliography/citations

1. Create an excel file with a column called "Title" containing the title of the bibliographic item to import.
2. Import it using the scratchpad's import page
