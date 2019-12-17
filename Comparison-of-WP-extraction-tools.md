## Comparision of Wikitailor (WT) and Wikiextractor (WE)

Should we also consider Matt Mahoney perl script? (no document-level info preserved there)
https://github.com/facebookresearch/fastText/blob/master/wikifil.pl

Main differences:
* WT does sentence splitting, WE does not
* 

[lan]-WT: Extraction done with Wikitailor 

[lan]-WE: Extraction done with Wikiextractor with parameters:   WikiExtractor.py $input -o $output -b100M  --filter_disambig_pages


| Edition |  Articles | Sentences | Tokens |
|---------|-----------|-----------|--------|
| gu-WT   |  27,764   |  170,874*  | 2,617,708* | 
| gu-WE   |  28,543   |  123,292  | 5,658,621 |
|---------|-----------|-----------|--------|
| ne-WT   |  33,885   |  211,554  | 4,021,224 | 
| ne-WE   |  33,885   |  130,737  | 3,752,544 |
|---------|-----------|-----------|--------|
| de-WT   | 1,990,247 | 50,789,624| 759,056,484 |
| de-WE   | 2,255,071 | 16,254,797| 655,697,084 |
|---------|-----------|-----------|--------|
| fr-WT   | 1,938,906 | 36,034,779| 643,714,550 | 
| fr-WE   | 2,069,645 | 14,877,331| 595,410,460 | 
|---------|-----------|-----------|--------|
| es-WT   | 1,396,211 | 26,613,106| 545,577,474 |
| es-WE   | 1,447,784 | 10,856,424| 511,176,781 |
|---------|-----------|-----------|--------|
| en-WT   | 5,475,806 |117,490,037| 2,116,965,687 |
| en-WE   | 5,649,654 | 41,523,017| 2,001,796,108 |


