# actividad-evaluable-xpath

## Título de la actividad.
Crearás un catálogo XML de libros actuales y utilizarás XPath para consultar su información.

Todos realizaréis la misma temática general, pero podrás personalizar el catálogo escogiendo libros y géneros que te interesen. Puedes incluir fantasía, misterio, terror, ciencia ficción, romance, novela histórica, thriller, juvenil, manga, ensayo u otros géneros.

Los libros deben ser reales y relativamente actuales. Utiliza preferentemente obras publicadas desde 2015 y comprueba que los datos incluidos sean coherentes.

## Explicación breve del catálogo y de los géneros elegidos.
El catálogo tiene 11 libros. De dos mangas que me gustan muchisimo y Uzumaki que lo añadi al ver que necesitaba un manga sin saga.

Los generos son Shonen,aventuras,drama,comedia,terror psicologico,accion,terror,misterio

## Árbol simplificado de la estructura XML.
```
biblioteca
└── libro 
    ├── @id
    ├── @disponible
    ├── titulo
    ├── autor
    │   ├── nombre
    │   └── nacionalidad
    ├── anio_publicacion
    ├── generos
    │   └── genero 
    ├── editorial
    ├── formatos
    │   └── formato
    ├── precio
    │   └── @moneda
    ├── valoracion
    └── saga 
```


Enlace al código completo de biblioteca.xml.
[Archivo .xml de la biblioteca](biblioteca.xml)


## **Primera consulta:**
**XPath:**

```xpath
xmllint --xpath "/biblioteca" biblioteca.xml
```

```
<biblioteca actualizado="true">
    <!--dragon ball -->
    <libro id="L001" disponible="true">
        <titulo>Dragon ball 21</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1984</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Aventuras</genero>
            <genero>Comedia</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Dragon ball</saga>
    </libro>

    <libro id="L002" disponible="true">
        <titulo>Dragon Ball 28 - La derrota de Freezer</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1991</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Freezer</saga>
    </libro>

    <libro id="L003" disponible="true">
        <titulo>Dragon Ball 35 - Gohan Super Saiyan 2</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1993</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Cell</saga>
    </libro>

    <libro id="L004" disponible="true">
        <titulo>Dragon Ball 36 - La derrota de Cell</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1993</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Drama</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Cell</saga>
    </libro>

    <libro id="L005" disponible="true">
        <titulo>Dragon Ball 40 - Goku Super Saiyan 3</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1995</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Fantasia</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Majin Buu</saga>
    </libro>

    <libro id="L006" disponible="true">
        <titulo>Dragon Ball 42 - El final de Majin Buu</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1995</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Majin Buu</saga>
    </libro>

    <!-- Naruto -->

    <libro id="L007" disponible="false">
        <titulo>Naruto 21 - La persecucion de Sasuke</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2004</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Rescate de Sasuke</saga>
    </libro>

    <libro id="L008" disponible="true">
        <titulo>Naruto 43 - El combate contra Itachi</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2008</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Drama</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Itachi</saga>
    </libro>

    <libro id="L009" disponible="false">
        <titulo>Naruto 46 - El Shinra Tensei</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2009</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Pain</saga>
    </libro>

    <libro id="L010" disponible="true">
        <titulo>Naruto 48 - La derrota de Pain</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2009</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Drama</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Pain</saga>
    </libro>
</biblioteca>
```



## **Segunda consulta:**



```
xmllint --xpath "/biblioteca/libro" biblioteca.xml
```

```
<libro id="L001" disponible="true">
        <titulo>Dragon ball 21</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1984</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Aventuras</genero>
            <genero>Comedia</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Dragon ball</saga>
    </libro>
<libro id="L002" disponible="true">
        <titulo>Dragon Ball 28 - La derrota de Freezer</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1991</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Freezer</saga>
    </libro>
<libro id="L003" disponible="true">
        <titulo>Dragon Ball 35 - Gohan Super Saiyan 2</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1993</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Cell</saga>
    </libro>
<libro id="L004" disponible="true">
        <titulo>Dragon Ball 36 - La derrota de Cell</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1993</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Drama</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Cell</saga>
    </libro>
<libro id="L005" disponible="true">
        <titulo>Dragon Ball 40 - Goku Super Saiyan 3</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1995</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Fantasia</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Majin Buu</saga>
    </libro>
<libro id="L006" disponible="true">
        <titulo>Dragon Ball 42 - El final de Majin Buu</titulo>
        <autor>
            <nombre>Akira Toriyama</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>1995</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">11.99</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Majin Buu</saga>
    </libro>
<libro id="L007" disponible="false">
        <titulo>Naruto 21 - La persecucion de Sasuke</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2004</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Rescate de Sasuke</saga>
    </libro>
<libro id="L008" disponible="true">
        <titulo>Naruto 43 - El combate contra Itachi</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2008</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Drama</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Itachi</saga>
    </libro>
<libro id="L009" disponible="false">
        <titulo>Naruto 46 - El Shinra Tensei</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2009</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Aventuras</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Pain</saga>
    </libro>
<libro id="L010" disponible="true">
        <titulo>Naruto 48 - La derrota de Pain</titulo>
        <autor>
            <nombre>Masashi Kishimoto</nombre>
            <nacionalidad>Japones</nacionalidad>
        </autor>
        <anio_publicacion>2009</anio_publicacion>
        <generos>
            <genero>Shonen</genero>
            <genero>Accion</genero>
            <genero>Drama</genero>
        </generos>
        <editorial>Shūeisha</editorial>
        <formatos>
            <formato>Tapa blanda</formato>
            <formato>Tapa dura</formato>
        </formatos>
        <precio moneda="EUR">8.50</precio>
        <valoracion>10/10</valoracion>
        <saga>Saga de Pain</saga>
    </libro>
```
**consulta 3:**

![img](img/3.png)

**consulta 4:**

![img](img/4.png)

**consulta 5:**

![img](img/5.png)

**Consulta 6:**

![img](img/6.png)

**Consulta 7:**

![img](img/7.png)

**Consulta 8:**

![img](img/8.png)

**Consulta 9:**

Comentar que lo hice de 2008 por que el manga mas viejo que tenia era del 2009 pero el resultado es el mimso realmente

![img](img/9.png)

**Consulta 10:**

![img](img/10.png)

**Consulta 11:**

![img](img/11.png)


**Consulta 12:**

![img](img/12.png)

**Consulta 13:**

![img](img/13.png)

**Consulta 14:**

![img](img/14.png)

**Consulta 15:**

![img](img/15.png)

**Consulta 16:**

![img](img/16.png)


**Consulta 17:**

![img](img/17.png)

**Consulta 18:**

![img](img/18.png)

**Consulta 19:**

![img](img/19.png)

**Consulta 20:**

![img](img/20.png)

## ERRORES:

La mayor dificultad que tuve fue que en visual studio code de mi pc no reconocia el xmllint por algun motivo y que la maquina me va lentisima en casa,de demas todo muy bien.