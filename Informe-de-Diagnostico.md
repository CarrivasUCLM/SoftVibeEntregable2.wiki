# 1. Evaluación de cambios

***

## 1.1 Análisis de impacto de los cambios

Tras hacer el primer análisis al proyecto de desarrollo, se han detectado varios problemas en el proyecto entre ellos se encuentra un error en el _PMD_ relacionado con el método _loadDAO_ de la clase _Manager_, varios bugs en las clases _Manager_ y _Cliente_, y una gran cantidad de errores en el formato del código.

El cambio mas importante es el error en el _PMD_ debido a que ese error esta producido por su no utilización y este puede afectar a la consistencia del código.

El arreglo de bugs y errores de formato afectan de manera menos influyente en el código.  

## 1.2 Criterio de prioridad

Por lo mencionado anteriormente podemos intuir que lo primero a corregir será el método _loadDAO_, tras ello se intentará arreglar los bugs del código, y por último la correcta formalización del código.

## 1.3 Viabilidad de los cambios

A pesar de que el método _loadDAO_ es el método que mas prioridad se le debe dar a la hora de arreglar este puede que no sea posible hacerlo debido a que aunque no se use ese código de manera directa es necesario para la consistencia del sistema.

Los bugs son algo factible de solucionar debido a la baja cantidad de ellos y que al corregirlos aumenta la robustez del programa.

La formalización del código es algo sencillo de corregir, sin embargo, al haber una gran cantidad estos puede tomar mas tiempo del que disponemos para corregirlos. Por tanto, solo es viable corregir una parte de estos errores.

***
 
# 2. Asignación de Tareas

Una vez analizados los cambios a realizar en el proyecto cada uno de los integrantes se encargaran de realizar una rama de mantenimiento, la cual se basara en corregir todo lo que se pueda las clases mas afectadas por los errores.
* **Mario Cobo:** _Cuenta_
* **Cristina Marugán:** _Tarjeta, Compra_
* **Antonio Rubio:** _Tarjeta Debito, Movimiento Cuenta_
* **Carlos Rivas:** _Cliente, Tarjeta Crédito, Manager_

# 3. Plan de mantenimiento

Esto esta documentado en el apartado de la wiki correspondiente al plan de mantenimiento.

# 4. Registro de cambios 

**Fecha de inicio:** 26/12/2019

**Fecha de finalización:** 27/12/2019

En el _Github_ se puede observar los cambios realizados en el proyecto para la realización del mantenimiento. 