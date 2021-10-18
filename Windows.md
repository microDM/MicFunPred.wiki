**Dependencies**


* **NCBI-BLAST**

    Window executable of NCBI-BLAST can be found at [ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/). Download the executable install the program.

    Then add NCBI-BLAST to system PATH variable. Follow these links in case you don't know how to do it. [Link1](http://etutorials.org/Misc/blast/Part+IV+Industrial-Strength+BLAST/Chapter+10.+Installation+and+Command-Line+Tutorial/10.1+NCBI-BLAST+Installation/) and [Link2]( https://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/)

* **GLPK-utils**
    
    Similarly to NCBI, you have to download and install GLPK-utils on windows from [http://winglpk.sourceforge.net/](http://winglpk.sourceforge.net/).

**Installing MicFunPred**

* Install from source
    ```
    git clone git@github.com:microDM/MicFunPred.git
    cd MicFunPred
    python setup.py install
    ```