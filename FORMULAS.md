# Formulas

Check if EIN or SSN is formatted correctly in Excel:

```
=IF(OR(AND(LEN(A2)=10, MID(A2,3,1)="-", ISNUMBER(--SUBSTITUTE(A2,"-",""))), AND(LEN(A2)=11, MID(A2,4,1)="-", MID(A2,7,1)="-", ISNUMBER(--SUBSTITUTE(A2,"-","")))), "Valid", "Invalid")
```