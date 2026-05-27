def espacioSeparador():
    print("")
    print("---------------------------------------------------------")
    print("")
    
class Pantalla:
    
    def __init__ (self, marca, tamaño, precio):
        self.marca = marca
        self.tamaño = tamaño
        self.precio = precio
        
    def seleccionar_Pantalla(self):
        print("Seleccionaste la pantalla:")
        print(f"Marca {self.marca}")
        print(f"Tamaño {self.tamaño}")
        print(f"Precio {self.precio}")

    def aplicar_Descuento(self,descuento): #el descuento es en decimal simulando porcentaje
        print(f"La pantalla {self.marca} de {self.tamaño}")
        print(f"Tiene un precio de: {self.precio}, pero con un descuento del {descuento*100}%.")
        print(f"El precio actual real es de: {self.precio * (1 - descuento)}")
        
    def aumentar_Precio(self,aumento):
        print(f"con el aumento el nuevo precio es de {self.precio + aumento}")
        self.precio = self.precio + aumento

    def esta_Cara(self):
        if self.precio >= 4500:
            print(f"la pantalla {self.marca} esta muy cara")
        elif self.precio <= 2500:
            print(f"la pantalla {self.marca} esta barata")
        else:
            print("la pantalla tiene un precio regular")
    
    def factura_Venta(self,comprador):
        IVA = 0.16 #16% es el iva normalmente en mexico
        ivaPagar=self.precio * IVA

        print("---------------------------------------------------------")
        print("                  FACTURA DE VENTA")
        print("---------------------------------------------------------")
        print("          Empresa emisora: SotoR, S.A de C.V.")
        print(f"                 Cliente: {comprador}")
        print("---------------------------------------------------------")
        print(f"Producto: Pantalla {self.marca} de {self.tamaño} precio ${self.precio:,.2f}")
        print("---------------------------------------------------------")
        print(f"SubTotal:                                     {self.precio:,.2f}")
        print(f"IVA:                                          {ivaPagar:,.2f}")
        print(f"Total:                                        {self.precio + ivaPagar:,.2f}")
        print("---------------------------------------------------------")



pantalla1 = Pantalla("LG","32 pulgadas",3000)
pantalla2 = Pantalla("SAMSUNG","32 pulgadas",4500)
pantalla3 = Pantalla("SONY", "40 pulgadas", 5200)
pantalla4 = Pantalla("HISENSE", "50 pulgadas", 6800)
pantalla5 = Pantalla("TCL", "50 pulgadas", 7500)

pantalla1.seleccionar_Pantalla()
espacioSeparador()
Pantalla.aplicar_Descuento(pantalla1, 0.15)
espacioSeparador()
Pantalla.aumentar_Precio(pantalla1,1000)
espacioSeparador()
pantalla1.seleccionar_Pantalla()
espacioSeparador()
pantalla4.esta_Cara()
espacioSeparador()
pantalla5.factura_Venta("Carlos Sanchez")
