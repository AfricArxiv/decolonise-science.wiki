We host research manuscripts on currently six (6) partner repositories, namely Open Science Framework (OSF), Zenodo, ScienceOpen, PubPub, Qeios, Figshare.
Here is how we extract the data: 

## Extract from OSF
**AfricArXiv submissions on OSF: [osf.io/preprints/africarxiv/](https://osf.io/preprints/africarxiv/)**
- …
- …

## Extract from Zenodo
**AfricArXiv submissions on Zenodo: [zenodo.org/communities/africarxiv/](https://zenodo.org/communities/africarxiv/)**

This workflow extracts metadata from our AfricArXiv.org Zenodo community: https://zenodo.org/communities/africarxiv/ for the joint project with [Masakhane.io](https://www.masakhane.io) called Decolonise Science: https://www.masakhane.io/ongoing-projects/masakhane-mt-decolonise-science.

### Workflow
- navigate to the [Google Colab notebook](https://colab.research.google.com/drive/1fqn7-IKwe_p5CkiFT0_132VPm5x56pzQ?usp=sharing) and run the three code blocks (hover over and hit the 'play' button)
- click the files tab (folder icon on the left-hand side)
- download the 'decolsci_zenodo-extract_...' CSV file by clicking the 'three-dot' icon on the right and selecting 'Download'

#### Previous workflow
- download the [decolsci_zenodo-stats.sh](https://github.com/AfricArxiv/decolonise-science/blob/master/decolsci_zenodo-stats.sh) shell script to a linux machine or virtual environment
- run the script: `bash zenodo-community-stats.sh`
- upload the generated .csv file to the GitHub repository

### Links of interest

- for JSON responses to parse: https://developers.zenodo.org/#representation 
- to understand the metadata fields: https://help.zenodo.org/guides/search 
- original bash script: https://gist.github.com/slint/eb4bcb8bc572a37b9650b8c55e759fc9
- Colab entry https://colab.research.google.com/drive/1xOJooXM4lBljqFUWAcToGkZKwZwjL4YH#scrollTo=k6xYrbST31lR 

## Extract from ScienceOpen
**AfricArXiv submissions on ScienceOpen: [https://www.scienceopen.com/collection/africarxiv](https://www.scienceopen.com/search#('v'~4_'id'~''_'queryType'~1_'context'~('collection'~('id'~'2a0d303c-24e0-4a42-a13d-3484c5df6cc0'_'kind'~0)_'kind'~11)_'kind'~77_'order'~0_'orderLowestFirst'~false_'query'~''_'filters'~!('kind'~132_'latestVersion'~true)_('kind'~42_'not'~false_'query'~'AfricArXiv%20Preprints'_'queryType'~3)*_'hideOthers'~false))**
- Read [blog.scienceopen.com/2017/08/new-feature-export-citation-lists-scienceopen/](https://blog.scienceopen.com/2017/08/new-feature-export-citation-lists-scienceopen/)