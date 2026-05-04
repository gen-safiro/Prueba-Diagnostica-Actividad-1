# Problema 1 — Triángulo de Pascal / Polinomio (x+1)^n

## Descripción

Este problema implementa el **Triángulo de Pascal** para obtener los coeficientes del polinomio **(x+1)^n**, evaluarlo en un valor `x` dado y medir el tiempo de ejecución. La solución está implementada en **dos lenguajes** para comparar rendimiento:

|   Lenguaje    |           Archivo                          |
|---------------|--------------------------------------------|
| C++           | `Problema1.cpp`                            |
| Python        | `Problema1-Python` (ejecutar como `.py`)   |

Ambos programas:
- Solicitan al usuario el valor de `n` (tamaño del triángulo) y `x` (valor a evaluar)
- Muestran el Triángulo de Pascal completo
- Muestran los coeficientes de (x+1)^n
- Evalúan el polinomio paso a paso
- Miden y muestran el tiempo de ejecución
- Guardan los resultados en `resultado.txt`

---

## Requisitos e instalación

### C++ — MinGW (compilador para Windows)

1. Descarga MinGW desde: https://sourceforge.net/projects/mingw-w64/
2. Durante la instalación selecciona la arquitectura `x86_64`
3. Agrega MinGW al PATH del sistema:
   - Panel de control → Sistema → Variables de entorno
   - En `Path` agrega la ruta, por ejemplo: `C:\mingw64\bin`
4. Verifica la instalación abriendo una terminal y ejecutando:
   ```
   g++ --version
   ```

> En Visual Studio Code instala la extensión **C/C++** de Microsoft y **C/C++ Extension Pack**.

---

### Python

1. Descarga Python desde: https://www.python.org/downloads/
2. Durante la instalación marca la opción **"Add Python to PATH"**
3. Verifica la instalación:
   ```
   python --version
   ```

> En Visual Studio Code instala la extensión **Python** de Microsoft.

---

## Cómo ejecutar

### C++

**Compilar y ejecutar desde la terminal:**
```bash
g++ Problema1.cpp -o Problema1
./Problema1
```

**En Visual Studio Code:**
- Abre `Problema1.cpp`
- Presiona `Ctrl + Shift + B` para compilar (o usa el botón ▶ Run)
- Ingresa los valores de `n` y `x` en la terminal integrada

---

### Python

**Ejecutar desde la terminal:**
```bash
python Problema1-Python.py
```

**En Visual Studio Code:**
- Abre el archivo Python
- Presiona `F5` o el botón ▶ Run Python File
- Ingresa los valores de `n` y `x` en la terminal integrada

---

## Ejemplo de uso

```
Ingrese el tamano del triangulo (n >= 0): 5
Ingrese el valor de x para evaluar f(x): 2

--- Triangulo de Pascal ---
  (n=0): 1
  (n=1): 1  1
  (n=2): 1  2  1
  (n=3): 1  3  3  1
  (n=4): 1  4  6  4  1
  (n=5): 1  5  10  10  5  1

--- Coeficientes de (x+1)^5 ---
  [ 1,  5,  10,  10,  5,  1 ]

  f(2) = 243
  Tiempo de ejecucion: 0.000012 segundos
```

---

## Comparación de tiempos — C++ vs Python

| Aspecto | C++ | Python |
|---|---|---|
| Velocidad de ejecución | ✅ Más rápido (código compilado) | Más lento (interpretado) |
| Medición de tiempo | `clock()` de `<ctime>` | `time.time()` del módulo `time` |
| Gestión de memoria | Manual (`new` / `delete`) | Automática (garbage collector) |
| Facilidad de escritura | Más verboso | Más conciso y legible |
| Portabilidad | Requiere compilar por SO | Ejecuta directo en cualquier SO con Python |

> **Conclusión:** C++ supera a Python en velocidad de cómputo puro gracias a la compilación nativa, pero Python es más sencillo de escribir y no requiere paso de compilación. Para `n` pequeños la diferencia es imperceptible; con valores grandes de `n` C++ muestra una ventaja notable.

---

## Archivos generados

- `resultado.txt` — Se crea automáticamente al ejecutar cualquiera de los dos programas. Contiene los coeficientes, el resultado de la evaluación y el tiempo de ejecución de cada lenguaje ejecutado.