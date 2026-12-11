# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> `codigo_salida` fue directo: el sistema solo le pasa al shell los 8 bits bajos del retorno de `main`, y eso es `retorno & 0xFF`. Me ayudó entender por qué `-1` da 255: en complemento a dos, los 8 bits bajos de `-1` son todos unos. Y `256` da 0 porque sus 8 bits bajos son ceros.
>
> En `simbolos_sin_resolver` recorro la tabla con un puntero, sin copiarla: me salto los espacios, guardo dónde empieza el token, avanzo hasta el siguiente espacio y saco el largo con `p - inicio`. Luego reviso que el penúltimo carácter sea `':'` y el último `'U'`. Pido `largo >= 3` para que `:U` solo, sin nombre, no cuente.
>
> Me equivoqué varias veces con los caracteres. Primero puse `' '` en las dos comparaciones del final, y con eso nunca habría contado nada, porque dentro de un token no hay espacios. Luego puse `':'` en las dos, y después `'u'` minúscula; aprendí que en C `'u'` y `'U'` son caracteres distintos. Al pegar una versión también se me regresó el `___` en lugar de `0xFF`. La IA copia la tabla a un buffer de 256 bytes para usar `strtok`, y con tablas largas cuenta de menos; mi versión no tiene ese límite y además revisa `NULL`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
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
Implementa exactamente estas declaraciones de api_sesion38.h, sin alterarlas:

int codigo_salida(int retorno_main);
int simbolos_sin_resolver(const char *tabla);

Reglas del contrato:
- El código de salida es retorno & 0xFF: los valores negativos y los mayores que 255 se recortan.
- En la tabla, cada símbolo es un token separado por espacios y termina en :U (indefinido) o :T (definido).
- Una tabla vacía no tiene símbolos indefinidos; un token que no termina en :U tampoco se cuenta.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion38.h"
#include <string.h>

/* El shell solo ve los 8 bits bajos del retorno de main.
 * Tiempo O(1), memoria O(1). */
int codigo_salida(int retorno_main) {
    return retorno_main & 0xFF;
}

/* Cuenta los tokens que terminan en ":U".
 * Se trabaja sobre una copia porque strtok modifica la cadena.
 * Tiempo O(n), memoria O(1) (buffer fijo). */
int simbolos_sin_resolver(const char *tabla) {
    char copia[256];
    strncpy(copia, tabla, sizeof copia - 1);
    copia[sizeof copia - 1] = '\0';

    int indefinidos = 0;
    for (char *tok = strtok(copia, " "); tok != NULL; tok = strtok(NULL, " ")) {
        size_t len = strlen(tok);
        if (len >= 2 && strcmp(tok + len - 2, ":U") == 0) indefinidos++;
    }
    return indefinidos;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(n) en tiempo, con n la longitud de la tabla, y O(1) en memoria. La versión corregida ya no copia la tabla a un buffer.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

`codigo_salida` usa `& 0xFF`, que es justo lo que hace el sistema con el retorno de `main`, incluso con negativos. Para la tabla, la IA copia la cadena a un buffer de 256 bytes, la parte con `strtok` y cuenta los tokens que terminan en `:U`. Pasa los seis casos. Probé tablas largas, tokens raros y `NULL`.

### Hallazgo 1: Una tabla larga se corta y cuenta de menos

El buffer de la copia es de 256 bytes y `strncpy` corta sin avisar. Con 30 símbolos indefinidos (360 caracteres) solo cuenta los que cupieron:

```text
30 simbolos :U (360 caracteres) -> 21
```

### Hallazgo 2: `:U` sin nombre cuenta como símbolo

Un token que es solo `:U` no tiene nombre de símbolo, pero la IA lo cuenta porque termina en `:U`:

```text
simbolos_sin_resolver(":U") -> 1
```

### Hallazgo 3: Una tabla `NULL` truena el programa

`strncpy` recibe el puntero nulo directamente:

```text
simbolos_sin_resolver(NULL) ->
ia_sesion38_c.c:19:5: runtime error: null pointer passed as argument 2, which is declared to never be null
AddressSanitizer: SEGV on unknown address 0x000000000000
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Una tabla larga se corta y cuenta de menos** — ya no copio la tabla: recorro los tokens directamente sobre la cadena original, sin `strtok`.

```text
30 simbolos :U (360 caracteres) -> 30
```

**`:U` sin nombre cuenta como símbolo** — pido al menos un carácter antes de `:U`.

```text
simbolos_sin_resolver(":U") -> 0
```

**Una tabla `NULL` truena el programa** — trato `NULL` como tabla vacía y devuelvo 0.

```text
simbolos_sin_resolver(NULL) -> 0
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Una tabla larga se corta y cuenta de menos** | **FALLA** | Pasa | No |
| **`:U` sin nombre cuenta como símbolo** | **FALLA** | Pasa | No |
| **Una tabla `NULL` truena el programa** | **CRASH** | Pasa | No |

**Complejidad verificada:** O(n) en tiempo, con n la longitud de la tabla, y O(1) en memoria. La versión corregida ya no copia la tabla a un buffer. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Una tabla larga se corta y cuenta de menos.** *Lo que hice:* ya no copio la tabla: recorro los tokens directamente sobre la cadena original, sin `strtok`.
>
> **2. `:U` sin nombre cuenta como símbolo.** *Lo que hice:* pido al menos un carácter antes de `:U`.
>
> **3. Una tabla `NULL` truena el programa.** *Lo que hice:* trato `NULL` como tabla vacía y devuelvo 0.
>
> **Lo que me llevo.** `codigo_salida` estaba perfecto. El problema de la IA fue el buffer fijo: copió la tabla para poder usar `strtok` y con eso metió un límite que el contrato no tiene. En un programa real la tabla de símbolos que imprime `nm` fácilmente pasa de 256 caracteres, así que el conteo saldría mal justo en los casos que importan. Recorrer la cadena sin copiarla es igual de corto y no tiene ese límite.

---
**Firma digital:** pablouriellopez68-sketch