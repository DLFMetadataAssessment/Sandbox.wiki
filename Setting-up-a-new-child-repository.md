**Setting up a new child site repository**

1. Select the Import Repository Option from the Github site
2. You will be taken to a page that lets you create a new repository based on an existing one. Make sure the owner of the new repository is DLFMetadataAssessment. For the text box titled "Your old repository's clone URL" input ```https://github.com/DLFMetadataAssessment/EnvironmentalScan.git```. This is the URL for the EnvironmentalScan child repository.
3. Delete the content of the entries folder. You will repopulate this folder with content of your new child repository.
4. Modify ReadMe.md as needed to describe your new child repository.
5. Modify Index.md as needed to describe your new child repository.
6. Modify includes/nav.html. You will need to remove the links to the Environmental Scan child repository and add links to your new repository and any new content in the entries folder. Your new repository can be linked as the root page ```/```. Put any pages in the entries folder you create in an unordered list under the link to your new repository. The links to these will follow the format ```/entries/filename.html``` where "filename" is the file name of the page you are linking to.