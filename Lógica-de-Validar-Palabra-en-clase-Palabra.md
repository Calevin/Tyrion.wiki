TENTATIVO:

### Implementación para Obligatorio Constante

```JAVA
public boolean validarPalabra(Palabra p) {
   return this.valor.equals(p.getValor());
}
```

### Implementación para Obligatorio Variable

```JAVA
public boolean validarPalabra(Palabra p) {
       return this.validarValorRegex(p);
}
```

### Implementación para Opcional
 REVISAR SI USAR RECURSIVIDAD.

 REVISAR COMO AVANZARIA LA BUSQUEDA DESPUES DE ESTE CASO, YA QUE EL INDICE DEL TEXTO AVANZO.
```JAVA
indicePenPatron=0  //al inicio

EVALUAR(indicePenPatron, indicePenTexto)
    IF this.LISTA_PALABRAS[indicePenPatron]==TEXTO[indicePenTexto]
        indicePenPatron++, indicePenTexto++;
    //END IF

    IF indicePenPatron==this.LISTA_PALABRAS.largo //Se llego al final del patrón
        MAP_PATRONES_ENCONTRADOS(indicePenTexto, this) // Se guarda el patrón encontrado
    ELSE //Todavia no se encontro todo el patron
        EVALUAR(indicePenPatron, indicePenTexto); //Llamada recursiva
    //END IF
```