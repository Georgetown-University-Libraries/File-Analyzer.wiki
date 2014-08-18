Given the set of Digital Objects, there is a need to look for complete sets of objects. 
* "GTW_brosnan_b106_e0008_1.tif"
* "GTW_brosnan_b106_e0008_2.jpg"
* "GTW_brosnan_b106_e0008_3.jpg"
* "GTW_brosnan_b106_e0054_1.tif"
* "GTW_brosnan_b106_e0054_2.jpg"
* "GTW_brosnan_b106_e0054_3.jpg"
* "GTW_brosnan_b106_e0055_1.tif"
* "GTW_brosnan_b106_e0055_2.jpg"
* "GTW_brosnan_b106_e0055_3.jpg"
* "GTW_brosnan_b106_e0065_1.tif"
* "GTW_brosnan_b106_e0065_2.jpg"
* "GTW_brosnan_b106_e0065_3.jpg"
* "GTW_brosnan_b106_e0n01_1.tif"
* "GTW_brosnan_b106_e0n01_2.jpg"
* "GTW_brosnan_b106_e0n01_3.jpg"
* "Thumbs.db"

### The _Digital Derivatives_  rule will help perform this function.
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i1.png) 

## Default Match Rule
In order to make this rule flexible, the user must enter a regular expression match to help identify common sets of items.  The default pattern is shown here.
Match: ^(.*?)\.[^\.]+$
* ^ - beginning of name
* (.*?) - grab any character, the parentheses make this group #1
* \.[^\.]+ - grab everything following the final period (including the period)
* $ - end of the name
Replacement: 
* pull the contents that match the first parentheses group
File Extensions Required: .tif,.jpg
* look for tif files and jpg files
Note that the following results are not very helpful because the derivatives are not grouped together.

![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i2.png)

## Customized Match Rule
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i3.png)

Match: ^(.*?)(_\d)?\.[^\.]+$
* ^ - beginning of name
* (.*?) - grab any character, the parentheses make this group #1
* Note the *? makes this a non-greedy rule
* (_\d)? - Look for _ + a digit preceding the file extension
* \.[^\.]+ - grab everything following the final period (including the period)
* $ - end of the name
Replacement: $1
* pull the contents tha* t match the first parentheses group
File Extensions Required: .tif,.jpg
* look for tif files and jpg files

The new results are an improvement
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i4.png)

Note that the duplicate items were found for _.jpg_.

## One additional refinement
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i5.png)

Note the results
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i6.png)

## Note the results if the required file extensions are modified
Required extensions: _1.tif,_2.jpg
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i7.png)

##Add a required extension that does not exist

Required extensions: _1.tif,_2.jpg,_4.bmp
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i8.png)

## Make the new extension optional

Required extensions: _1.tif,_2.jpg,_3.jpg
Optional extensions: _4.bmp
![screen-shot](/Georgetown-University-Libraries/File-Analyzer/wiki/Derivatives/i9.png)