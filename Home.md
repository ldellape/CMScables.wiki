Welcome to the CMScables wiki!

PROGRAMMA PER PRODURRE REPORT FINALI SU CAVI PS-PP1


NON MODIFICARE I FILE DI TESTO/PDF PRODOTTI DAL SOFTWARE CEETIS!!! 
*************************************************************************************
COSA FA:
Si può eseguire in due modalità:
1) processa in automatico i risultati dell'ultimo test svolto in ordine cronologico e produce il report finale. (AUTO_TEST)
2) si sceglie uno o più test navigando nella directory  (INTER_TEST)
Nel secondo caso (INTER_TEST) si possono scegliere le seguenti cose:
a- quali e quanti test tra tutti quelli presenti nella directory ./input/FULL_TEST_su_cavo_ps_pp1_V3
b- se plottare uno solo o più risultati inisieme per confrontarli 
c- i risulati di quale tipo di test plottare (continuità, isolamento o entrambi)
d- si sceglie se produrre anche il report finale.

*************************************************************************************
COME INSERIRE NUOVI TEST DA PLOTTARE:
1- Il file .txt prodotto dal software CEETIS va copiato nella directory ./input/FULL_TEST_su_cavo_ps_pp1_V3/NOME_DEL_CAVO/
2- Il file .pdf prodotto dal software CEETIS va copiato in ./input/pdf_ceetis/

*************************************************************************************
COSA HA IN OUTPUT:
1-report finale del test nella directory ./output/report/
2-plot prodotti, salvati in ./output/plots/SingleCable/ se si è processato un solo test oppure in ./output/plots/CheckCable/
  se si sono scelti più test.
3- file .root contenente tutti gli istogrammi/grafici, anche quelli non plottati nel report sono salvati in ./output/rootFies/

I nomi degli output sono composti da NOME_DEL_TEST__DATA_ESECUZIONE_PROGRAMMA.pdf/root

*************************************************************************************
