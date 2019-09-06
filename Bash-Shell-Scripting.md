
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
