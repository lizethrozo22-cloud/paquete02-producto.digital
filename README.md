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
    def __init__(self, nombre, precio_base, categoria):
        self.nombre = nombre
        self.precio_base = precio_base
        self.categoria = categoria

    @abstractmethod
    def Calcular_precio_final(self):
        pass

    @abstractmethod
    def Mostrar_Ficha(self):
        pass


class ProductoFisico(Producto):
    def __init__(self, nombre, precio_base, categoria, peso_kg):
        super().__init__(nombre, precio_base, categoria)
        self.peso_kg = peso_kg

    def Calcular_precio_final(self):

        impuesto = self.precio_base * self.categoria.tasa_impuesto
        envio = 5000
        return self.precio_base + impuesto + envio

    def Mostrar_Ficha(self):

        print("\n--- PRODUCTO FISICO ---")
        print("Nombre:", self.nombre)
        print("Precio base:", self.precio_base)
        print("Categoria:", self.categoria.nombre)
        print("envio:", 5000)
        print("Peso:", self.peso_kg, "kg")
        print("Precio final:", self.Calcular_precio_final())


class ProductoDigital(Producto):
    def __init__(self, nombre, precio_base, categoria, tamanio_mb):
        super().__init__(nombre, precio_base, categoria)
        self.tamanio_mb = tamanio_mb

    def Calcular_precio_final(self):
        impuesto = self.precio_base * self.categoria.tasa_impuesto
        return self.precio_base + impuesto

    def Mostrar_Ficha(self):

        print("\n--- PRODUCTO DIGITAL ---")
        print("Nombre:", self.nombre)
        print("Precio base:", self.precio_base)
        print("Categoria:", self.categoria.nombre)
        print("Tamaño:", self.tamanio_mb, "MB")
        print("envio:", "sin envio")
        print("Precio final:", self.Calcular_precio_final())


categoria_tecnologia = Categoria("Tecnologia", 0.19)

producto1 = ProductoFisico("Laptop",20000,categoria_tecnologia,2)
producto2 = ProductoDigital("curso diseño grafico",20000,categoria_tecnologia,500)

producto1.Mostrar_Ficha()
producto2.Mostrar_Ficha()
