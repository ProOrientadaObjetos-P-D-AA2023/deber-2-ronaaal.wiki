## ¿Qué es un Objeto?

Un objeto en Python es una forma ordenada de agrupar datos (los atributos) y operaciones a utilizar sobre esos datos (los métodos). En Python todo gira en torno al concepto de "objeto", es la abstracción de Python para representar datos. Todo dato en Python es representado por objetos o por relaciones entre ellos. 

Los objetos tienen estado y comportamiento. Los valores que tengan los atributos de una instancia determinan el estado actual de esa instancia, y los métodos definidos en una clase determinan cómo se va a comportar ese objeto.

![](https://aprendepython.es/_images/bike-object.jpg)

En python, el código sería más o menos de esta forma:

class Bicicleta:
```
   def __init__(self, marca, modelo, anio, kilometraje):

      - self.marca = marca
      - self.modelo = modelo
      - self.anio = anio
      - self.kilometraje = kilometraje

   mi_bicicleta = Bicicleta("Trek", "Fuel EX 5", 2020, 1450.5)

      // 'mi_bicicleta' se respresenta como una variable.

      // Invocar el método cambiar_color para cambiar el color de la bicicleta

   mi_bicicleta.cambiar_color("Azul")

      // Presentar la bicicleta usando el método `__str__`

   print(mi_bicicleta)
```

Un objeto representa una instancia única de alguna entidad a través de los valores de sus atributos y puede interactuar con otros objetos o consigo mismo a través de sus métodos.


> - Qué es un objeto. (s/f). Uniwebsidad.com. Recuperado el 13 de mayo de 2023, de https://uniwebsidad.com/libros/algoritmos-python/capitulo-14/que-es-un-objeto
> - Objetos y Clases. (s/f). Aprende Python. Recuperado el 13 de mayo de 2023, de https://aprendepython.es/core/modularity/oop/




