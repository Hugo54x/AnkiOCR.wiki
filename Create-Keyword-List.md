# Create Keyword List

Creating your own Keyword Lists is very easy. 

## Pre-requisites

- Excel or Libre Office Calc or other Programs, wich can safe files with a diffrent encoding

## Get started

- Write every keyword in a row
- When finished, export the file a as `{pytesseract-language-code}.csv` and with the encoding `utf-16`
- Put the file in the `keywords` folder

## FAQ

Q: Why I need `utf-16`-Encoding?

A: Because of special characters like `'ä'` wich are not present in the `ASCII` code