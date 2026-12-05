# Programa-Python_Gerson.ortiz
#Solución en Python al Problema 5: calcular el total de horas semanales por persona y clasificar su jornada laboral.

# Fase 5 - Evaluación Final POA
# Fundamentos de Programación (213022)
# Problema 5: Horas trabajadas por el equipo durante la semana

# Constante con el límite de horas semanales
LIMITE_HORAS = 40


def calcular_y_clasificar(fila):
    """Recibe una fila de la matriz [nombre, lunes, martes, miércoles, jueves, viernes]
    y devuelve el total de horas de la semana y la clasificación de la jornada."""
    total = 0

    # Se empieza en 1 porque la posición 0 es el nombre del recurso
    for i in range(1, len(fila)):
        total = total + fila[i]

    # Lógica de negocio: más de 40 horas es sobretiempo
    if total > LIMITE_HORAS:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estándar"

    return total, clasificacion


# Matriz con 4 recursos: [Nombre, Lunes, Martes, Miércoles, Jueves, Viernes]
matriz = [
    ["Carlos Ramírez", 8, 9, 8, 10, 8],
    ["Laura Gómez", 8, 8, 8, 8, 8],
    ["Andrés Torres", 9, 10, 9, 8, 9],
    ["Marta Pérez", 6, 7, 8, 7, 6],
]

# Programa principal: se muestra el resultado de cada recurso
for fila in matriz:
    total, clasificacion = calcular_y_clasificar(fila)
    print(f"Recurso: {fila[0]:<16} Total horas: {total:<3} Jornada: {clasificacion}")
