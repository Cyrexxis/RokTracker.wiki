# RokTracker Wiki
Welcome to the RokTracker Wiki page. In this wiki you'll find all the Information to setup and run the different Scanners.
I decided that it makes more sense to put the information in a wiki and not the readme, because it became too complicated to read. So here is a short overview of the scanners and some general remarks. For more detailed information about the scanners click on the links.

## General Remarks
To make maintaining the scanner as easy as possible the only game language that is supported is English. The language is important for two reasons. First to check if a governor opened after a tap and second for the number parsing. Different countries/languages use different number notation (namely the thousandth mark (. or , or whitespace)

Another frequently asked question is the bluestack config path. You only need the config (and it is only present in that case) when bluestacks uses a random port each time you start it. And even then it is not required as long as you use the correct port when starting the scan.

The last remark is that the main testing is done with bluestacks, if something doesn't work the easiest thing is to use bluestacks there it should work. However with version 5 I also added inital support for LD Player 9 (a long time it behaved the same as bluestacks, but not anymore). It's initial because currently the honor scanner isn't working for LD.

## Kingdom Scanner
This is the main part of this project. It is used for scanning all governors that are present in the kingdom rankings. With it you can scan the first X governors. You can also configure what you want to scan and depending on your choices it might skip pages and scan faster because of that. It can also make screenshots of governors whose profile won't open, that is likely because they are inactive. Those governors will get skipped in the scan anyway because the scanner needs the profile page.

## Alliance Scanner
Like the name says it is used to scan the alliance ranking pages. That way you can easily track building and tech contributions. Because of how the game works it is not possible to open the governor profile from that ranking page and thus it is not possible to get the governor ID. Another problem is that you can't copy the name and it is OCR only what results in big mistakes sometimes. To be able to correct that a screenshot of the name is also saved in the excel file.

## Honor Scanner
Same as the alliance scanner, but for honor rank. Best use it with the tick for alliance only.

## Seed Scanner
Works the same as alliance scanner, but for the kingdom ranking. It only saves the score (probably power) and outputs the total in addition to the individual score.