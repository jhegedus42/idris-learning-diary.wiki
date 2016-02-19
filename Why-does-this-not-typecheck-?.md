```
data D = A|B

g:D->Type
g A =  String
g B =  Nat


f: (d:D)-> g d 
f A=  "bla"
f B=  1
  where 
    h: g d
    h=2
```
  