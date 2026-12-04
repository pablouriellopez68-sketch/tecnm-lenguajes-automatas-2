# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Esta sesión me salió sin errores porque junta dos que ya había hecho: la traducción del árbol de la sesión 22 y el plegado de la 28. La diferencia con la 22 es que `traducir` ya no regresa el nombre, sino que lo escribe en un buffer `out`, y ese nombre puede ser un literal (`"6"`), una variable (`"x"`) o un temporal (`"_t0"`).
>
> Lo que tuve que entender es cuándo se emite una línea y cuándo no. Después de traducir los dos hijos, si los dos son números hago la cuenta y solo escribo el resultado en `out`, sin generar instrucción. Lo mismo con las identidades: `x + 0` y `x * 1` se quedan en el lado izquierdo (`a`). Solo cuando no se puede plegar pido un temporal nuevo y escribo la línea.
>
> Con `x + 2 * 3` lo seguí a mano: el `*` recibe `"2"` y `"3"`, los pliega a `"6"` y no emite nada; luego el `+` recibe `"x"` y `"6"`, no puede plegar y emite `_t0 = x + 6`. Y cuando todo el árbol es constante, como `(2 + 3) * (4 + 5)`, no se emite ninguna línea y el resultado es directamente `45`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato de Emisión Lineal Optimizada |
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
Implementa exactamente estas declaraciones de api_sesion30.h, sin alterarlas:

typedef struct Nodo {
    char tipo;
    char op;
    char valor[16];
    struct Nodo *izq;
    struct Nodo *der;
} Nodo;

int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max, char *resultado, int cap);

Reglas del contrato:
- Un subárbol con dos hojas numéricas se pliega a un literal y no emite instrucciones.
- Las identidades x + 0, x * 1 y x * 0 se resuelven sin generar una operación.
- No pliegues una división entre cero: deja que la instrucción llegue al backend.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static int es_num(const char *s, long *v) {
    if (s == NULL || *s == '\0') return 0;
    char *fin;
    long x = strtol(s, &fin, 10);
    if (*fin != '\0') return 0;
    *v = x;
    return 1;
}

/* Traduce n y deja su "nombre" (literal, variable o temporal) en out. */
static void traducir(const Nodo *n, char lineas[][64], int max, int *total, int *temp, char *out, int cap) {
    if (n->tipo != 'B') { snprintf(out, (size_t)cap, "%s", n->valor); return; }
    char a[16], b[16];
    traducir(n->izq, lineas, max, total, temp, a, sizeof a);
    traducir(n->der, lineas, max, total, temp, b, sizeof b);
    long x, y;
    int ca = es_num(a, &x), cb = es_num(b, &y);
    if (ca && cb) {
        if (n->op == '+') { snprintf(out, (size_t)cap, "%ld", x + y); return; }
        if (n->op == '-') { snprintf(out, (size_t)cap, "%ld", x - y); return; }
        if (n->op == '*') { snprintf(out, (size_t)cap, "%ld", x * y); return; }
        if (n->op == '/' && y != 0) { snprintf(out, (size_t)cap, "%ld", x / y); return; }
    }
    if (n->op == '+' && cb && y == 0) { snprintf(out, (size_t)cap, "%s", a); return; }
    if (n->op == '*' && cb && y == 1) { snprintf(out, (size_t)cap, "%s", a); return; }
    if (n->op == '*' && cb && y == 0) { snprintf(out, (size_t)cap, "0"); return; }
    snprintf(out, (size_t)cap, "_t%d", (*temp)++);
    if (*total < max) {
        snprintf(lineas[*total], 64, "%s = %s %c %s", out, a, n->op, b);
        (*total)++;
    }
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max, char *resultado, int cap) {
    if (raiz == NULL || lineas == NULL || resultado == NULL || cap <= 0) return 0;
    int total = 0, temp = 0;
    traducir(raiz, lineas, max, &total, &temp, resultado, cap);
    return total;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(n) en tiempo, con n los nodos del árbol, porque cada nodo se visita una vez en postorden. En memoria es O(h) de pila por la recursión, con h la altura, más los buffers de 16 bytes de cada nivel.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Suite de 5 programas complejos

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA junta la sesión 22 con la 28: traduce el árbol en postorden y, al volver de cada operador, pliega si los dos lados son números y aplica las identidades `x + 0`, `x * 1` y `x * 0`. Un árbol todo constante no emite líneas. Pasa los seis casos. Probé valores grandes, poco espacio y árboles mal formados.

### Hallazgo 1: Plegar números grandes desborda y deja un literal falso

Al plegar `999999999999999 * 999999` la multiplicación se sale de `long`. UBSan lo marca y el resultado es un número que no tiene nada que ver:

```text
ia_sesion30_c.c:31:29: runtime error: signed integer overflow: 999999999999999 * 999999 cannot be represented in type 'long int'
999999999999999 * 999999 -> 0 lineas, resultado "3874820019683212737"
```

### Hallazgo 2: Con poco espacio, el resultado apunta a un temporal que no existe

Con tres operaciones y `max = 2`, la IA escribe dos líneas pero devuelve `_t2` como resultado. La línea que calcula `_t2` nunca se escribió:

```text
3 operaciones con max=2 -> devuelve 2, resultado "_t2"
```

### Hallazgo 3: Un operador sin hijo truena

Igual que en la sesión 22, un nodo `'B'` con `izq` en NULL lee la dirección cero:

```text
ia_sesion30_c.c:22:10: runtime error: member access within null pointer of type 'const struct Nodo'
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Plegar números grandes desborda y deja un literal falso** — si el plegado desborda, no pliego y emito la instrucción normal para que la calcule el programa.

```text
999999999999999 * 999999 -> 1 lineas, resultado "_t0"
```

**Con poco espacio, el resultado apunta a un temporal que no existe** — traduzco a un arreglo temporal y solo copio si todo cabe; si no, devuelvo -1.

```text
3 operaciones con max=2 -> devuelve -1, resultado ""
```

**Un operador sin hijo truena** — antes de traducir valido que cada operador tenga sus dos hijos.

```text
operador sin hijo izquierdo...
-1
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Plegar números grandes desborda y deja un literal falso** | **FALLA** | Pasa | No |
| **Con poco espacio, el resultado apunta a un temporal que no existe** | **FALLA** | Pasa | No |
| **Un operador sin hijo truena** | **CRASH** | Pasa | No |

**Complejidad verificada:** O(n) en tiempo, con n los nodos del árbol, porque cada nodo se visita una vez en postorden. En memoria es O(h) de pila por la recursión, con h la altura, más los buffers de 16 bytes de cada nivel. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Plegar números grandes desborda y deja un literal falso.** *Lo que hice:* si el plegado desborda, no pliego y emito la instrucción normal para que la calcule el programa.
>
> **2. Con poco espacio, el resultado apunta a un temporal que no existe.** *Lo que hice:* traduzco a un arreglo temporal y solo copio si todo cabe; si no, devuelvo -1.
>
> **3. Un operador sin hijo truena.** *Lo que hice:* antes de traducir valido que cada operador tenga sus dos hijos.
>
> **Lo que me llevo.** Esta sesión junta todo el Hito 3, y la IA juntó también los problemas de las sesiones anteriores: el desbordamiento al plegar (28) y las líneas que se cortan sin avisar (22). Ver los mismos errores repetidos me hizo ver que no son detalles: cada vez que se arma una función más grande a partir de otras, hay que volver a revisar los límites.

---
**Firma digital:** pablouriellopez68-sketch