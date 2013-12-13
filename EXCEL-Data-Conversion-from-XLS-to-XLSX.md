One of the first challenges in the data extraction pipeline is that my collection of files consists of a mixture of XLS and XLSX files.  Besides being password protected (see other wiki page), we don't want to have to find scripts to deal with both XLS and XLSX files.  So this simple workflow (using MS Supplied tools) will first convert all of the files to a single format for subsequent processing.



[MigrationPlanningManager.exe](http://go.microsoft.com/fwlink?linkid=75727)

Once downloaded and extracted (pay attention to where it dumps the output files), I placed it in my Documents directory, and it created a MS Migrator Folder.

In the Tools directory, there is an ofc.exe and ofc.ini; ofc.ini has to be edited (use notepad or equivalent) and look at the [FoldersToConvert] and [ConversionInfo] tag section, this specifies where you want the program to look for the files, and where the output files go.. 

ALSO needed is the Microsoft Office Compatibility Pack
http://www.microsoft.com/en-us/download/details.aspx?id=3


So in My case, I edited:

[FoldersToConvert]
; The Converter will attempt to convert all supported files in the specified folders
; (do not include if specifying FileListFolder)
;fldr=C:\Documents and Settings\Administrator\My Documents
;fldr=\\server\share\docs

fldr=C:\Documents and Settings\dagutman\My Documents\Clinical_Data\NeuroExcel\Revised NECO_2011Jul
and added the fldr as specified above...

Also must edit the line below that tells it where to put everything..
