## Cameron Cole

### PURPOSE AND SCOPE
The purpose of this project is to help the Marketing team here at MVNU archive the MVNU website as it currently exists. The environment that this tool will be used is likely to be a CLI interface using something like Putty. I would like this to be a fully functional tool for the Marketing department by the end of the academic year.

### FUNCTIONAL DESCRIPTION
One function of this tool is to archive pages of a website. This can be done with individual pages, or recusively using a selected domain. For each page that is archived, a file that contains all raw HTML of that page will be saved, along with downloaded content that is used by the page. There will also be a file that is saved of the raw HTML, but with the "src" tag URL's replaced by the paths of the resources downloaded to the server. This ensures that the archived page does not have to depend on retrieving resources from potentially non-existent links. 

Another function of this tool will be to selectively restore a webpage, and host it on a remote VM instance.