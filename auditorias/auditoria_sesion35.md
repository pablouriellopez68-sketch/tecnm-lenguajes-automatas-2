# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> ✏️ **PENDIENTE (Pablo):** esta fase es sin IA. Escribe aquí, con tus palabras, en qué te atoraste al programar `artesano_sesion35_c.c` a mano (errores de compilación, punteros, casos que no se te ocurrieron, etc.).

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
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
Implementa exactamente estas declaraciones de api_sesion35.h, sin alterarlas:

const char *registro_argumento(int indice, char tipo);
int en_pila(int total, int flotantes);

Reglas del contrato:
- Enteros y punteros usan %rdi, %rsi, %rdx, %rcx, %r8 y %r9, en ese orden.
- float y double usan %xmm0 a %xmm7, en un contador independiente del anterior.
- El séptimo entero o el noveno flotante ya no recibe registro: se responde pila.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion35.h"
#include <stdio.h>

/* Orden de la ABI System V AMD64 para argumentos enteros y punteros. */
static const char *const REG_ENTEROS[6] = {
    "%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9"
};

/* Devuelve el registro que recibe el argumento numero `indice` de su banco.
 * tipo 'f' = float/double (banco %xmm0-%xmm7); cualquier otro = entero.
 * Tiempo O(1), memoria O(1). */
const char *registro_argumento(int indice, char tipo) {
    static char buffer[16];
    if (tipo == 'f') {
        if (indice < 0 || indice >= 8) return "pila";
        snprintf(buffer, sizeof buffer, "%%xmm%d", indice);
        return buffer;
    }
    if (indice < 0 || indice >= 6) return "pila";
    return REG_ENTEROS[indice];
}

/* Cuenta cuantos argumentos no caben en registros.
 * Los enteros son total - flotantes. Tiempo O(1), memoria O(1). */
int en_pila(int total, int flotantes) {
    int enteros = total - flotantes;
    int pila = 0;
    if (enteros > 6) pila += enteros - 6;
    if (flotantes > 8) pila += flotantes - 8;
    return pila;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(1) en tiempo y memoria: una comparación de rango y un acceso a tabla.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

### Salida del harness

Contra la implementación propia de la Fase 1:

```text
✏️ PENDIENTE (Pablo): pega aquí la salida de la celda
!gcc ... harness_sesion35_c.c artesano_sesion35_c.c -o test_artesano && ./test_artesano
```

Contra el código devuelto por la IA:

```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA usa la tabla de seis registros enteros en el orden de la ABI, lleva el banco `%xmm` por separado y responde `pila` cuando se acaban los registros. `en_pila` resta los flotantes al total para sacar los enteros y cuenta lo que sobra de cada banco. Pasa los seis casos. Lo que probé fue llamar la función dos veces seguidas, tipos que no existen y conteos que no tienen sentido.

### Hallazgo 1: Dos llamadas seguidas comparten el mismo buffer

Para los flotantes la IA arma el nombre con `snprintf` en un `static char buffer[16]` y devuelve ese puntero. La segunda llamada sobrescribe la primera, así que si guardo los registros de dos argumentos, los dos terminan diciendo lo mismo. El harness no lo ve porque imprime cada resultado antes de la siguiente llamada:

```text
a = registro_argumento(0,'f'); b = registro_argumento(1,'f') -> a="%xmm1" b="%xmm1"
```

### Hallazgo 2: Un tipo desconocido se trata como entero

El contrato solo define `'e'` y `'f'`, pero la IA manda cualquier otra letra al banco de enteros. Con un tipo inválido o un índice negativo responde un registro o `pila` como si fuera un argumento real:

```text
registro_argumento(0,'x') -> %rdi
registro_argumento(-1,'e') -> pila
```

### Hallazgo 3: `en_pila` acepta conteos imposibles

Si hay más flotantes que argumentos en total, los enteros salen negativos y la IA de todos modos da un número que parece válido. Lo mismo con un total negativo:

```text
en_pila(3, 10) -> 2
en_pila(-4, 0) -> 0
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Dos llamadas seguidas comparten el mismo buffer** — cambié el `snprintf` por una tabla constante con `%xmm0` a `%xmm7`, igual que la de los enteros.

```text
a = registro_argumento(0,'f'); b = registro_argumento(1,'f') -> a="%xmm0" b="%xmm1"
```

**Un tipo desconocido se trata como entero** — si el tipo no es `'e'` ni `'f'`, o el índice es negativo, devuelvo `ninguno`.

```text
registro_argumento(0,'x') -> ninguno
registro_argumento(-1,'e') -> ninguno
```

**`en_pila` acepta conteos imposibles** — si `total` o `flotantes` son negativos, o `flotantes > total`, devuelvo -1.

```text
en_pila(3, 10) -> -1
en_pila(-4, 0) -> -1
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Dos llamadas seguidas comparten el mismo buffer** | **FALLA** | Pasa | No |
| **Un tipo desconocido se trata como entero** | **FALLA** | Pasa | No |
| **`en_pila` acepta conteos imposibles** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(1) en tiempo y memoria: una comparación de rango y un acceso a tabla. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Dos llamadas seguidas comparten el mismo buffer.** *Lo que hice:* cambié el `snprintf` por una tabla constante con `%xmm0` a `%xmm7`, igual que la de los enteros.
>
> **2. Un tipo desconocido se trata como entero.** *Lo que hice:* si el tipo no es `'e'` ni `'f'`, o el índice es negativo, devuelvo `ninguno`.
>
> **3. `en_pila` acepta conteos imposibles.** *Lo que hice:* si `total` o `flotantes` son negativos, o `flotantes > total`, devuelvo -1.
>
> **Lo que me llevo.** La IA se sabía el orden de los registros de la ABI, que es lo que la sesión quería practicar. El error más interesante fue el del buffer `static`: el código es correcto si solo pides un registro a la vez, pero un generador de código pide los de todos los argumentos de una llamada antes de usarlos, y ahí se rompe. Es un error que el harness nunca va a detectar porque imprime cada resultado de inmediato.

---
**Firma digital:** pablouriellopez68-sketch