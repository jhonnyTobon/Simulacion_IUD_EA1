
# 🎲 Simulación automática de Yahtzee en Python

Este proyecto implementa una versión automática del juego **Yahtzee** en Python. Los jugadores se simulan de forma automática: lanzan dados, bloquean algunos, relanzan y eligen categorías según las reglas oficiales del juego.  

---

## 📌 Características principales

- **Lanzamiento de dados:**  
  Cada dado se genera con `random.randint(1,6)`, lo que asegura una distribución uniforme (todas las caras tienen la misma probabilidad).  

- **Bloqueo de dados:**  
  Se define un arreglo `bloqueados = [False]*5` al inicio de cada turno.  
  - `False` → el dado está libre y puede relanzarse.  
  - `True` → el dado está bloqueado y conserva su valor.  
  Los bloqueos se actualizan **uno por uno** en cada relanzamiento.  

- **Relanzamientos automáticos:**  
  Cada jugador puede relanzar hasta 2 veces.  
  - Si los 5 dados están bloqueados (`all(bloqueados) == True`), el turno termina inmediatamente.  
  - Solo los dados con `False` se vuelven a lanzar, los bloqueados mantienen su valor.  

- **Categorías oficiales:**  
  Se implementan las 13 categorías de Yahtzee:  
  ```
  Unos, Doses, Treses, Cuatros, Cincos, Seises,
  Trío, Póker, Full House, Escalera pequeña,
  Escalera grande, Yahtzee, Chance
  ```
  Cada categoría se puntúa según las reglas oficiales.  

- **Tablero visual:**  
  Se utiliza la librería `tabulate` para mostrar un tablero en formato tabla, con las categorías en filas y los jugadores en columnas.  

- **Final del juego:**  
  Tras 13 rondas, se suman los puntajes de cada jugador y se anuncia el ganador.  

---

## 📂 Estructura del código

1. **Funciones básicas**  
   - `lanzar_dados(n=5)`: genera los valores de los dados.  
   - `mostrar_dados(dados, bloqueados)`: imprime los valores y el estado de bloqueos.  

2. **Evaluación de categorías**  
   - `puntuar_categoria(categoria, dados)`: calcula el puntaje según la categoría elegida.  

3. **Tablero y jugadores**  
   - `inicializar_tablero(jugadores)`: crea el tablero vacío.  
   - `mostrar_tablero(tablero)`: imprime el tablero con `tabulate`.  

4. **Juego principal**  
   - `jugar_yahtzee(jugadores)`: controla las rondas, relanzamientos, bloqueos y asignación de categorías.  
   - Incluye la condición para terminar el turno si todos los dados están bloqueados.  

---

## 🚀 Ejecución
para ejecutar el juego como .ipynb descarga el cuaderno y abrelo en google colab o accede a este link:  https://colab.research.google.com/drive/1Ws0Z0oDtk76J1Bm3bBeVNKr2YkTrhFe-?usp=sharing

Para ejecutar el juego como python debes cambiar la extension a .py:  

```bash
python yahtzee.py
```

El programa pedirá los nombres de los jugadores separados por coma y simulará automáticamente la partida.  

---

## 📊 Ejemplo de salida

```
=== Ronda 1 ===

Turno de Jhonny
Dados: [2, 5, 3, 6, 1]
Bloqueados: [False, False, False, False, False]
Bloqueos actualizados: [True, False, False, True, False]
Relanzamiento automático (índices bloqueados: [0, 3])
Dados: [2, 5, 4, 6, 2]
Bloqueados: [True, False, False, True, False]
Categoría elegida automáticamente: Trío → 13 puntos
```

---

