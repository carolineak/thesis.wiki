## 26. august
* Status: Jeg har implementeret en struktur til at opbevare og arbejde med de block sparse matricer. Jeg arbejder på at lave en LU factorisering (simpel version uden fill-ins eller noget) der virker på matricer på block sparse formatet. 
* Snak om block sparse formatet
* Planlægge fælles møde med Martin (fra Ticra)

***
## 2. september (Fælles møde)
* Status: Jeg har implementeret LU factorisering uden fill-ins (i fortran). Jeg er i gang med at implementere matvec og LU factorisering i C og så fortsætte der - for synes det giver bedre mening ift projektet i fremtiden.
* Snak om block sparse formatet igen, men nu med Martin også og jeg er blevet klogere siden sidst
* Hvad for noget data kan jeg køre min kode på? Ticra har nogle block sparse matricer i tankerne. Hvor meget baggrund skal der kobles til denne data?
* Snak om næste skridt: Low-rank compression fill-ins i LU factoriseringen. 
* Spørgmål til eksperimenter. Hvornår giver det mening at "stoppe op" i kodningen og udføre nogle eksperimenter? Hvad er det vi er interesserede i her?

***
## 16. september
* Status: Jeg har implementeret LU factorisering med pivotering. Jeg har implementeret sparse_trimul, så jeg kan checke korrektheden af min LU factorisering. Den relative fejl er under $1^{-6}$ for de matricer jeg har testet på (random-genererede dense matricer med m <= 10000 og en fastsat blok strukur). Jeg har skrevet ting ned på wiki'en. Jeg er nu i gang med første iteration af LU med fill-ins, hvor fill-ins ikke håndteres men gemmes i en dense matrix, som så ganges på den sparse matrix.


***
## 23. september
* Status: Jeg er stadig i gang med første iteration af håndtering af fill-ins, hvor vi blot gemmer fill-ins istedet for at håndtere dem. 
* Ved at i fremtiden at bruge "compress and eliminate" metoden fra artiklen, vil vi ikke skulle gemme disse fill-ins, men eliminere dem dynamisk undervejs. Fill-ins vil derfor heller ikke skabe fill-ins. Derfor er det heller ikke nødvendigvis så relevant at finde fill-ins statisk, som vi snakkede om sidst. 


***
## 1. oktober
* Status: LU faktorisering med (naiv) håndtering af fill-ins virker endelig! Testet på matricer med en bestemt block struktur og størrelse op til 10.000 x 10.000. Jeg har også testet på matricer med forskellige størrelser af blokke pr række/søjle. 
* Nu har vi en baseline implementation af LU factorisering på CPU på plads. Det betyder at vi kan gå videre med disse ting:
    * Udføre eksperimenter på matricer givet af Ticra
    * Udvikle på algoritmen og implementere "compress and eliminate" metoden
    * Begynde på GPU implementeringen
* Jeg tænker at vi skal gå i gang med GPU implementeringen for først at alt, se om vi kan få noget til at virke der. Og så kan vi udvikle algoritmen på CPU og GPU sideløbende og udføre eksperimenter undervejs og sammenligne performancen.


***
## 7. oktober
Status: Jeg har kigget på pivotering og håndtering af fill-ins og skrevet forklaringer ned på wiki'en. 
* Snakke om pivot bevis
* Snakke om håndtering af fill-ins i artiklen ""Compress and eliminate" solver for symmetric positive definite sparse matrices"


***
## 20. oktober
* Status: Fill-ins bliver nu succesfuldt gemt i en passende størrelse dense matrix, så dette er et godt sted at holde pause med C implementationen for næste skridt ville være at implementere compression (og det er ikke sikkert jeg når det overhovedet). Jeg er gået i gang med at implementere block sparse data strukturen i CUDA. Jeg er også i gang med at skrive den lineær algebra bag block sparse LU faktorisering mere formelt ned. 
* Snakke om implementeringen af data strukturen i CUDA


***
## 28. oktober
* Status: Jeg har implementeret data strukturen nu med dataen opbevaret fladt. Jeg har beholdt bogholder-delen af data strukturen, da dette gør det en del lettere at lave LU faktoriseringen. 
* Jeg kan ikke compile min kode på diku's server, da den ikke har adgang til lapacke.h. Hvordan fikser jeg dette?
* Jeg kan heller ikke få lov til at compile med nvcc fordi der ikke er installeret c++ (ligner det).


***
## 4. november
* Status: Jeg har lavet simple kerner (vectoradd og matvec) for at teste om mit C/CUDA set-up kunne fungere. Jeg har først fået adgang til en GPU hvor jeg kunne teste det i går. Men mit set-up virker og jeg er gået i gang med at implementere trisolve-kernen. 
* Snakke om de kerner vi gerne vil lave. En ide kunne være at starte block-wise, men jeg tænker at det i enden vil være optimalt at uploade fx hele A_21 til kernen når L_21 skal udregnes.
* Schur's komplementet skal potentielt deles op i flere kernekald - normal schur's opdatering og håndtering af fill-ins. 
* Jeg vil rykke på at få dataen fra TICRA, så jeg kan begynde reelt at teste/benchmarke


***
## 11. november
* Status: Jeg har stadig server-problemer, så jeg har er ikke nået så langt med at implementere kernels. Jeg har til gengæld fået data fra TICRA og er i gang med at teste min CPU implementation på det. Jeg har skrevet ting om GPU ned og lineær algebra på wiki'en. 
* Snakke om TICRA's data. Jeg har nogle eksempler med og har også hørt lidt mere om hvordan matricerne bliver genereret
* Snakke om strukturen for opgaven. Jeg har lavet et udkast
* Snakke om prioritering, for jeg synes der er mange ting jeg gerne vil nå og ikke så lang tid tilbage


***
## 18. november
* Status: Jeg har brugt ugen på at implementere den sidste essentielle del af algoritmen fra artiklen. Det var rimelig udfordrende, men også fedt og nu virker det simpelthen på ægte data:)
* Jeg har fået en server med GPU til at virke, så jeg kan gå i gang med cuda kernels
* Siden det virker på den ægte data, kan jeg begynde at måle på hvor hurtigt udregning af de forskellige dele går på CPU
* Jeg er i gang med at forsøge at formidle den lineær algebra og er også i gang med at lave nogle figurer
* Agendaen er bare at snakke om de her ting jeg har gang i


***
## 25. november
* Status: Jeg har været syg så har ikke nået særlig meget denne uge, men jeg har tænkt videre over muligheder for permuteringerne af de eliminerede række/søjler i Schur's komplementet, som vi snakkede om sidst. Jeg har også skrevet/omskrevet ting på wiki'en og jeg har fået mere data fra TICRA som jeg har testet og målt tid og antal matmuls på.


***
## 9. december
* Status: Jeg skriver løs på rapporten. Jeg har også implementeret CUDA kernels for de triangular solves og Schur opdateringen. 
* For GPU implementeringen stiger den relative fejl når størrelsen af blokkene stiger. 
* Andre spørgsmål
   * Skal jeg lave en henvisning the BLAS/LAPACKE dokumentationen?
   * Spiller Martin fra ticra nogen officiel rolle til forsvaret?


***
## 16. december
* Status: Jeg har skrevet og skrevet. MEN jeg har også fået min GPU implementation til at regne rigtigt! Og den kører meget hurtigere end CPU implementationen:)
* Snakke om introduktion og teori-afsnit som jeg har sendt
   * Er det til at forstå
   * Er du enig i mine contributions?
* Snakke om eksperimenter
   * De eksperimenter jeg har lavet er
      * CPU: Regner det rigtigt?
      * CPU: Hvilke kerner skal vi offloade? Måle block matrix operationer og tid
      * Data: Hvad er blok størrelserne? Histogram. Og forbliver de samme størrelse når matrix størrelsen vokser?
      * GPU: Regner det rigtigt?
      * CPU vs GPU: Hvor lang tid tager det? Hver kernel og udregningsmæssigt total
   * Skal jeg ikke også lave det her eksperimenter
      * CPU vs GPU: Hvor lang tid tager det rent faktisk totalt? Inkl. bogholderi og up/downloading
      * GPU: Hvor meget af GPU'en udnytter jeg?
   * Generelle spørgsmål om eksperimenter?
      * Skal jeg lave hypoteser?
      * Skal jeg køre det flere gange og finde gennemsnit? For tidsmålinger
* Jeg har skrevet et afnsit om GPU arkitektur (1 side) i starten af kapitlet GPU Offloading for ligesom at kridte banen op. Er det fint?
* Skal jeg bare aflevere på Digital Eksamen?
* Skal vi aftale en vejledning i januar, hvor vi lige snakker om forsvaret?