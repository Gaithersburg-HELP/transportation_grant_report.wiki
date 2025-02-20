Welcome to the Transportation Grant Report wiki!

DEPLOY TODO
* runAllTests, testMaximumValidation
* Update version number
* eslint, prettier
* npm-check-updates https://stackoverflow.com/questions/16073603/how-can-i-update-each-dependency-in-package-json-to-the-latest-version
* update QUnit
* hide TESTS sheet
* copy over to templates folder
* download as .xlsx, upload to github
* 2024 Fund per quarter: City: $1,250.00 County: $2,291.50

SPREADSHEET DIFF FORMULA 
when using Excel Spreadsheet Compare, export diff into XLS then Autofill this formula in a new column
this formula will output TRUE if the diff is actually identical or if the diff is a meaningless currency diff e.g. $10.00 = $10
* =OR(C3=D3,AND((LEFT(C3,(FIND(" ",C3)-1))=LEFT(D3,(FIND(" ",D3)-1))),LEFT(C3,1)="$"))

TODO: 
* don't override changes to database after modifying yes/discard