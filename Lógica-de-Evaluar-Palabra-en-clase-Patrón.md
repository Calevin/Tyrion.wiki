 TENTATIVO:

```Java
this.indice=0;//Valor inicial

public void evaluar (Palabra p) {

    if (this.LISTA_PALABRAS[this.indice]).validarPresencia( p) {

        this.indice++; //Aumenta para seguir comprobando el patrón
        
        if this.indice > this.LISTA_PALABRAS.largo {//Validar si ya se encontró el patrón completamente

            Tyrion.MAP_PATRONES_ENCONTRADOS.put(p.getIndice(), this);//Se guarda el patrón encontrado con el indice
            this.indice=0; //Se resetea el indice

        }
    } else {
        this.indice=0; //Se resetea
    }
}
```