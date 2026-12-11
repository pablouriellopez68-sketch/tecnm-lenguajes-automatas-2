# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más tuve que pensar fue la diferencia entre los saltos con signo y sin signo. Con signo se usan `jl`, `jle`, `jg` y `jge` (*less* y *greater*); sin signo, `jb`, `jbe`, `ja` y `jae` (*below* y *above*), porque el mismo patrón de bits se interpreta distinto: `-1` con signo es menor que `1`, pero sin signo es el número más grande. `je` y `jne` no cambian, porque la igualdad no depende del signo. Lo resolví con el operador ternario `con_signo ? ... : ...` en cada comparación de orden.
>
> Me equivoqué en dos cosas. En la línea del `<` me faltó cerrar la comilla de `"jb"`, y así no compilaba. En `evaluar_salto` copié las líneas de la IA que usan `d`, pero en mi función `d` no existía y además quedaron recorridas (el `!=` decía `d == 0`). Al final comparé `a` y `b` directo con el operador de C, que ya devuelve 1 o 0. Eso resultó mejor que lo de la IA: ella calcula `a - b` para imitar al `cmp`, y esa resta se desborda con valores extremos como `LONG_MIN`.
>
> También revisé el operador `NULL` antes de usar `strcmp`, y respondo `nop` o falso. La IA no lo revisa y su programa truena.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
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
Implementa exactamente estas declaraciones de api_sesion36.h, sin alterarlas:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

Reglas del contrato:
- Los operadores válidos son <, <=, >, >=, == y !=.
- Con signo se usan jl, jle, jg y jge; sin signo, jb, jbe, ja y jae; igualdad y diferencia no cambian.
- Un operador desconocido responde nop y una comparación desconocida evalúa a falso.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion36.h"
#include <string.h>

/* Traduce un operador relacional al salto condicional AT&T.
 * Tiempo O(1) (cadenas de a lo sumo 2 caracteres), memoria O(1). */
const char *salto_para(const char *operador, int con_signo) {
    if (strcmp(operador, "==") == 0) return "je";
    if (strcmp(operador, "!=") == 0) return "jne";
    if (strcmp(operador, "<") == 0)  return con_signo ? "jl"  : "jb";
    if (strcmp(operador, "<=") == 0) return con_signo ? "jle" : "jbe";
    if (strcmp(operador, ">") == 0)  return con_signo ? "jg"  : "ja";
    if (strcmp(operador, ">=") == 0) return con_signo ? "jge" : "jae";
    return "nop";
}

/* Evalua la comparacion como lo hace la CPU: cmp calcula a - b
 * y el salto decide segun el resultado. Tiempo O(1), memoria O(1). */
int evaluar_salto(const char *operador, long a, long b) {
    long d = a - b;
    if (strcmp(operador, "==") == 0) return d == 0;
    if (strcmp(operador, "!=") == 0) return d != 0;
    if (strcmp(operador, "<") == 0)  return d < 0;
    if (strcmp(operador, "<=") == 0) return d <= 0;
    if (strcmp(operador, ">") == 0)  return d > 0;
    if (strcmp(operador, ">=") == 0) return d >= 0;
    return 0;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(1) en tiempo y memoria: a lo sumo seis `strcmp` sobre cadenas de dos caracteres.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA traduce los seis operadores, separa `jl/jle/jg/jge` (con signo) de `jb/jbe/ja/jae` (sin signo) y deja `je` y `jne` igual en los dos casos. Para evaluar copia la idea del `cmp`: calcula `a - b` y decide según el resultado. Pasa los seis casos. Probé valores en los extremos de `long` y punteros nulos.

### Hallazgo 1: Calcular `a - b` desborda y da la comparación al revés

El `cmp` de la CPU no se equivoca porque además de restar revisa la bandera de desbordamiento. La IA solo hace la resta en C, y con valores en los extremos la resta desborda. `LONG_MIN < 1` es verdadero, pero sale falso:

```text
ia_sesion36_c.c:23:10: runtime error: signed integer overflow: -9223372036854775808 - 1 cannot be represented in type 'long int'
evaluar_salto("<", LONG_MIN, 1) -> 0
evaluar_salto(">", LONG_MAX, -1) -> 0
```

### Hallazgo 2: Un operador `NULL` truena el programa

Ninguna de las dos funciones revisa el puntero antes del `strcmp`:

```text
salto_para(NULL, 1) ->
ia_sesion36_c.c:11:9: runtime error: null pointer passed as argument 1, which is declared to never be null
AddressSanitizer: SEGV on unknown address 0x000000000000
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Calcular `a - b` desborda y da la comparación al revés** — comparo `a` y `b` directamente con `<`, `<=`, etc., sin restar.

```text
evaluar_salto("<", LONG_MIN, 1) -> 1
evaluar_salto(">", LONG_MAX, -1) -> 1
```

**Un operador `NULL` truena el programa** — si el operador es `NULL` lo trato como desconocido: `nop` y falso.

```text
salto_para(NULL, 1) -> nop
evaluar_salto(NULL, 1, 2) -> 0
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Calcular `a - b` desborda y da la comparación al revés** | **FALLA** | Pasa | No |
| **Un operador `NULL` truena el programa** | **CRASH** | Pasa | No |

**Complejidad verificada:** O(1) en tiempo y memoria: a lo sumo seis `strcmp` sobre cadenas de dos caracteres. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Calcular `a - b` desborda y da la comparación al revés.** *Lo que hice:* comparo `a` y `b` directamente con `<`, `<=`, etc., sin restar.
>
> **2. Un operador `NULL` truena el programa.** *Lo que hice:* si el operador es `NULL` lo trato como desconocido: `nop` y falso.
>
> **Lo que me llevo.** Lo curioso es que la IA intentó imitar a la CPU y justo por eso falló: la CPU resta, pero también usa las banderas de desbordamiento (`OF`) y de acarreo (`CF`), y por eso `jl` sigue siendo correcto con números extremos. En C, la resta sola no alcanza. Comparar directo es más simple y siempre da el resultado correcto.

---
**Firma digital:** pablouriellopez68-sketch