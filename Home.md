# Welcome to the GoogleMap wiki!
Test start with Sanity
1. Go to DB (MySQL) and get URL, API Key, and search address
2. using Rest action get Json from google map and parse lat, lng
3. open browser to google map search lat, lng 
4. make sure result is as expacted (what is in DB)
5. using reports

# classes

## DBAction
### getaInfo (String mycolumn) - getting a desired column and according to this get info from DB
and more DB actions

## GmapRest
### parse - parse json using jobject
### parse2 - parse json using google Gson
### GetJsonLine - connect to mySQL to get URL, API, search, then get Json result as string, return string (that is used in parse)
### getters and setters

## Place
used in GmapRest when using google Gson (content of object used)

## RestTestCurrencyAPI
Full app, get input from user - dollars, caluclare using Rest request and show user result in shekels
using ## USD_IL Class

CurrencyAPI - redundant (old GmapRest)
Helper 
Main - redundant
Response MAp - redundant

