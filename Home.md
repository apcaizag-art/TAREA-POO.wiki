# Definición de la Clase Base (Demuestra Abstracción y Encapsulación)
class Empleado:
    def __init__(self, nombre, salario_base):
        self.nombre = nombre
        # Atributo privado (__): Implementación de Encapsulación
        self.__salario_base = salario_base

    # Método getter para acceder al atributo encapsulado
    def obtener_salario_base(self):
        return self.__salario_base

    # Método que será sobrescrito (Polimorfismo)
    def calcular_pago(self):
        return self.__salario_base

    def __str__(self):
        return f"Empleado: {self.nombre}"

# Clase Derivada: Demuestra Herencia
class EmpleadoVentas(Empleado):
    def __init__(self, nombre, salario_base, comisiones):
        # Uso de super() para heredar de la clase base
        super().__init__(nombre, salario_base)
        self.comisiones = comisiones

    # Sobrescritura de método: Implementación de Polimorfismo
    def calcular_pago(self):
        # Accedemos al salario base mediante el método público de la clase padre
        return self.obtener_salario_base() + self.comisiones

# Clase Derivada: Otro ejemplo de Herencia
class EmpleadoPorHoras(Empleado):
    def __init__(self, nombre, horas_trabajadas, tarifa_hora):
        super().__init__(nombre, 0)  # Salario base es 0 para este tipo
        self.horas_trabajadas = horas_trabajadas
        self.tarifa_hora = tarifa_hora

    # Polimorfismo en acción
    def calcular_pago(self):
        return self.horas_trabajadas * self.tarifa_hora

# --- Ejecución y Demostración de Funcionalidad ---
if __name__ == "__main__":
    # Creación de Instancias (Objetos)
    emp1 = EmpleadoVentas("Ana García", 1500, 400)
    emp2 = EmpleadoPorHoras("Luis Pérez", 40, 15)

    # Lista de empleados para demostrar Polimorfismo en un ciclo
    empleados = [emp1, emp2]

    print("--- Reporte de Pagos ---")
    for e in empleados:
        # El método calcular_pago se comporta distinto según el objeto
        print(f"{e} | Total a pagar: ${e.calcular_pago()}")
