###  List in alphabetical order of the parameters used by Wikitailor

All the CLIs should refer to the same parameters using a common nomenclature. Duplicates should be resolved:

```
 -c,--category <arg>      Name of the main category (with '_' instead of ' ';
                          you can use -n instead)
```

```
TO SOLVE
 **-d**,--depth <arg>         depth obtained in a previous execution (cat/lump/aq/textextraction/wikipedia/cli/WikipediaCliCategoriesXecutor.java)  
                              (default: 0)
 **-m**,--maxdepth <arg>      Maximum depth of the categories' tree to explore at (all if not provided)
                              (/lump-aq-textextraction/src/cat/lump/aq/textextraction/wikipedia/cli/WikipediaCliCategoryExtractor.java)
 **-d**,--depth <arg>         Maximum depth to consider (or take the entire tree) (/lump-aq-textextraction/src/cat/lump/aq/textextraction/wikipedia/cli/WikipediaCliArticleSelector.java)
		
 **-u**,--maxDepth <arg>      Maximum depth considered  for a category tree(/lump-aq-textextraction/src/cat/lump/aq/textextraction/wikipedia/cli/WikipediaCliCategoryDepth.java)

 **-d**,--minDepth <arg>      Minimum depth considered to extract the corpus (/lump-aq-textextraction/src/cat/lump/aq/textextraction/wikipedia/cli/WikipediaCliCategoryDepth.java)

 **-d**,--inputDir <arg>	  Directory to store/read the raw Wikipedia articles   (cat/lump/ir/lucene/cli/LuceneCliCategoriesXecutor.java)
```

```
 -e,--end <arg>           Last step for the process
                          (default: 7)
 -f,--file <FILE>         Input file with (depends on the class) 
 -h,--help                This help
 -i,--ini <FILE>          Global config file for WikiTailor
 -l,--language <arg>      Language of interest (e.g., en, es, ca)
 -m,--model <arg>         Percentage of in-domain categories
                          (default: 0.5)
 -n,--numcategory <arg>   Numerical identifier of the category 
                          (you can use -c instead)
 -o,--outpath <arg>       Save the output into this directory
                          (default: current)
 -s,--start <arg>         Initial step for the process
                          (default: 1)
 -t,--top <arg>           Number of vocabulary terms within the 10%
                          (default: 100, all: -1)
```

```
TO SOLVE
 -t,--top <arg>           Top-k number of words required in pctge
                          (/lump-aq-textextraction/src/cat/lump/aq/textextraction/wikipedia/cli/WikipediaCliDomainKeywords.java)
```

```
 -v,--verbose             Include also depth, category ID, category name...
 -y,--year <arg>          Wikipedia year edition (2013, 2015, 2016)
```

### CLIs included in the list

1. cat.lump.aq.textextraction.wikipedia.cli (DONE)
  * WikipediaCliArticleSelector.java
  * WikipediaCliArticleTextExtractor.java
  * WikipediaCliCategoriesXecutor.java
  * WikipediaCliCategoryDepth.java
  * WikipediaCliCategoryExtractor.java
  * WikipediaCliDomainKeywords.java
  * WikipediaCliFragmentsXecutor.java (ignore for now)
  * WikipediaCliMinimum.java

2. cat.lump.ir.lucene 
  * LuceneCliCategoriesXecutor.java


