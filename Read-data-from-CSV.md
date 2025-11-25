# Read data from CSV in JMeter
* Config Element
  * CSV Data Set Config
  * User Defined Variables (Don't hard code)
  * HTTP Header Manager

## 1. User Defined Variables (Don't hard code)
* Name=`CSV_PATH`
* Value with JavaScript
```
${__javaScript(java.lang.System.getenv("TOKEN_CSV_PATH"),)}
```

## 2. CSV Data Set Config
* Read from file :: `${CSV_PATH}/tokens.csv`
* File encoding = UTF-8
* Variable names
  * TOKEN

## 3. HTTP Header Manager
* Authorization = Bearer ${TOKEN}