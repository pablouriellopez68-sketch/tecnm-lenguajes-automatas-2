# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue entender de dónde sale la desalineación. Al entrar a la función, el `call` ya empujó 8 bytes, el `push %rbp` empuja otros 8 y la pila queda alineada; luego cada registro callee-saved empuja 8 más. Por eso `empujado = (8 * callee_saved) % 16` solo puede valer 0 u 8, y N tiene que completar el múltiplo de 16. Así, `marco_alineado(8, 1)` da 8, porque 8 + 8 ya son 16.
>
> Me equivoqué en el redondeo: sumé `locales - resto` en lugar de `16 - resto`. Confundí cuánto tengo con cuánto me falta para el siguiente múltiplo, y con 8 locales me daba 8 en lugar de 16. Lo corregí haciendo la tabla a mano. También agregué límites para que `8 * callee_saved` y la suma no se desborden; la versión de la IA no los tiene y suma de uno en uno con un `while`.
>
> En `epilogo` puse dos espacios después del punto y coma, y aprendí que el harness compara el texto exacto con `strcmp`: un espacio de más ya hace que no coincida. Lo dejé como `"leave; ret"`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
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
Implementa exactamente estas declaraciones de api_sesion34.h, sin alterarlas:

int marco_alineado(int locales, int callee_saved);
const char *epilogo(void);

Reglas del contrato:
- El prólogo ya empujó %rbp y los k registros callee-saved antes de restar N a %rsp.
- N debe ser el menor valor que cubra las locales y deje %rsp alineado a 16 bytes.
- Un número negativo de locales o de registros se rechaza con -1.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion34.h"

int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) return -1;
    int empujado = 8 * callee_saved;          /* %rbp ya dejo la pila alineada */
    int n = locales;
    while ((empujado + n) % 16 != 0) n++;
    return n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(1) en tiempo y memoria en la versión corregida. La versión de la IA usa un `while` que suma de uno en uno, que como mucho da 15 vueltas, así que también es constante.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA entendió bien la regla de la ABI: al entrar a la función la pila está desalineada 8 bytes, el `push %rbp` la alinea, y cada registro callee-saved la vuelve a mover 8. Busca el menor N que deja todo en múltiplo de 16 y rechaza negativos. El epílogo es `leave; ret`. Pasa los seis casos. Probé valores grandes.

### Hallazgo 1: Desbordamiento con locales o registros muy grandes

El `while` suma de uno en uno sobre `n`, y cerca de `INT_MAX` se desborda y devuelve un marco negativo. Con muchos registros, `8 * callee_saved` también desborda y el resultado sale como si el marco fuera normal:

```text
ia_sesion34_c.c:12:39: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
marco_alineado(INT_MAX - 3, 0) -> -2147483648
ia_sesion34_c.c:10:9: runtime error: signed integer overflow: 300000000 * 8 cannot be represented in type 'int'
marco_alineado(8, 300000000) -> 16
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Desbordamiento con locales o registros muy grandes** — rechazo valores fuera de cualquier marco real (más de 64 registros o locales cerca de `INT_MAX`) y calculo el relleno con `% 16` en un solo paso.

```text
marco_alineado(INT_MAX - 3, 0) -> -1
marco_alineado(8, 300000000) -> -1
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Desbordamiento con locales o registros muy grandes** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(1) en tiempo y memoria en la versión corregida. La versión de la IA usa un `while` que suma de uno en uno, que como mucho da 15 vueltas, así que también es constante. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Desbordamiento con locales o registros muy grandes.** *Lo que hice:* rechazo valores fuera de cualquier marco real (más de 64 registros o locales cerca de `INT_MAX`) y calculo el relleno con `% 16` en un solo paso.
>
> **Lo que me llevo.** La parte difícil de esta sesión es entender de dónde salen los 8 bytes de desalineación, y la IA lo resolvió bien. Lo único que le faltó fue cuidar los límites. Un marco negativo en `subq $N, %rsp` haría que la pila crezca hacia el lado equivocado, así que vale la pena rechazarlo aunque nunca vaya a pasar en un programa normal.

---
**Firma digital:** pablouriellopez68-sketch