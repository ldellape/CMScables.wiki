
_**Script to produce the CMScables phase II report.**_


<img decoding="async" src="https://www.sharper-night.it/wp-content/uploads/event-manager-uploads/organizer_logo/2022/09/INFN_NOME_ESTESO.png" alt="INFN - Istituto Nazionale Fisica Nucleare di Perugia" width="300" height="210">

<img src="https://tikz.net/wp-content/uploads/2023/09/CMS_logo-007.png" alt="https://tikz.net/wp-content/uploads/2023/09/CMS_logo-007.png" width="200" height="200" class="shrinkToFit transparent">

***
DO NOT CHANGE THE TXT FILES PROVIDED BY CEETIS!!!

**IT CAN BE RUN IN THREE MODES:**
1. Automatically processes the results of the most recent test conducted in chronological order and produces the final report with or without LV/LVR/PHR cables resistence versus time. (AUTO_TEST)
2. Selecting one or more tests by navigating through the directories.
    In this second case, the following options can be selected:
    * Which and how many tests among all those present in the directory ./input/FULL_TEST_su_cavo_ps_pp1_V3
    * Whether to plot one or more results together for comparison
    * The results of which type of test to plot (continuity, isolation or both)
    * If you want to plot also LV cables resistence versus time
    * If you want to also produce the final report.
3. From command line by typing:
   * ./CMScables --input [PATH_TO_TXT_FILE] --mode [OPTION] <br>
where <br>
[PATH_TO_TXT_FILE] should be of type CableXX/NAME_OF_THE_TEST.txt <br>
[OPTION] = 0,1,2 --> 0 for continuity, 1, for isolation, 2 for both. Default is continuity test. 
***

**HOW TO ADD NEW TESTS TO PLOT:**
1. The .txt file produced by the CEETIS software should be copied into the directory ./input/FULL_TEST_su_cavo_ps_pp1_V3/CABLE_NAME/
2. The .pdf file produced by the CEETIS software should be copied into ./input/pdf_ceetis/
3. The .ini files produced by the CEETIS software should be copied into the directory ./input/FULL_TEST_su_cavo_ps_pp1_V3/CABLE_NAME/VALORI/DATE_OF_THE_TEST/

***

**OUTPUT INCLUDES:**
1. Final report in the directory ./output/report/
2. Produced plots, saved in ./output/plots/SingleCable/ if only one test was selected, or in ./output/plots/CheckCable/ if multiple tests were selected.
3. .root file containing all the histograms, including those not plotted in the report, saved in ./output/rootFiles/
4. LV/LVR cables resistence versus time in ./output/plotsTimeResistence/

The output names are composed of TEST_NAME__PROGRAM_EXECUTION_DATE_AND_TIME.pdf/root

***
**PLOTS FOR LV CABLES VERSUS TIME:**
plots for LV cables resistence versus time acquisition can be drawn as well. 
To attach also these plots in the final report in the automatic mode you should compile with:
* make OPTION=AUTO_TEST TIME_RES=YES
***

**YOU NEED:**
* root v6.X.X 
* python 3.x 
* pyPDF2 to produce the final report

***
**HOW TO INSTALL:**
* git clone https://github.com/ldellape/CMScables
* pip install pyPDF2
* make OPTION=AUTO_TEST --> if you want mode 1
* or
* make OPTION=AUTO_TEST TIME=YES --> if you want mode 1 with also LV resistence versus time
* or
* make ---> if you want mode 2

***
**IF YOU WANT TO CHANGE MODE:**
* make clean 
* make OPTION=AUTO_TEST --> if you want mode 1
* or
* make OPTION=AUTO_TEST TIME=YES --> if you want mode 1 with also LV resistence versus time
* or
* make ---> if you want mode 2

***
If you want to build the executable outside the current directory use:
* make [MODE OPTION] PREFIX=path/to/location/of/executable .<sr>
where 
* [MODE OPTION] is "OPTION=AUTO_TEST" , "OPTION=AUTO_TEST TIME=YES" or nothing as described. 
***
The script produce some temporary files that are deleted automatically.
Information on the script are available also typing 
* ./CMScables --doc or ./CMScables --help
***
Contact: luca.dellapenna@cern.ch or luca.dellapenna@pg.infn.it
***

NOTE: some functions and variables are actually not used. Same namespace are included without, at the time, a practical reason. This is for future extension to split the same script with also the octopus cable.

***





