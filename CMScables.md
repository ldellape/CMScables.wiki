_**Script to produce the CMScables phase II report.**_

![](https://upload.wikimedia.org/wikipedia/commons/e/e5/Logo_INFN.png)

***
DO NOT CHANGE THE TXT FILES PROVIDED MY CEETIS!!!

**IT CAN BE RUN IN THREE MODES:**
1. Automatically processes the results of the most recent test conducted in chronological order and produces the final report. (AUTO_TEST)
2. Selecting one or more tests by navigating through the directory (INTER_TEST)
    In the second case (INTER_TEST), the following options can be selected:
    * Which and how many tests among all those present in the directory ./input/FULL_TEST_su_cavo_ps_pp1_V3
    * Whether to plot one or more results together for comparison
    * The results of which type of test to plot (continuity, isolation, or both)
    * If you wan to plot also LV cables resistence versus time
    * Whether to also produce the final report.
3. From command line by typing:
   * ./CMScables --input [PATH_TO_TXT_FILE] --mode [OPTION]
   * [OPTION] = 0,1,2 --> 0 for continuity, 1, for isolation, 2 for both. Default is continuity test.
***

**HOW TO ADD NEW TESTS TO PLOT:**
1. The .txt file produced by the CEETIS software should be copied into the directory ./input/FULL_TEST_su_cavo_ps_pp1_V3/CABLE_NAME/
2. The .pdf file produced by the CEETIS software should be copied into ./input/pdf_ceetis/

***

**OUTPUT INCLUDES:**
1. Final test report in the directory ./output/report/
2. Produced plots, saved in ./output/plots/SingleCable/ if only one test was processed, or in ./output/plots/CheckCable/ if multiple tests were selected.
3. .root file containing all the histograms/graphs, including those not plotted in the report, saved in ./output/rootFiles/

The output names are composed of TEST_NAME__PROGRAM_EXECUTION_DATE.pdf/root

***
**PLOTS FOR LV CABLES VERSUS TIME:**
plots for LV cables resistence versus time acquisition can be drawn as well. 
They are saved in: ./output/plotsTimeResistence
To attach also these plots in the final report in the automatic mode compile:
>* make OPTION=AUTO_TEST TIME_RES

If you use the mode #2, the resistence vs time plots is one of the option
***

**YOU NEED:**
>*  root >= v6.X.X 
>* python >= 3.x 
>* pyPDF2 to produce the final report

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
* rm -r build 
* make OPTION=AUTO_TEST --> if you want mode 1
* or
* make OPTION=AUTO_TEST TIME=YES --> if you want mode 1 with also LV resistence versus time
* or
* make ---> if you want mode 2

***
***
If you want to build the executable outside the current directory use:
* make OPTION=AUTO_TEST PREFIX=path/to/location/of/executable

The script produce some temporary files that are deleted automatically.




