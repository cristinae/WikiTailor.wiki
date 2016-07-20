###  List in alphabetical order of the parameters used by Wikitailor

All the CLIs should refer to the same parameters using a common nomenclature. Duplicates should be resolved:

```
 -c,--category <arg>      Name of the main category (with '_' instead of ' ';
                          you can use -n instead)
```
 **-d**,--depth <arg>         depth obtained in a previous execution (cat/lump/aq/textextraction/wikipedia/cli/WikipediaCliCategoriesXecutor.java)  
                          (default: 0)  

 **-d**,--inputDir <arg>	  Directory to store/read the raw Wikipedia articles   (cat/lump/ir/lucene/cli/LuceneCliCategoriesXecutor.java)
```
 -e,--end <arg>           Last step for the process
                          (default: 7)
 -h,--help                This help
 -i,--ini <FILE>          Global config file for WikiTailor
 -l,--language <arg>      Language of interest (e.g., en, es, ca)
 -m,--model <arg>         Percentage of in-domain categories
                          (default: 0.5)
 -n,--numcategory <arg>   Numerical identifier of the category (you can use -c instead)
 -o,--outpath <arg>       Save the output into this directory
                          (default: current)
 -s,--start <arg>         Initial step for the process
                          (default: 1)
 -t,--top <arg>           Number of vocabulary terms within the 10%
                          (default: 100, all: -1)
 -y,--year <arg>          Wikipedia year edition (2013, 2015, 2016)
```

### CLIs included in the list

1. cat.lump.aq.textextraction.wikipedia
  * WikipediaCliCategoriesXecutor.java

2. cat.lump.ir.lucene 
  * LuceneCliCategoriesXecutor.java


