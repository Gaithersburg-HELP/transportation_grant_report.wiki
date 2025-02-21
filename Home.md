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

ERRATA
Rare error when validating addresses:
```
Error validating address: 200 - 
{"cf-ray":"9153854e9cdab054-ATL",
"ETag":"W/\"4fc6bde0\"",
"Transfer-Encoding":"chunked",
"Server":"cloudflare",
"Connection":"keep-alive",
"Date":"Fri, 21 Feb 2025 03:06:44 GMT",
"Content-Type":"application/json;charset=UTF-8",
"Cache-Control":"max-age=0,must-revalidate",
"Vary":"Origin, Accept-Encoding",
"Expires":"Thu, 01 Jan 1970 00:00:00 GMT",
"Set-Cookie":"BIGipServerf5.http.atlas.app~f5.http.atlas_pool=2533429420.11033.0000; path=/; Httponly; Secure",
"cf-cache-status":"DYNAMIC",
"Content-Encoding":"br",
"X-XSS-Protection":"1; mode=block",
"X-Content-Type-Options":"nosniff"} - 
{"error":{"code":400,"message":"Failed to execute query.","details":[]}}
```