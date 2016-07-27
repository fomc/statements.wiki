# Processing of the statements off of the FOMC website and pulling into the repo

* For each year since 1994 (when the first statement was released), visit the FOMC Transcripts page for that year, i.e. [1994](https://www.federalreserve.gov/monetarypolicy/fomchistorical1994.htm) **[Full List](https://github.com/fomc/statements/wiki/FOMC-By-Year)**
  * For each meeting with a statement, i.e. [Feb 4, 1994](https://www.federalreserve.gov/fomc/19940204default.htm) **[Full List](https://github.com/fomc/statements/wiki/FOMC-Statement-List)**
    * Create a file in `statements/` for that release with the naming convention `YYYYMMDD.txt`
    * Paste body of statement copied from FOMC website in plain text and break lines at 80 chars
    * Overwrite `statement.txt` with the contents of that release and commit with a commit message containing the date and link to the FOMC webpage
  * Follow the same process for Implementation Notes, but update `implementation_notes.txt`