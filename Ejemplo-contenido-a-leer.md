
### Consulta

| PALABRAS      | TIPO                  | OPCIONAL  |
|:-------------:|-----------------------|:---------:|
| SELECT        | OBLIGATORIO CONSTANTE | NO |
| [ * o COL]    | OBLIGATORIO VARIABLE  | NO |
| FROM          | OBLIGATORIO CONSTANTE | NO |
| [TABLA]       | OBLIGATORIO VARIABLE  | NO |

### Where
 Es un opcional compuesto para la consulta

| PALABRAS      | TIPO                  | OPCIONAL  |
|:-------------:|-----------------------|:---------:|
| WHERE         | OBLIGATORIO CONSTANTE | NO |

### Columna - Valor
 Es un obligatorio n veces del Where con separador = ','

| PALABRAS      | TIPO                  | OPCIONAL  |
|:-------------:|-----------------------|:---------:|
| [COL]         | OBLIGATORIO VARIABLE  | NO |
| =             | OBLIGATORIO VARIABLE  | NO |
| [VALOR]       | OBLIGATORIO VARIABLE  | NO |


***
### Ejemplo Consulta

| Nodo 1  | Nodo 2  | Nodo 3  | Nodo 4  |
|:-------:|:-------:|:-------:|:-------:|
| SELECT  | *       | FROM    | tabla   |
| OBL-CON | OBL-VAR | OBL-CON | OBL-VAR |

### Ejemplo opcional Where

| Nodo 5  | Nodo 6  | Nodo 7  | Nodo 8  |
|:-------:|:-------:|:-------:|:-------:|
| WHERE   | col1    | =       | valor1  |
| OBL-CON | OBL-VAR | OBL-CON | OBL-VAR |

### Separador del opcional para agregarlo n veces

| Nodo 9  |
|:-------:|
| ,       |
| OBL-CON |

### Opcional n veces

| Nodo 10 | Nodo 11 | Nodo 12 |
|:-------:|:-------:|:-------:|
| col1    | =       | valor1  |
| OBL-VAR | OBL-CON | OBL-VAR |

### Finalizador

| Nodo 13 |
|:-------:|
| ;       |
| OBL-CON |