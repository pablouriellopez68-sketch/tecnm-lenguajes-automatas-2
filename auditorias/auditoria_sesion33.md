# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> En `ranuras_derrame` me equivoqué varias veces en la misma línea. Primero puse un `0` entre `vivas` y `registros` en lugar de un operador, y luego puse `>`, que regresa una comparación (1 o 0) y no cuántos sobran. Ahí entendí la diferencia: en el `if` uso `>` para preguntar *si* sobran, y en el `return` uso `-` para calcular *cuántos* sobran. También copié por error una línea de la versión de la IA que usaba una variable `sobran` que en mi función no existía; la cambié por `return 0`, porque si llega ahí es que todos caben. Además rechazo cantidades negativas con -1.
>
> `victima_desalojo` me salió a la primera: es una búsqueda del máximo, donde `mejor` empieza en 0 y se actualiza cada vez que encuentro un próximo uso más lejano. Lo que tuve que pensar fue el empate. Si uso `>=`, en `{2, 2, 2}` terminaría en el índice 2; con `>` estricto, `mejor` se queda en 0, que es el índice menor como pide el contrato.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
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
Implementa exactamente estas declaraciones de api_sesion33.h, sin alterarlas:

int ranuras_derrame(int vivas, int registros);
int victima_desalojo(const int *proximos, int n);

Reglas del contrato:
- Si los valores vivos caben en los registros, no se reserva ninguna ranura.
- La víctima del desalojo es el valor con el próximo uso más lejano; ante empate gana el índice menor.
- Un arreglo vacío o NULL no tiene víctima: se responde con -1.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion33.h"
#include <stddef.h>   /* agregado: la primera respuesta no compilaba sin el */

int ranuras_derrame(int vivas, int registros) {
    int sobran = vivas - registros;
    return sobran > 0 ? sobran : 0;
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) return -1;
    int mejor = 0;
    for (int i = 1; i < n; i++)
        if (proximos[i] > proximos[mejor]) mejor = i;
    return mejor;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(1) para `ranuras_derrame` y O(n) para `victima_desalojo`, que recorre el arreglo una vez. Memoria O(1).

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La primera respuesta de la IA **no compilaba**: usaba `NULL` sin incluir ninguna cabecera que lo definiera. Con `-Werror` el harness ni siquiera arrancaba. Le agregué `#include <stddef.h>` (está marcado en el código) y con eso pasa los seis casos. La lógica es correcta: solo derrama lo que no cabe y elige el próximo uso más lejano, con empate para el índice menor.

### Hallazgo 1: La primera respuesta no compilaba

La IA escribió `proximos == NULL`, pero el archivo solo incluye `api_sesion33.h`, que no trae `NULL`. El compilador lo rechaza:

```text
ia_original.c:14:21: error: 'NULL' undeclared (first use in this function)
```

### Hallazgo 2: Registros negativos inventan ranuras

Con `registros = -2`, la IA calcula `3 - (-2) = 5` ranuras de derrame. Un número negativo de registros no tiene sentido, y con `INT_MAX` la resta desborda:

```text
ranuras_derrame(3, -2) -> 5
ia_sesion33_c.c:10:9: runtime error: signed integer overflow: 2147483647 - -1 cannot be represented in type 'int'
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**La primera respuesta no compilaba** — agregué `#include <stddef.h>`, que es donde se define `NULL`.

```text
RESULTADO: 6/6 pruebas superadas
```

**Registros negativos inventan ranuras** — cantidades negativas devuelven -1; con las dos positivas la resta ya no puede desbordar.

```text
ranuras_derrame(3, -2) -> -1
ranuras_derrame(INT_MAX, -1) -> -1
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **La primera respuesta no compilaba** | **FALLA** | Pasa | No |
| **Registros negativos inventan ranuras** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(1) para `ranuras_derrame` y O(n) para `victima_desalojo`, que recorre el arreglo una vez. Memoria O(1). Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. La primera respuesta no compilaba.** *Lo que hice:* agregué `#include <stddef.h>`, que es donde se define `NULL`.
>
> **2. Registros negativos inventan ranuras.** *Lo que hice:* cantidades negativas devuelven -1; con las dos positivas la resta ya no puede desbordar.
>
> **Lo que me llevo.** El hallazgo más importante no fue de lógica sino que el código ni compilaba. Es la primera vez en todo el curso que me pasa con la IA, y me sirvió para no dar por hecho que lo que devuelve funciona: hay que compilarlo con las mismas opciones que el harness antes de confiar en él.

---
**Firma digital:** pablouriellopez68-sketch