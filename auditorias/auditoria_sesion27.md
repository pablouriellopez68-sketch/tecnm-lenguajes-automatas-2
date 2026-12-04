# Bitácora de Requerimientos y Auditoría IA — Sesión 27
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Indexación de Arreglos en TAC  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Cálculo de desplazamientos base + offset  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Esta sesión me salió sin errores, pero tuve que entender por qué no basta con escribir `A[i]`: en memoria, el elemento `i` empieza en el byte `i * ancho`. Por eso el acceso 1D son dos líneas: primero se calcula el offset (`_t0 = i * 4`) y después se lee en ese offset (`_t1 = A[_t0]`).
>
> Lo que me ayudó con los temporales fue `int t_off = (*temporales)++;`: guarda el número actual y después aumenta el contador, así cada línea tiene un nombre nuevo y nunca se repite.
>
> En 2D lo importante fue el orden: primero `i * filas`, después `+ j` y al final `* ancho`. Así la matriz se "aplana" a una posición y luego se convierte a bytes. Si intercambiara `i` y `j` leería otra celda sin que nadie lo notara. También agregué que el ancho y las filas tengan que ser mayores que cero, porque un elemento de 0 bytes haría que todos los índices lean la misma posición.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Aplanado de direcciones unidimensionales |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO]
Estándar C11 compilado con GCC usando -std=c11 -Wall -Wextra -Werror.
Cualquier advertencia cuenta como error. Solo biblioteca estándar.
El archivo se compila junto con un harness que ya trae main(), así que
no debe incluir main().

[ROL]
Actúa como ingeniero de software de sistemas y compiladores.

[ESPECIFICACIÓN]
Implementa exactamente estas declaraciones de api_sesion27.h, sin alterarlas:

int emitir_acceso(char lineas[][64], int max, const char *base, const char *indice, int ancho, int *temporales);
int emitir_acceso_2d(char lineas[][64], int max, const char *base, const char *i, const char *j, int filas, int ancho, int *temporales);

Reglas del contrato:
- Multiplica siempre el índice por el ancho del elemento antes de usarlo como offset.
- En 2D respeta el orden i * filas + j; intercambiar dimensiones lee otra celda.
- Cada temporal nuevo incrementa *temporales; no repitas nombres.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion27.h"
#include <stdio.h>

int emitir_acceso(char lineas[][64], int max, const char *base, const char *indice, int ancho, int *temporales) {
    if (lineas == NULL || base == NULL || indice == NULL || temporales == NULL || max < 2) return 0;
    int t_off = (*temporales)++;
    int t_val = (*temporales)++;
    snprintf(lineas[0], 64, "_t%d = %s * %d", t_off, indice, ancho);
    snprintf(lineas[1], 64, "_t%d = %s[_t%d]", t_val, base, t_off);
    return 2;
}

int emitir_acceso_2d(char lineas[][64], int max, const char *base, const char *i, const char *j, int filas, int ancho, int *temporales) {
    if (lineas == NULL || base == NULL || i == NULL || j == NULL || temporales == NULL || max < 4) return 0;
    int t0 = (*temporales)++;
    int t1 = (*temporales)++;
    int t2 = (*temporales)++;
    int t3 = (*temporales)++;
    snprintf(lineas[0], 64, "_t%d = %s * %d", t0, i, filas);
    snprintf(lineas[1], 64, "_t%d = _t%d + %s", t1, t0, j);
    snprintf(lineas[2], 64, "_t%d = _t%d * %d", t2, t1, ancho);
    snprintf(lineas[3], 64, "_t%d = %s[_t%d]", t3, base, t2);
    return 4;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(L) en tiempo por los `snprintf`, con L la longitud de los nombres, y O(1) en memoria. El acceso 1D emite 2 líneas y el 2D emite 4.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Arreglos multidimensionales en TAC

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA multiplica el índice por el ancho antes de usarlo como offset, en 2D respeta el orden `i * filas + j` y toma un temporal nuevo por cada línea, así que los nombres nunca se repiten. Pasa los seis casos. Lo que probé son anchos y dimensiones que no tienen sentido, y el contador de temporales en su límite.

### Hallazgo 1: Acepta ancho 0, ancho negativo y 0 filas

Un elemento no puede ocupar 0 ni -4 bytes, y una matriz no puede tener 0 filas. La IA emite las instrucciones de todos modos. Con ancho 0, cualquier índice cae en el offset 0, así que `A[5]` lee lo mismo que `A[0]`:

```text
ancho 0 -> 2 lineas: "_t0 = i * 0" / "_t1 = A[_t0]"
ancho -4 -> 2 lineas: "_t0 = i * -4"
2D con filas 0 -> 4 lineas: "_t0 = i * 0"
```

### Hallazgo 2: El contador de temporales se desborda

Con el contador en `INT_MAX`, el `(*temporales)++` desborda. UBSan lo marca y el segundo temporal sale con nombre negativo:

```text
ia_sesion27_c.c:11:30: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
temporales en INT_MAX -> "_t2147483647 = i * 4" / "_t-2147483648 = A[_t2147483647]"
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Acepta ancho 0, ancho negativo y 0 filas** — si `ancho` o `filas` no son positivos, no emito nada y devuelvo 0.

```text
ancho 0 -> 0 lineas
ancho -4 -> 0 lineas
2D con filas 0 -> 0 lineas
```

**El contador de temporales se desborda** — antes de emitir reservo todos los temporales que necesito; si no alcanzan, no emito nada.

```text
temporales en INT_MAX -> "" / ""
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Acepta ancho 0, ancho negativo y 0 filas** | **FALLA** | Pasa | No |
| **El contador de temporales se desborda** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(L) en tiempo por los `snprintf`, con L la longitud de los nombres, y O(1) en memoria. El acceso 1D emite 2 líneas y el 2D emite 4. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Acepta ancho 0, ancho negativo y 0 filas.** *Lo que hice:* si `ancho` o `filas` no son positivos, no emito nada y devuelvo 0.
>
> **2. El contador de temporales se desborda.** *Lo que hice:* antes de emitir reservo todos los temporales que necesito; si no alcanzan, no emito nada.
>
> **Lo que me llevo.** El cálculo del offset de la IA es correcto, incluido el orden de las dimensiones en 2D, que es lo que pide la sesión. Lo que no revisó es que los datos tengan sentido: un ancho de 0 genera código que compila y corre, pero lee siempre la misma celda. Ese tipo de error es el peor en un compilador, porque no truena: el programa simplemente da resultados equivocados.

---
**Firma digital:** pablouriellopez68-sketch