# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> `mnemonico` fue un `switch` como el de la sesión 8: `+` es `addq`, `-` es `subq`, `*` es `imulq` y cualquier otro operador es `nop`. Aprendí que la `q` del final significa que la instrucción trabaja con 64 bits.
>
> En `ejecutar_tac` aprendí `sscanf`, que es lo contrario de `snprintf`: en lugar de escribir un texto con formato, lo lee y saca los valores. Con el formato `"t%d = %ld %c %ld"`, el cuádruplo `t0 = 4 + 5` se separa en el temporal, los dos números y el operador. Lo que me costó fue el valor que devuelve: dejé ese hueco vacío hasta que conté cuántos valores lee cuando todo está bien, que son 4. Si lee menos, el cuádruplo está mal formado y regreso 0.
>
> También usé `%n`, que no lee nada sino que guarda en qué posición se quedó `sscanf`. Si ahí el texto todavía no se acaba, es que sobra basura, como en `"t0 = 4 + 5 basura"`, y también lo rechazo. La versión de la IA no revisa esto y devuelve 9 para ese caso.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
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
Implementa exactamente estas declaraciones de api_sesion31.h, sin alterarlas:

const char *mnemonico(char op);
long ejecutar_tac(const char *tac);

Reglas del contrato:
- Los operandos del cuádruplo son literales decimales con signo; no hay variables ni acceso a memoria.
- Un operador desconocido se responde con nop, y un cuádruplo mal formado vale cero.
- Nada de main(): el harness ya trae el suyo y compila con -Werror.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion31.h"
#include <stdio.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default:  return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    if (tac == NULL) return 0;
    int t;
    long a, b;
    char op;
    if (sscanf(tac, "t%d = %ld %c %ld", &t, &a, &op, &b) != 4) return 0;
    switch (op) {
        case '+': return a + b;
        case '-': return a - b;
        case '*': return a * b;
        default:  return 0;
    }
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(L) en tiempo por `sscanf`, con L la longitud del cuádruplo, y O(1) en memoria. `mnemonico` es O(1).

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA usa un `switch` para el mnemónico (`addq`, `subq`, `imulq` o `nop`) y lee el cuádruplo con `sscanf`, revisando que se lean los cuatro campos. Un operador desconocido o un cuádruplo mal formado devuelven 0. Pasa los seis casos. Lo que probé es texto que sobra y números en el límite.

### Hallazgo 1: Acepta texto sobrante después del cuádruplo

`sscanf` se detiene en cuanto llena los cuatro campos y no revisa lo que queda. Un cuádruplo con basura al final se ejecuta como si estuviera bien formado:

```text
t0 = 4 + 5 basura                  -> 9
```

### Hallazgo 2: Desbordamiento al ejecutar

La CPU real envuelve en complemento a 2 cuando suma `LONG_MAX + 1`, pero en C eso es comportamiento indefinido. UBSan lo marca:

```text
ia_sesion31_c.c:25:28: runtime error: signed integer overflow: 9223372036854775807 + 1 cannot be represented in type 'long int'
t0 = 9223372036854775807 + 1       -> -9223372036854775808
```

### Hallazgo 3: Un cuádruplo mal formado y un resultado real de 0 se ven igual

El contrato pide devolver 0 para un cuádruplo mal formado, pero `t0 = 0 + 0` también da 0. El que llama no puede distinguirlos:

```text
t0 = 4 +                           -> 0
t0 = 0 + 0                         -> 0
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Acepta texto sobrante después del cuádruplo** — uso `%n` para saber hasta dónde leyó `sscanf` y exijo que ahí termine la cadena.

```text
t0 = 4 + 5 basura                  -> 0
```

**Desbordamiento al ejecutar** — uso `__builtin_add_overflow` y sus variantes, que dan el mismo resultado envuelto que la CPU pero sin comportamiento indefinido.

```text
t0 = 9223372036854775807 + 1       -> -9223372036854775808
```

**Un cuádruplo mal formado y un resultado real de 0 se ven igual** — no lo cambié porque el contrato pide exactamente ese comportamiento; lo documento como limitación.

```text
t0 = 4 +                           -> 0
t0 = 0 + 0                         -> 0
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Acepta texto sobrante después del cuádruplo** | **FALLA** | Pasa | No |
| **Desbordamiento al ejecutar** | **FALLA** | Pasa | No |
| Un cuádruplo mal formado y un resultado real de 0 se ven igual | Limitación | Sin cambio (lo pide el contrato) | No |

**Complejidad verificada:** O(L) en tiempo por `sscanf`, con L la longitud del cuádruplo, y O(1) en memoria. `mnemonico` es O(1). Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Acepta texto sobrante después del cuádruplo.** *Lo que hice:* uso `%n` para saber hasta dónde leyó `sscanf` y exijo que ahí termine la cadena.
>
> **2. Desbordamiento al ejecutar.** *Lo que hice:* uso `__builtin_add_overflow` y sus variantes, que dan el mismo resultado envuelto que la CPU pero sin comportamiento indefinido.
>
> **3. Un cuádruplo mal formado y un resultado real de 0 se ven igual.** *Lo que hice:* no lo cambié porque el contrato pide exactamente ese comportamiento; lo documento como limitación.
>
> **Lo que me llevo.** Aquí el detalle interesante fue el desbordamiento: la sesión pide imitar a la CPU, y la CPU sí envuelve, así que el resultado de la IA es el correcto; el problema es que en C llegar a ese resultado con `a + b` es comportamiento indefinido. Aprendí que imitar el hardware en C requiere herramientas especiales para no depender de la suerte del compilador.

---
**Firma digital:** pablouriellopez68-sketch