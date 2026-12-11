# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> En `bloques_arena` lo primero fue calcular cuántos objetos caben en un bloque: `por_bloque = bloque / tamano`. Con 4096 y 32 son 128; 1000 / 128 da 7 bloques llenos, y como sobran objetos hace falta uno más, así que son 8. En lugar de la fórmula `(objetos + k - 1) / k` lo hice en dos pasos: divido y, si el residuo no es cero, sumo un bloque. Así no sumo nada antes de dividir y no se puede desbordar con muchos objetos. También rechazo con -1 un tamaño o un bloque que no sean positivos, y un objeto más grande que el bloque, porque ahí `por_bloque` vale 0 y la división tronaría. Eso es justo lo que le pasa a la versión de la IA.
>
> En `fugas_en_log` llevo un contador de reservas vivas: `m` suma y `f` resta, y si el contador baja de cero es que se liberó algo que no estaba reservado, entonces respondo -1. Lo que más pensé fue cómo saber que un token tiene una sola letra: después de la letra tiene que venir un espacio o el fin de la cadena (`p[1]`). Así `malloc` o `mf` se rechazan, mientras que la IA solo mira la primera letra y los acepta.
>
> Esta vez salió a la primera: llené los huecos sin errores y el harness dio 6/6. Lo que me sirvió fue hacer a mano la cuenta del caso de 1000 objetos antes de escribir el código.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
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
Implementa exactamente estas declaraciones de api_sesion39.h, sin alterarlas:

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

Reglas del contrato:
- Cada bloque de arena se llena antes de pedir el siguiente; se reserva el bloque completo aunque sobre espacio.
- La bitácora usa tokens separados por espacios: m reserva, f libera; cualquier otro token es inválido.
- Si hay más liberaciones que reservas o un token inválido, la bitácora es inconsistente y se responde -1.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion39.h"

/* Cuantos bloques de arena se necesitan para `objetos` de `tamano` bytes.
 * Cada bloque guarda bloque / tamano objetos completos.
 * Tiempo O(1), memoria O(1). */
int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0) return 0;
    int por_bloque = bloque / tamano;
    return (objetos + por_bloque - 1) / por_bloque;
}

/* Recorre la bitacora: 'm' suma una reserva viva, 'f' la libera.
 * Devuelve las reservas vivas al final o -1 si es inconsistente.
 * Tiempo O(n), memoria O(1). */
int fugas_en_log(const char *log) {
    int vivas = 0;
    const char *p = log;
    while (*p) {
        while (*p == ' ') p++;
        if (*p == '\0') break;
        if (*p == 'm') vivas++;
        else if (*p == 'f') {
            vivas--;
            if (vivas < 0) return -1;
        } else {
            return -1;
        }
        while (*p && *p != ' ') p++;
    }
    return vivas;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(1) para `bloques_arena` y O(n) para `fugas_en_log`, con n la longitud de la bitácora; las dos usan O(1) de memoria.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA calcula cuántos objetos caben en un bloque, redondea hacia arriba con la fórmula `(objetos + k - 1) / k`, y devuelve 0 si no hay objetos. En la bitácora lleva un contador de reservas vivas y responde -1 si se libera de más o aparece otro token. Pasa los seis casos. Probé objetos más grandes que el bloque, números grandes y tokens de más de una letra.

### Hallazgo 1: Un objeto más grande que el bloque divide entre cero

Si `tamano > bloque`, en un bloque caben 0 objetos y la fórmula divide entre cero. El programa muere. Lo mismo pasa con `tamano` en 0:

```text
bloques_arena(10, 5000, 4096) ->
ia_sesion39_c.c:13:39: runtime error: division by zero
AddressSanitizer: FPE on unknown address
```

### Hallazgo 2: El redondeo hacia arriba desborda

La suma `objetos + k - 1` se pasa de `INT_MAX` cuando hay muchos objetos, y el resultado sale negativo:

```text
ia_sesion39_c.c:13:21: runtime error: signed integer overflow: 2147483647 + 2 cannot be represented in type 'int'
bloques_arena(INT_MAX, 1, 2) -> -1073741824
```

### Hallazgo 3: Tokens de varias letras se aceptan por su primera letra

La IA solo mira el primer carácter del token. `malloc` cuenta como `m` y `free` como `f`, y `mf` cuenta como una reserva, cuando el contrato dice que cualquier token que no sea `m` o `f` es inválido:

```text
fugas_en_log("malloc free") -> 0
fugas_en_log("mf") -> 1
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Un objeto más grande que el bloque divide entre cero** — si `tamano` o `bloque` no son positivos, o el objeto no cabe en un bloque, devuelvo -1.

```text
bloques_arena(10, 5000, 4096) -> -1
```

**El redondeo hacia arriba desborda** — redondeo con `objetos / k + (objetos % k != 0)`, que no suma nada antes de dividir.

```text
bloques_arena(INT_MAX, 1, 2) -> 1073741824
```

**Tokens de varias letras se aceptan por su primera letra** — reviso que el token tenga exactamente un carácter.

```text
fugas_en_log("malloc free") -> -1
fugas_en_log("mf") -> -1
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Un objeto más grande que el bloque divide entre cero** | **CRASH** | Pasa | No |
| **El redondeo hacia arriba desborda** | **FALLA** | Pasa | No |
| **Tokens de varias letras se aceptan por su primera letra** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(1) para `bloques_arena` y O(n) para `fugas_en_log`, con n la longitud de la bitácora; las dos usan O(1) de memoria. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Un objeto más grande que el bloque divide entre cero.** *Lo que hice:* si `tamano` o `bloque` no son positivos, o el objeto no cabe en un bloque, devuelvo -1.
>
> **2. El redondeo hacia arriba desborda.** *Lo que hice:* redondeo con `objetos / k + (objetos % k != 0)`, que no suma nada antes de dividir.
>
> **3. Tokens de varias letras se aceptan por su primera letra.** *Lo que hice:* reviso que el token tenga exactamente un carácter.
>
> **Lo que me llevo.** La fórmula de redondeo `(a + b - 1) / b` es la que todos aprendemos, y aquí se vio que tiene dos trampas: desborda con números grandes y truena si `b` es cero. La de la bitácora me recordó a la sesión de los mnemónicos: leer solo la primera letra es más rápido, pero acepta basura que debería rechazarse.

---
**Firma digital:** pablouriellopez68-sketch