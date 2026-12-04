# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Esta sesión me salió sin errores. En `slot_temporal` entendí que cada temporal ocupa 8 bytes y se guarda hacia abajo desde `%rbp`, por eso `t0` está en `-8`, `t1` en `-16` y la fórmula es `-8 * (N + 1)`.
>
> Para sacar el número del nombre lo convertí a mano, dígito por dígito, igual que en la sesión 10: empiezo después de la `t` (`temporal + 1`) y voy haciendo `n * 10 + (*p - '0')`. Si aparece algo que no es dígito, el nombre es inválido y regreso 0. También puse un límite: si el número pasa de 100 millones, regreso 0, porque al multiplicarlo por 8 ya no cabría en un `int`. La versión de la IA usa `atoi`, que no avisa cuando el número es demasiado grande.
>
> En `registro_de_trabajo` usé un arreglo con los cuatro registros en orden y revisé que el índice esté entre 0 y 3 antes de usarlo, para no leer fuera del arreglo. Puedo regresar el puntero sin problema porque los textos entre comillas existen durante todo el programa; el `static` solo hace que el arreglo no se vuelva a armar en cada llamada.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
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
Implementa exactamente estas declaraciones de api_sesion32.h, sin alterarlas:

int slot_temporal(const char *temporal);
const char *registro_de_trabajo(int indice);

Reglas del contrato:
- Cada temporal tN ocupa 8 bytes: su desplazamiento es -8 * (N + 1).
- Los registros de trabajo son %rax, %rbx, %r10 y %r11, en ese orden; del índice 4 en adelante no hay registro.
- Un nombre que no sea t seguido de dígitos se considera inválido y vale cero.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion32.h"
#include <ctype.h>
#include <stdlib.h>

int slot_temporal(const char *temporal) {
    if (temporal == NULL || temporal[0] != 't' || temporal[1] == '\0') return 0;
    for (const char *p = temporal + 1; *p; p++)
        if (!isdigit((unsigned char)*p)) return 0;
    int n = atoi(temporal + 1);
    return -8 * (n + 1);
}

const char *registro_de_trabajo(int indice) {
    static const char *regs[] = { "%rax", "%rbx", "%r10", "%r11" };
    if (indice < 0 || indice >= 4) return "ninguno";
    return regs[indice];
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(L) en tiempo para `slot_temporal`, con L los dígitos del nombre, y O(1) para `registro_de_trabajo`. Memoria O(1).

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA revisa que el nombre sea `t` seguido solo de dígitos, calcula `-8 * (N + 1)` y usa un arreglo de cuatro registros con revisión de límites para `registro_de_trabajo`. Pasa los seis casos. Probé temporales con números grandes.

### Hallazgo 1: Un número de temporal grande desborda el desplazamiento

`atoi` no avisa cuando el número no cabe en `int`, y `-8 * (N + 1)` desborda mucho antes. Con `t268435455` el resultado ya es `INT_MIN`, y con un número más grande UBSan lo marca:

```text
slot_temporal("t268435455") -> -2147483648
ia_sesion32_c.c:15:15: runtime error: signed integer overflow: 1215752192 * -8 cannot be represented in type 'int'
slot_temporal("t99999999999") -> -1136082944
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Un número de temporal grande desborda el desplazamiento** — convierto los dígitos uno por uno y, si el desplazamiento ya no cabe en `int`, devuelvo 0 como nombre inválido.

```text
slot_temporal("t268435455") -> 0
slot_temporal("t99999999999") -> 0
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Un número de temporal grande desborda el desplazamiento** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(L) en tiempo para `slot_temporal`, con L los dígitos del nombre, y O(1) para `registro_de_trabajo`. Memoria O(1). Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Un número de temporal grande desborda el desplazamiento.** *Lo que hice:* convierto los dígitos uno por uno y, si el desplazamiento ya no cabe en `int`, devuelvo 0 como nombre inválido.
>
> **Lo que me llevo.** Nadie va a tener 268 millones de temporales en una función, pero un desplazamiento equivocado en ensamblador significa escribir en una parte de la pila que no es tuya. Prefiero que la función diga "inválido" a que entregue una dirección inventada. Por lo demás, la IA resolvió bien esta sesión.

---
**Firma digital:** pablouriellopez68-sketch