## List of components

* Website crawler for finding the possible PDF reports
* Decision tool for approving the relevant reports
* Content analysis tool for PDF text analysis and keyword extraction
* Rating tool for building the rating matrix with fulfillment of the themes
* Filtering and listing the companies with their ratings on different themes 

## Databases

- Company list and their metadata
- List of themes, keywords and respective laws that refer to them
- Approved report repository
- Statistics database
- Rating database

## Configurations

- Relevant PDFs
- Laws and combination of themes
- Themes for crawling and content analysis
- Filtering possibilities

## Interfaces between the components


| Source  | Consumer | Data / Message | Notes |
| ------------- | ------------- | ------------- | ------------- |
| Company database | PDF Crawler| List of company names and URLs ||
| PDF Crawler | Decision tool | PDF URLs | The URLs point to remote domains|
| Approved report repository | Content analysis tool| PDF URLs | The URLs point to a *local* server, where the PDFs stored permanently|
| Content analysis tool | Statistics database | The results of content analysis as structured data ||
| Statistics database | Rating tool | Structured data | |
| Rating tool | Rating database | Structured data | |
| Rating database | Filter tool | Structured data | |


## Mockups

![](https://github.com/catilgan/businessresponsibility.ch/blob/main/data/prototype_bizres_1.jpg)
![](https://github.com/catilgan/businessresponsibility.ch/blob/main/data/prototype_bizres_2.jpg)
![](https://github.com/catilgan/businessresponsibility.ch/blob/main/data/prototype_bizres_2.jpg)
