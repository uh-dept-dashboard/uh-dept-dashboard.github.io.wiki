The UH Department Dashboard is based on the idea of a "tool chain":

  1. The Dashboard Administrator invokes a set of "download" tools to collect data from various UH (Banner, STAR, IRO, CES, etc) and non-UH (DBPL, Google Scholar, online rankings sites, etc).  The UH Download Data files will potentially contain student PII and care must be taken by the Dashboard Admin to keep these files secure and dispose of them properly after use. 

  2. The Dashboard Administrator next invokes a set of "widget data generator" tools that read in one or more Download Data files, process them in various ways, and output "Widget Data" files.  Widget Data files do not contain PII, and are structured to be easily useful to one or more widgets.

  3. The actual dashboard consists of a collection of "widgets". Think of these as the final set of "tools" in the chain. Each of these tools reads in one more Widget Data files and presents some aspect of that data visually. 

This section of the documentation describes the "data model", which is essentially the structure of data in the Widget Data files. Documenting the data model helps ensure that different developers can expand and manage the tool chain effectively.

Data can be generated either by running a script that extracts the data from online sources, or by manually entering data into a spreadsheet that is saved out in CSV format.

There are two kinds of entities in the data model:

  1. Definitions are essentially ways to provide "foreign keys", and connect one data file's contents to another's. Definitions are generally manually generated and maintained. 

  2. Measures are atomic data items that are extracted from Download Data files and stored in Widget Data files. 


