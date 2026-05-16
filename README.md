# paquete02-producto.digital
trabajo de herencia y abstraccion 


"""Crea una clase Categoria (nombre, tasa_impuesto).
Crea una clase abstracta Producto con atributos nombre, precio_base y
categoria (objeto Categoria), y métodos abstractos calcular_precio_final()
y mostrar_ficha(). Crea subclases ProductoFisico (agrega peso_kg y suma $5.000 de envío)
 y ProductoDigital (agrega tamanio_mb, sin envío). Cada subclase recibe un objeto Categoria.
Instancia uno de cada tipo y muestra sus fichas completas"""


from abc import ABC, abstractmethod

class Categoria:

    def __init__(self, nombre, tasa_impuesto):
        self.nombre = nombre
        self.tasa_impuesto = tasa_impuesto



    class Producto(ABC):
        def __init__(self, nombre, tasa_impuesto,categoria):
            self.nombre = nombre
            self.tasa_impuesto = tasa_impuesto
            self.categoria = categoria



        @abstractmethod
        def Calcular_precio_final(self):
            pass

        @abstractmethod
        def Mostrar_Ficha(self):
            pass

    class ProductoFisico(producto):
        def __init__(self,nombre,precio_base,categoria,peso_kg):
            super().__init__(nombre,precio_base,categoria)
            self.peso_kg = peso_kg

    class ProductoDigital(Producto):
        def __init__(self,nombre,tasa_impuesto,tamaño_mb):
            self.nombre = nombre
            self.tasa_impuesto = tasa_impuesto
            self.tamaño_mb = tamaño_mb

        def Calcular_precio_final(self):
            impuesto = self.precio_base * (self.tasa_impuesto / 100)

        envio=5000

        return self.precio_base + impuesto + precio


        def Mostrar_Ficha(self):
            print("\n---PRODUCTO FISICO---")
            print("nombre", self.nombre)
            print("precio base", self.tasa_impuesto)
            print("categoria", self.categoria.nombre)
            print("peso", self.peso_kg, "kg")
            print("precio final",  self.Calcular_precio_final())





