***
**YOU NEED:**
>*  root >= v6.X.X 
>* python >= 3.x 
>* pyPDF2 to produce the final report

***
**HOW TO INSTALL:**
>* git clone https://github.com/ldellape/CMScables
>* pip install pyPDF2
>* make OPTION=AUTO_TEST (if you want the automatic mode)
>* make (if you want the second mode)

***
**IF YOU WANT TO CHANGE MODE:**
>* rm -r build 
>* make OPTION=AUTO_TEST / make
***
In every case you can perform a test using:
./CMScables --input [PATH_TO_TXT_FILE] 