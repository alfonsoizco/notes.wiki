
### UNTIL
```
#!/bin/bash

counter=0

until [ $counter -gt 5 ]
do
  echo Counter: $counter
  ((counter++))
done
```

### WHILE

Leer un fichero linea a linea e imprimir el numero de linea con el total de lineas al final:

```
value=0;
while read line
do
    value=`expr $value + 1`;
    echo $value;
done < "myfile"

echo $value;
```

### ECHO 

Imprimir multiples lineas en un echo

`echo -e "\n\ \n"`

```
echo -e "line1\n\
line2\n\
line2\n"
```

### Refactor your second.sh script like this:
```
func1 {
   fun="$1"
   book="$2"
   printf "func=%s,book=%s\n" "$fun" "$book"
}

func2 {
   fun2="$1"
   book2="$2"
   printf "func2=%s,book2=%s\n" "$fun2" "$book2"
}
```
And then call these functions from script first.sh like this:
```
source ./second.sh
func1 love horror
func2 ball mystery
```
OUTPUT:

func=love,book=horror
func2=ball,book2=mystery