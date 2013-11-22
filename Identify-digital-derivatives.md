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
The “Digital Derivatives” rule will help perform this function.
![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i1.png) 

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
Note that the following results are not very helpful because the derivatives are not grouped together.![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i2.png)

![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i3.png)

![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i4.png)

![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i5.png)

![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i6.png)

![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i7.png)

![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i8.png)

![screen-shot](https://raw.github.com/Georgetown-University-Libraries/File-Analyzer/master/doc/WikiScreenShots/Derivatives/i9.png)