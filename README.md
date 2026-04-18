# UTN-TUPaDProgramacion1
# Este es el ej1 de la practica de ciclos
nombre = input("ingrese su nombre ")

while not nombre.isalpha():
    print("ERROR nombre invalido ")
    nombre = input("ingrese otro nombre (solo letras)" )

cant_productos = input("ingrese la cantidad de productos ")

while not cant_productos.isdigit():
    print("ERROR numero invalido")
    cant_productos = input("ingrese nuevamente la cantidad de productos")

cant_productos = int(cant_productos)

print("nombre de cliente: " ,nombre,)
print("cantidad de productos: " ,cant_productos,)

total_precio = 0
total_desc = 0

for i in range(cant_productos):
    precio = input("ingrese el precio del producto ")
    
    while not precio.isdigit():
        print("ese no es un precio valido (numero entero) ")
        precio = input("ingrese el precio del producto")
    descuento = input("ingrese s si tiene descuento o n si no lo tiene")
    
    precio = int(precio)
    total_precio += precio
    while descuento not in ["s", "S", "n", "N"]:
        print("ERROR debe ingresar s/n")
        descuento = input("ingrese si tiene descuento s/n")
    
    if descuento == "s" or descuento == "S":
        precio_descuento = precio * 0.9
    if descuento == "n" or descuento == "N":
        precio_descuento = precio
        precio_descuento = int(precio_descuento)
    
    total_desc += precio_descuento
    ahorro = total_precio - total_desc
    print("producto nº ", (i +1)  , "precio: ", precio , "precio con descuento ", precio_descuento)

print("total sin descuento: ",total_precio)
print("total con descuentos: ",total_desc)
print("total del ahorro: ", ahorro)