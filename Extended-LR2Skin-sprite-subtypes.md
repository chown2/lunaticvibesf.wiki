Please let me know if any of the following does not work.
Also, it's a good idea to wrap any uses of these in `#IF,9999,`.

## dst option
|Index|Description|Comment|
|---|---|---|
|9999|Lunatic Vibes flag|always true|
|102|Selected entry lamp: EASY / ASSISTED EASY|use NOT condition on op1-3 to distinguish multiple types.|
|104|Selected entry lamp: HARD / EXHARD|^ e.g. 105,-107,-108, |
|105|Selected entry lamp: FULLCOMBO / PERFECT / MAX|^ You can also switch to new definitions below.|
|146|Selected entry lamp: EASY|^|
|147|Selected entry lamp: HARD|^|
|148|Selected entry lamp: FULLCOMBO|^|
|106|Selected entry lamp: EXHARD||
|107|Selected entry lamp: PERFECT||
|108|Selected entry lamp: MAX||
|109|Selected entry lamp: ASSISTED EASY||
|272|1P Adjusting Hi-speed|holding START / SELECT|
|273|2P Adjusting Hi-speed|^|
|274|1P uses SUD+||
|275|2P uses SUD+||
|276|1P uses HID+ / LIFT|Added for displaying bottom lanecover number. e.g. #DST_IMAGE op: 276,272,0,|
|277|2P uses HID+ / LIFT||
|800|1P Lanecover enabled||
|801|1P Lock note speed enabled||
|810|2P Lanecover enabled||
|811|2P Lock note speed enabled||
|1000|ARENA Online||
|1001|ARENA P1 present||
|1002|ARENA P2 present||
|1003|ARENA P3 present||
|1004|ARENA P4 present||
|1005|ARENA P5 present||
|1006|ARENA P6 present||
|1007|ARENA P7 present||
|1008|ARENA P8 present||
|1010|ARENA: P1 Rank AAA||
|1011|ARENA: P1 Rank AA||
|1012|ARENA: P1 Rank A||
|1013|ARENA: P1 Rank B||
|1014|ARENA: P1 Rank C||
|1015|ARENA: P1 Rank D||
|1016|ARENA: P1 Rank E||
|1017|ARENA: P1 Rank F||
|1021|ARENA: P1 Rank Border AAA||
|1022|ARENA: P1 Rank Border AA||
|1023|ARENA: P1 Rank Border A||
|1024|ARENA: P1 Rank Border B||
|1025|ARENA: P1 Rank Border C||
|1026|ARENA: P1 Rank Border D||
|1027|ARENA: P1 Rank Border E||
|1028|ARENA: P1 Rank Border F||
|1030|ARENA: P1 Gauge 0-9%||
|1031|ARENA: P1 Gauge 10-19%||
|1032|ARENA: P1 Gauge 20-29%||
|1033|ARENA: P1 Gauge 30-39%||
|1034|ARENA: P1 Gauge 40-49%||
|1035|ARENA: P1 Gauge 50-59%||
|1036|ARENA: P1 Gauge 60-69%||
|1037|ARENA: P1 Gauge 70-79%||
|1038|ARENA: P1 Gauge 80-89%||
|1039|ARENA: P1 Gauge 90-99%||
|1040|ARENA: P1 Gauge 100%||
|1041|ARENA: P1 FAILED||
|1042|ARENA: P1 EASY||
|1043|ARENA: P1 GROOVE||
|1044|ARENA: P1 HARD||
|1045|ARENA: P1 FULLCOMBO||
|1046|ARENA: P1 EX-HARD||
|1047|ARENA: P1 ASSIST-EASY||
|1048-1049|ARENA: P1 Reserved||
|1050-1089|ARENA: P2||
|1110-1049|ARENA: P3||
|1150-1189|ARENA: P4||
|1210-1249|ARENA: P5||
|1250-1289|ARENA: P6||
|1310-1349|ARENA: P7||
|1350-1389|ARENA: P8||
|1400|ARENA: Player Ready|Player selected the same chart as requested|
|1401|ARENA: P1 Ready||
|1402|ARENA: P2 Ready||
|1403|ARENA: P3 Ready||
|1404|ARENA: P4 Ready||
|1405|ARENA: P5 Ready||
|1406|ARENA: P6 Ready||
|1407|ARENA: P7 Ready||
|1408|ARENA: P8 Ready||

## timer
|Index|Description|Comment|
|---|---|---|
|70-89|LN Bomb|Only triggers animation on the first note if used on LN Notes|
|200|1P SC-L ON||
|201|1P SC-L OFF||
|202|1P SC-R ON||
|203|1P SC-R OFF||
|204|1P START ON||
|205|1P SELECT ON||
|206|1P HS-UP ON||
|207|1P HS-DOWN ON||
|208|1P START OFF||
|209|1P SELECT OFF||
|212|1P SC-ABS Move||
|220|2P SC-L ON||
|221|2P SC-L OFF||
|222|2P SC-R ON||
|223|2P SC-R OFF||
|224|2P START ON||
|225|2P SELECT ON||
|226|2P HS-UP ON||
|227|2P HS-DOWN ON||
|228|2P START OFF||
|229|2P SELECT OFF||
|232|2P SC-ABS Move||
|240|ARENA: Host Created / Client Joined lobby||
|241|ARENA: Wait for oppenents finish playing||
|242|ARENA: Wait for oppenents finish result||

## \#SRC_NUMBER num
|Index|Description|Comment|
|---|---|---|
|201|1P Extended F/S (ms)|From LR2 F/S|
|210|1P F/S (1:FAST 2:SLOW)|From LR2 F/S|
|211|2P F/S (1:FAST 2:SLOW)|From LR2 F/S|
|212|FAST COUNT|From LR2 F/S|
|213|2P Extended F/S (ms)|From LR2 F/S|
|214|SLOW COUNT|From LR2 F/S|
|216|COMBO BREAK|From LR2 F/S|
|217|REMAIN NOTES|From LR2 F/S|
|218|RUNNING NOTES|From LR2 F/S|
|301|BMS #TOTAL|From LR2 F/S|
|302|GREEN NUMBER|From LR2HelperG|
|303|WHITE NUMBER|From LR2HelperG|
|304|GREEN NUMBER (MIXBPM)|From LR2HelperG|
|305|GREEN NUMBER (MAXBPM)|From LR2HelperG|
|380|1P Scratch Axis Value|Keyconfig skin only|
|381|2P Scratch Axis Value|Keyconfig skin only|
|450|ARENA: Exscore difference to Top||
|500|ARENA: P1 Score||
|501|ARENA: P1 EXSCORE||
|502|ARENA: P1 Combo||
|503|ARENA: P1 Max Combo||
|504|ARENA: P1 Rate Integer part||
|505|ARENA: P1 Rate 2 decimal places||
|506|ARENA: P1 Total notes||
|507|ARENA: P1 Total Rate Integer part||
|508|ARENA: P1 Total Rate 2 decimal places||
|509|ARENA: P1 PGREAT||
|510|ARENA: P1 GREAT||
|511|ARENA: P1 GOOD||
|512|ARENA: P1 BAD||
|513|ARENA: P1 POOR||
|514|ARENA: P1 空POOR||
|515|ARENA: P1 MISS||
|516|ARENA: P1 BP||
|517|ARENA: P1 Combo Break||
|518|ARENA: P1 Gauge%||
|519|ARENA: P1 exscore difference to Next rank||
|520|ARENA: P1 player exscore difference to P1||
|521-529|ARENA: P1 Reserved||
|530-559|ARENA: P2||
|560-589|ARENA: P3||
|590-619|ARENA: P4||
|620-659|ARENA: P5||
|650-679|ARENA: P6||
|680-709|ARENA: P7||
|710-739|ARENA: P8||

## \#SRC_BUTTON type
|Index|Description|Comment|
|---|---|---|
|40|1P Gauge Type|Added values 6->8 (7: EXHARD, 8: ASSIST-EASY)|
|41|2P Gauge Type|Added values ^|
|42|1P Random Type|Added values 6->9 (7: R-RANDOM, 8: SYNCHRONIZE RANDOM, 9: SYMMETRY RANDOM)|
|43|2P Random Type|Added values ^|
|47|1P Green Number||
|48|2P Green Number||
|50|1P Lane Effect Type|Added values (OFF / HID+ / SUD+ / SUD+&HID+ / LIFT(new) / LIFT&SUD+(new))|
|51|2P Lane Effect Type|Added values ^|
|55|HS-FIX Type|Added values 5->7 (6: Initial BPM, 7: Main BPM)|
|116|1P SC-ABS|Keyconfig skin only|
|136|2P SC-ABS|Keyconfig skin only|
|140|7keys bind Key Name|Added values 23->25 (24: 1P SC-ABS, 25: 2P SC-ABS)|
|142|5keys bind Key Name|Added values 19->21 (20: 1P SC-ABS, 21: 2P SC-ABS)|
|270|1P Clear type|NOPLAY / FAILED / ASSIST-EASY / EASY / GROOVE / HARD / EX-HARD / FULLCOMBO|
|271|2P Clear type||
|301|ARENA: P1 Clear type|NOPLAY / FAILED / ASSIST-EASY / EASY / GROOVE / HARD / EX-HARD / FULLCOMBO|
|302|ARENA: P2 Clear type||
|303|ARENA: P3 Clear type||
|304|ARENA: P4 Clear type||
|305|ARENA: P5 Clear type||
|306|ARENA: P6 Clear type||
|307|ARENA: P7 Clear type||
|308|ARENA: P8 Clear type||
|310|ARENA: Player Ranking|1/2/3/4/5/6/7/8/9|
|311|ARENA: P1 Ranking||
|312|ARENA: P2 Ranking||
|313|ARENA: P3 Ranking||
|314|ARENA: P4 Ranking||
|315|ARENA: P5 Ranking||
|316|ARENA: P6 Ranking||
|317|ARENA: P7 Ranking||
|318|ARENA: P8 Ranking||

## \#SRC_SLIDER type
|Index|Description|Comment|
|---|---|---|
|31|1P Joystick Deadzone 1|Keyconfig skin only|
|32|1P Joystick Deadzone 2|Keyconfig skin only|
|33|1P Joystick Deadzone 3|Keyconfig skin only|
|34|1P Joystick Deadzone 4|Keyconfig skin only|
|35|1P Joystick Deadzone 5|Keyconfig skin only|
|36|1P Joystick Deadzone 6|Keyconfig skin only|
|37|1P Joystick Deadzone 7|Keyconfig skin only|
|38|1P Joystick Deadzone 8|Keyconfig skin only|
|39|1P Joystick Deadzone 9|Keyconfig skin only|
|40|1P Joystick Deadzone START|Keyconfig skin only|
|41|1P Joystick Deadzone SELECT|Keyconfig skin only|
|42|1P Joystick Deadzone SC-L|Keyconfig skin only|
|43|1P Joystick Deadzone SC-R|Keyconfig skin only|
|44|1P Scratch Axis speed|Keyconfig skin only|
|51|2P Joystick Deadzone 1|Keyconfig skin only|
|52|2P Joystick Deadzone 2|Keyconfig skin only|
|53|2P Joystick Deadzone 3|Keyconfig skin only|
|54|2P Joystick Deadzone 4|Keyconfig skin only|
|55|2P Joystick Deadzone 5|Keyconfig skin only|
|56|2P Joystick Deadzone 6|Keyconfig skin only|
|57|2P Joystick Deadzone 7|Keyconfig skin only|
|58|2P Joystick Deadzone 8|Keyconfig skin only|
|59|2P Joystick Deadzone 9|Keyconfig skin only|
|60|2P Joystick Deadzone START|Keyconfig skin only|
|61|2P Joystick Deadzone SELECT|Keyconfig skin only|
|62|2P Joystick Deadzone SC-L|Keyconfig skin only|
|63|2P Joystick Deadzone SC-R|Keyconfig skin only|
|64|2P Scratch Axis speed|Keyconfig skin only|

## \#SRC_BARGRAPH type
|Index|Description|Comment|
|---|---|---|
|10|1P EXSCORE|disabled if in ARENA & bargraph 16 is present|
|11|1P Rate|disabled if in ARENA & bargraph 16 is present|
|12|Mybest EXSCORE|disabled if in ARENA & bargraph 16 is present|
|13|Mybest Rate|disabled if in ARENA & bargraph 16 is present|
|14|2P EXSCORE|disabled if in ARENA & bargraph 16 is present|
|15|2P Total Rate|disabled if in ARENA & bargraph 16 is present|
|16|1P EXSCORE backup|same as 10 but not disabled in ARENA|
|17|2P Rate backup|same as 11 but not disabled in ARENA|
|48|1P SLOW|From LR2 F/S|
|49|1P FAST|From LR2 F/S|
|58|2P SLOW||
|59|2P FAST||
|61|1P Axis State% 1|Keyconfig skin only|
|62|1P Axis State% 2|Keyconfig skin only|
|63|1P Axis State% 3|Keyconfig skin only|
|64|1P Axis State% 4|Keyconfig skin only|
|65|1P Axis State% 5|Keyconfig skin only|
|66|1P Axis State% 6|Keyconfig skin only|
|67|1P Axis State% 7|Keyconfig skin only|
|68|1P Axis State% 8|Keyconfig skin only|
|69|1P Axis State% 9|Keyconfig skin only|
|70|1P Axis State% START|Keyconfig skin only|
|71|1P Axis State% SELECT|Keyconfig skin only|
|72|1P Axis State% SC-L|Keyconfig skin only|
|73|1P Axis State% SC-R|Keyconfig skin only|
|81|2P Axis State% 1|Keyconfig skin only|
|82|2P Axis State% 2|Keyconfig skin only|
|83|2P Axis State% 3|Keyconfig skin only|
|84|2P Axis State% 4|Keyconfig skin only|
|85|2P Axis State% 5|Keyconfig skin only|
|86|2P Axis State% 6|Keyconfig skin only|
|87|2P Axis State% 7|Keyconfig skin only|
|88|2P Axis State% 8|Keyconfig skin only|
|89|2P Axis State% 9|Keyconfig skin only|
|90|2P Axis State% START|Keyconfig skin only|
|91|2P Axis State% SELECT|Keyconfig skin only|
|92|2P Axis State% SC-L|Keyconfig skin only|
|93|2P Axis State% SC-R|Keyconfig skin only|
|100|ARENA: P1 EXSCORE||
|101|ARENA: P1 Rate||
|102-109|ARENA: P1 Reserved||
|110-119|ARENA: P2||
|120-129|ARENA: P3||
|130-139|ARENA: P4||
|140-149|ARENA: P5||
|150-159|ARENA: P6||
|160-169|ARENA: P7||
|170-179|ARENA: P8||

## \#SRC_TEXT st
|Index|Description|Comment|
|---|---|---|
|260|ARENA Status text||
|261|ARENA P1 name||
|262|ARENA P2 name||
|263|ARENA P3 name||
|264|ARENA P4 name||
|265|ARENA P5 name||
|266|ARENA P6 name||
|267|ARENA P7 name||
|268|ARENA P8 name||
|270|Player modifier text||
|271|ARENA P1 modifier text||
|272|ARENA P2 modifier text||
|273|ARENA P3 modifier text||
|274|ARENA P4 modifier text||
|275|ARENA P5 modifier text||
|276|ARENA P6 modifier text||
|277|ARENA P7 modifier text||
|278|ARENA P8 modifier text||
|280|Player modifier text short||
|281|ARENA P1 modifier short||
|282|ARENA P2 modifier short||
|283|ARENA P3 modifier short||
|284|ARENA P4 modifier short||
|285|ARENA P5 modifier short||
|286|ARENA P6 modifier short||
|287|ARENA P7 modifier short||
|288|ARENA P8 modifier short||

## \#SRC_BAR_TITLE index
|Index|Description|Comment|
|---|---|---|
|2|Folder, falls back to index 0|v0.23.3+|

## Skin tags
|Tag|Comment|
|---|---|
|#RESOLUTION|Header tag, Beatoraja extension (1-4 - SD, HD, FHD, UHD)|
|#SRC_LVF_EXPERIMENTAL_GAUGECHART_MYBEST|LVF extension|