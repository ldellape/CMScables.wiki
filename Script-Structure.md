CMScables.cpp -> main script<br>

include/<br>
├── def_variables.h  ( decalration of global variables ) <br>
├── input.h ( function to choose from command line option using mode 2 ) <br>
├── style.h ( style to draw graphs of resistence vs time ) <br>
├── user_func.h ( decalration of functions implemented in strc directory + decalaration and implementetion of function called
                       only in the main script )<br>
└── py_run.h (decalration of python functions, implemented in py_run.cpp) <br>

src/<br>
├── ReadTestOutput.cpp (fill trees with data from the test)  <br>
├── ReadTestTime.cpp (fill TGraph with results of resistence vs time ) <br>
├── py_run.cpp (inizialitazion of the argument of python's scripts)   <br>
├── plottingGraph.cpp (drawing TGraph for resistence vs time)   <br>
├── plotting.cpp (drawing histograms)   <br>
└── def_variables.cpp (implementation of global variables ) <br>

py/<br>
├── ManageTXT.py (change the text files provided from ceetis for continuity and/or isolation test) <br>
├── ManageINI.txt (change the text files provided by ceetis for ressitence vs time ) <br>
└── WritePDF.py (create the final pdf report) <br> <br> <br>
NOTE: some functions and variables are actually not used. Same namespace are included without, at the time, a practical reason. This is for future extension to split the same script with also the octopus cable.



