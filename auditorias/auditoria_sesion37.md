# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo primero fue armar la plantilla del `.s` con un `#define` partido en varias líneas, una pieza por línea, cada una con su `\n`. Aprendí que dentro de `printf` el `%` de los registros se escribe `%%`, porque un solo `%` lo toma como formato, y que `%s` va dos veces porque el nombre aparece en `.globl` y en la etiqueta.
>
> La parte importante del contrato es que si el buffer no alcanza *no se escribe nada*. Por eso primero mido con `snprintf(NULL, 0, ...)`, que no escribe y solo dice cuántos caracteres saldrían, y escribo solo si `largo < cap` (hace falta un byte más para el `'\0'`). La versión de la IA escribe directo y después revisa, así que cuando no cabe devuelve -1, pero deja el buffer con un `.s` cortado.
>
> Me equivoqué varias veces en el `#define`. Copié el final del código de la IA (`nombre, nombre, retorno);`) dentro de la plantilla, le faltó la diagonal `\` a `"leave\n"` y dejé una coma después de `"ret\n"`. Aprendí que cada línea del `#define` menos la última necesita la `\`, y que ahí solo va el texto, porque los argumentos se pasan después, en `snprintf`. Al final, la celda no corría porque se me quedó una `}` antes de `%%writefile`: Colab tomó la celda como Python y marcó `unmatched '}'`. Esa primera línea tiene que ir sola.
>
> También rechazo un nombre vacío, porque generaría un `.globl` sin símbolo.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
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
Implementa exactamente estas declaraciones de api_sesion37.h, sin alterarlas:

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);

Reglas del contrato:
- La salida empieza en .text y debe contener .globl <nombre>, <nombre>:, pushq %rbp, movq %rsp, %rbp, movq $<retorno>, %rax, leave y ret.
- Cada pieza va en su propia línea terminada en salto de línea.
- Si falta espacio en el buffer o algún puntero es NULL, no se escribe nada y se devuelve -1.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion37.h"
#include <stdio.h>

/* Emite un archivo .s minimo para una funcion que devuelve `retorno`.
 * Devuelve 0 si cupo todo, -1 si falta espacio o hay punteros NULL.
 * Tiempo O(L) con L la longitud del nombre, memoria O(1). */
int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (nombre == NULL || salida == NULL || cap <= 0) return -1;
    int n = snprintf(salida, (size_t)cap,
                     ".text\n"
                     ".globl %s\n"
                     "%s:\n"
                     "pushq %%rbp\n"
                     "movq %%rsp, %%rbp\n"
                     "movq $%d, %%rax\n"
                     "leave\n"
                     "ret\n",
                     nombre, nombre, retorno);
    if (n < 0 || n >= cap) return -1;
    return 0;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(L) en tiempo, con L la longitud del nombre (lo que tarda `snprintf`), y O(1) en memoria.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA arma todo el `.s` con un solo `snprintf`: `.text`, `.globl`, la etiqueta, el prólogo, `movq $<retorno>, %rax`, `leave` y `ret`, cada uno en su línea. Revisa los `NULL` y que el resultado quepa en el buffer. Pasa los seis casos. Probé qué queda en el buffer cuando no cabe y nombres que no son identificadores.

### Hallazgo 1: Cuando no cabe, deja el buffer escrito a medias

El contrato dice que si falta espacio *no se escribe nada*. La IA devuelve -1 como debe, pero `snprintf` ya escribió todo lo que cabía, y el que llama se queda con un `.s` cortado:

```text
buffer de 16 relleno con '#' -> r=-1, buffer=".text\n.globl ma"
```

### Hallazgo 2: El nombre se copia sin revisar

Un nombre con saltos de línea mete instrucciones dentro del ensamblador, y un nombre vacío genera `.globl` sin símbolo. Las dos salidas se aceptan con 0:

```text
nombre "f\ncall abort\nx" -> r=0, salida=".text\n.globl f\ncall abort\nx\nf\ncall abort\nx:\npushq %rbp\nmovq %rsp, %rbp\nmovq $7, %rax\nleave\nret\n"
nombre vacio -> r=0
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Cuando no cabe, deja el buffer escrito a medias** — primero mido con `snprintf(NULL, 0, ...)` y solo escribo si cabe.

```text
buffer de 16 relleno con '#' -> r=-1, buffer="###############"
```

**El nombre se copia sin revisar** — solo acepto nombres que empiezan con letra o `_` y siguen con letras, dígitos o `_`.

```text
nombre "f\ncall abort\nx" -> r=-1, salida=""
nombre vacio -> r=-1
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Cuando no cabe, deja el buffer escrito a medias** | **FALLA** | Pasa | No |
| **El nombre se copia sin revisar** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(L) en tiempo, con L la longitud del nombre (lo que tarda `snprintf`), y O(1) en memoria. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Cuando no cabe, deja el buffer escrito a medias.** *Lo que hice:* primero mido con `snprintf(NULL, 0, ...)` y solo escribo si cabe.
>
> **2. El nombre se copia sin revisar.** *Lo que hice:* solo acepto nombres que empiezan con letra o `_` y siguen con letras, dígitos o `_`.
>
> **Lo que me llevo.** El `.s` que genera la IA está bien y ensambla, que es lo que pide la sesión. Los dos problemas son del mismo tipo: confiar en lo que entra. El de los saltos de línea es el más serio, porque cualquier texto que llegue como nombre termina convertido en código. En el compilador del proyecto el nombre viene del analizador léxico, pero no cuesta nada revisarlo aquí también.

---
**Firma digital:** pablouriellopez68-sketch