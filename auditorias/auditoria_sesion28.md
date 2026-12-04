# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Esta sesión me salió sin errores, pero tuve que aprender `strtol`, que convierte texto a número y deja un puntero `fin` donde se detuvo. Si después del número todavía queda texto, como en `"12abc"`, no cuenta como entero. Además reviso que el texto empiece con un dígito o con `-`, porque `strtol` también acepta espacios y un `+` al inicio, y el contrato pide enteros completos sin prefijos.
>
> El orden de `plegar` fue lo que más pensé: primero, si los dos operandos son números, hago la cuenta; luego reviso las identidades (`x + 0` y `x * 1` se quedan en `x`, y `x * 0` es `0`); y si nada aplica, dejo la instrucción igual.
>
> Lo más importante fue la división: nunca se pliega si el divisor es 0, porque el compilador tronaría al intentar hacer la cuenta. También aprendí que `LONG_MIN / -1` truena igual, porque el resultado no cabe en un `long`. Para revisarlo necesité `#include <limits.h>`. La versión de la IA no revisa este caso.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reducción estática en compilación |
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
Implementa exactamente estas declaraciones de api_sesion28.h, sin alterarlas:

void plegar(char *dst, int cap, const char *res, const char *op, const char *a, const char *b);

Reglas del contrato:
- Solo pliega cuando ambos operandos son enteros completos; nada de prefijos ni texto sobrante.
- x + 0 y x * 1 se reducen a x; x * 0 se reduce a 0.
- Si el divisor es cero, no pliegues: deja la instrucción original y no provoques una excepción.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion28.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static int es_entero(const char *s, long *v) {
    if (s == NULL || *s == '\0') return 0;
    char *fin;
    long x = strtol(s, &fin, 10);
    if (*fin != '\0') return 0;
    *v = x;
    return 1;
}

void plegar(char *dst, int cap, const char *res, const char *op, const char *a, const char *b) {
    if (dst == NULL || cap <= 0 || res == NULL || op == NULL || a == NULL || b == NULL) return;
    long x, y;
    int ca = es_entero(a, &x), cb = es_entero(b, &y);

    if (ca && cb) {
        if (strcmp(op, "+") == 0) { snprintf(dst, (size_t)cap, "%s = %ld", res, x + y); return; }
        if (strcmp(op, "-") == 0) { snprintf(dst, (size_t)cap, "%s = %ld", res, x - y); return; }
        if (strcmp(op, "*") == 0) { snprintf(dst, (size_t)cap, "%s = %ld", res, x * y); return; }
        if (strcmp(op, "/") == 0 && y != 0) { snprintf(dst, (size_t)cap, "%s = %ld", res, x / y); return; }
    }
    if (strcmp(op, "+") == 0 && cb && y == 0) { snprintf(dst, (size_t)cap, "%s = %s", res, a); return; }
    if (strcmp(op, "*") == 0 && cb && y == 1) { snprintf(dst, (size_t)cap, "%s = %s", res, a); return; }
    if (strcmp(op, "*") == 0 && cb && y == 0) { snprintf(dst, (size_t)cap, "%s = 0", res); return; }

    snprintf(dst, (size_t)cap, "%s = %s %s %s", res, a, op, b);
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(L) en tiempo, con L la longitud de los operandos (lo que tarda `strtol` y `snprintf`), y O(1) en memoria.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Simplificación de expresiones constantes

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA usa `strtol` y revisa que no sobre texto después del número, pliega `+`, `-`, `*` y `/` entre constantes, aplica las identidades `x + 0`, `x * 1` y `x * 0`, y no pliega una división entre cero. Pasa los seis casos. Lo que probé son números en el límite de `long` y formatos que `strtol` acepta pero el contrato no.

### Hallazgo 1: `LONG_MIN / -1` provoca una excepción

El contrato dice explícitamente *no provoques una excepción*. La IA solo revisa que el divisor no sea cero, pero `LONG_MIN / -1` también es inválido, porque el resultado no cabe en un `long`. El proceso muere:

```text
-9223372036854775808 / -1 -> Floating point exception (codigo de salida 136)
```

### Hallazgo 2: Plegar números grandes desborda y da un resultado falso

`strtol` convierte `99999999999999999999` en `LONG_MAX` sin avisar (solo pone `errno = ERANGE`), y la suma `LONG_MAX + 1` desborda. El TAC queda con un número negativo que nadie escribió:

```text
ia_sesion28_c.c:26:37: runtime error: signed integer overflow: 9223372036854775807 + 1 cannot be represented in type 'long int'
99999999999999999999   + 1                      -> "_t0 = -9223372036854775808"
9223372036854775807    + 1                      -> "_t0 = -9223372036854775808"
```

### Hallazgo 3: Acepta espacios y el signo `+` como si fueran enteros

El contrato pide *enteros completos, nada de prefijos*. `strtol` se salta los espacios del inicio y acepta un `+`, así que `" 3"` y `"+3"` se pliegan:

```text
 3                     + 5                      -> "_t0 = 8"
+3                     + 5                      -> "_t0 = 8"
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**`LONG_MIN / -1` provoca una excepción** — no pliego `LONG_MIN / -1`; dejo la instrucción original como con el divisor cero.

```text
-9223372036854775808   / -1                     -> "_t0 = -9223372036854775808 / -1"
```

**Plegar números grandes desborda y da un resultado falso** — reviso `errno` después de `strtol` y uso `__builtin_*_overflow`; si el resultado no cabe, no pliego.

```text
99999999999999999999   + 1                      -> "_t0 = 99999999999999999999 + 1"
9223372036854775807    + 1                      -> "_t0 = 9223372036854775807 + 1"
```

**Acepta espacios y el signo `+` como si fueran enteros** — antes de `strtol` reviso que el texto empiece con un dígito o con un solo `-`.

```text
 3                     + 5                      -> "_t0 =  3 + 5"
+3                     + 5                      -> "_t0 = +3 + 5"
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **`LONG_MIN / -1` provoca una excepción** | **CRASH** | Pasa | No |
| **Plegar números grandes desborda y da un resultado falso** | **FALLA** | Pasa | No |
| **Acepta espacios y el signo `+` como si fueran enteros** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(L) en tiempo, con L la longitud de los operandos (lo que tarda `strtol` y `snprintf`), y O(1) en memoria. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. `LONG_MIN / -1` provoca una excepción.** *Lo que hice:* no pliego `LONG_MIN / -1`; dejo la instrucción original como con el divisor cero.
>
> **2. Plegar números grandes desborda y da un resultado falso.** *Lo que hice:* reviso `errno` después de `strtol` y uso `__builtin_*_overflow`; si el resultado no cabe, no pliego.
>
> **3. Acepta espacios y el signo `+` como si fueran enteros.** *Lo que hice:* antes de `strtol` reviso que el texto empiece con un dígito o con un solo `-`.
>
> **Lo que me llevo.** La sesión pedía expresamente no provocar una excepción, y la IA solo pensó en el divisor cero. El caso `LONG_MIN / -1` no es obvio, pero es justo el tipo de cosa que un optimizador tiene que cuidar: si al plegar una constante el compilador truena, el error es del compilador, no del programa del usuario. También aprendí que `strtol` es más permisivo de lo que parece.

---
**Firma digital:** pablouriellopez68-sketch