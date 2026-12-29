# jnr-jenner-analytics-part-II-advanced-macro-question-and-answer-lookups
Jenner Analytics part II advanced macro macro question and answer lookups
    /*--- save program here
    c:/utl/jnr-jenner-analytics-part-II-advanced-macro-question-and-answer-lookups.sas
    ---*/

    Jenner Analytics part II advanced macro macro question and answer lookups

    Too l9ong to post; see
    https://tinyurl.com/duyw82b
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-II-advanced-macro-question-and-answer-lookups

    Create question and answer lookups using macro variables.
    Sometimes called distionary lookups.

    CONTENTS

      A  Load macro variables question and answer 
      B  Display macro variable symbol table
      C  Use macro variable question to lookup answer
      
    /********************************************************************************/
    /* A  Load macro variables question and answer                                  */
    /********************************************************************************/
      
    data state_facts;
      infile cards dlm=',' truncover;
      informat ny_question ny_answer $32.;
      input ny_question ny_answer;
      call symputx(ny_question,ny_answer);
    cards4;
    NY_Population,20 Million
    NY_Capital,Albany
    NY_Largest_City,New York City
    NY_Statehood,July 26 1788
    NY_Highest_point,Mount Marcy 5344 ft
    ;;;;
    run;

    proc print data=state_facts width=min;
    run;

    /*---
    LIST: 29DEC2026:12:00:21
    The Jenner System

    Obs    NY_QUESTION         NY_ANSWER

     1     NY_Population       20 Million
     2     NY_Capital          Albany
     3     NY_Largest_City     New York City
     4     NY_Statehood        July 26 1788
     5     NY_Highest_point    Mount Marcy 5344 ft
    ---*/


    /********************************************************************************/
    /* B  Display macro variable symbol table                                       */
    /********************************************************************************/
      
    %put _user_;

    /*---
    GLOBAL NY_CAPITAL       Albany
    GLOBAL NY_HIGHEST_POINT Mount Marcy 5344 ft
    GLOBAL NY_LARGEST_CITY  New York City
    GLOBAL NY_POPULATION    20 Million
    GLOBAL NY_STATEHOOD     July 26 1788
    ---*/

    /********************************************************************************/
    /* C  Use macro variable question to lookup answer                              */
    /********************************************************************************/
     
    %put &=NY_CAPITAL      ; * NY_CAPITAL      = Albany             ; 
    %put &=NY_HIGHEST_POINT; * NY_HIGHEST_POINT= Mount Marcy 5344 ft;
    %put &=NY_LARGEST_CITY ; * NY_LARGEST_CITY = New York City      ;
    %put &=NY_POPULATION   ; * NY_POPULATION   = 20 Million         ;
    %put &=NY_STATEHOOD    ; * NY_STATEHOOD    = July 26 1788       ;
     
    /*--- END ---*/
    
