# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Esta sesión ya traía resueltos los ayudantes (`saltar`, `leer_nombre`, `evaluar`), así que lo mío era `ejecutar_programa`: recorrer las sentencias en orden y decidir qué es cada una. Si empieza con `return` (y lo que sigue no es letra, para que `returnx` no cuente), evalúo lo que va después y termino. Si no, debe ser `nombre = expresion`: leo el nombre, reviso que venga el `=`, evalúo la expresión con `evaluar` y la guardo en la tabla. Si la variable ya existe le cambio el valor; si es nueva la agrego, y si la tabla de 16 ya está llena rechazo el programa en lugar de perder la variable. Al final me salto el `;` y sigo con la siguiente sentencia.
>
> Al principio no sabía qué iba en cada hueco y tuve que ir sentencia por sentencia con el ejemplo `x = 5; return x + 3`. Entendí por qué el salto es `p + 6`: son las seis letras de `return`. Me equivoqué en la última línea: puse `*p == fin + 1`, que compara un carácter con un puntero y no compila; lo que había que preguntar era si el carácter actual es `';'`. También borré sin querer toda la celda, incluidos `%%writefile` y los ayudantes, y Colab tomó la función como Python; tuve que volver a pegar la celda completa.
>
> Lo que me llevo es que aquí se juntan todas las fases del curso: leer el texto, reconocer sentencias, guardar símbolos y evaluar expresiones.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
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
Implementa exactamente estas declaraciones de api_sesion40.h, sin alterarlas:

typedef struct { char nombre[16]; long valor; } Variable;

long ejecutar_programa(const char *fuente);

Reglas del contrato:
- Las variables no asignadas valen cero y conservan su valor hasta el final.
- Solo se admiten +, - y *, aplicados una vez por expresión.
- Si no hay return o el programa está vacío, el resultado es cero; NULL también devuelve cero.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion40.h"
#include <ctype.h>
#include <string.h>

#define MAX_VARS 16

static const char *saltar_espacios(const char *p) {
    while (isspace((unsigned char)*p)) p++;
    return p;
}

static const char *leer_ident(const char *p, char *dest) {
    int len = 0;
    while (isalnum((unsigned char)*p) || *p == '_') {
        if (len < 15) dest[len++] = *p;
        p++;
    }
    dest[len] = '\0';
    return p;
}

static long valor_de(const Variable *vars, int n, const char *nombre) {
    for (int i = 0; i < n; i++)
        if (strcmp(vars[i].nombre, nombre) == 0) return vars[i].valor;
    return 0; /* no asignada: vale cero */
}

static const char *atomo(const char *p, const Variable *vars, int n, long *v) {
    p = saltar_espacios(p);
    int signo = 1;
    if (*p == '-') { signo = -1; p = saltar_espacios(p + 1); }
    if (isdigit((unsigned char)*p)) {
        long x = 0;
        while (isdigit((unsigned char)*p)) x = x * 10 + (*p++ - '0');
        *v = signo * x;
    } else if (isalpha((unsigned char)*p) || *p == '_') {
        char nombre[16];
        p = leer_ident(p, nombre);
        *v = signo * valor_de(vars, n, nombre);
    } else {
        *v = 0;
    }
    return p;
}

static long expresion(const char *p, const Variable *vars, int n) {
    long a, b;
    p = atomo(p, vars, n, &a);
    p = saltar_espacios(p);
    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p;
        atomo(p + 1, vars, n, &b);
        if (op == '+') return a + b;
        if (op == '-') return a - b;
        return a * b;
    }
    return a;
}

/* Interpreta sentencias "x = expr;" y "return expr".
 * Tiempo O(L * V) con L la longitud del fuente y V <= 16 variables;
 * memoria O(1) (tabla fija de 16 variables). */
long ejecutar_programa(const char *fuente) {
    if (fuente == NULL) return 0;
    Variable vars[MAX_VARS];
    int n = 0;
    const char *p = fuente;

    while (*p) {
        p = saltar_espacios(p);
        if (*p == '\0') break;
        const char *fin = strchr(p, ';');
        if (strncmp(p, "return", 6) == 0 && !isalnum((unsigned char)p[6]) && p[6] != '_')
            return expresion(p + 6, vars, n);

        char nombre[16];
        const char *q = leer_ident(p, nombre);
        q = saltar_espacios(q);
        if (nombre[0] != '\0' && *q == '=') {
            long v = expresion(q + 1, vars, n);
            int i;
            for (i = 0; i < n; i++)
                if (strcmp(vars[i].nombre, nombre) == 0) break;
            if (i == n && n < MAX_VARS) {
                strcpy(vars[n].nombre, nombre);
                n++;
            }
            if (i < n) vars[i].valor = v;
        }
        if (fin == NULL) break;
        p = fin + 1;
    }
    return 0;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(L · V) en tiempo, con L la longitud del programa y V ≤ 16 variables (cada lectura busca en la tabla), y O(1) en memoria por la tabla fija.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Seis programas representativos (la batería de 10 va en el proyecto)

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA escribió el intérprete completo: separa las sentencias por `;`, reconoce `return` como palabra completa, guarda las asignaciones en una tabla de 16 variables y evalúa expresiones de un operador. Las variables sin asignar valen 0. Pasa los seis casos. Probé nombres largos, más de 16 variables, operadores que no existen y números que no caben en `long`. Como el contrato no tiene un valor de error y dice que un programa sin `return` vale 0, en la versión corregida un programa que no se puede ejecutar bien también devuelve 0.

### Hallazgo 1: Dos nombres largos se vuelven la misma variable

La IA corta los nombres a 15 caracteres sin avisar. `contador_total_a` y `contador_total_b` quedan como `contador_total_` y la segunda asignación pisa a la primera:

```text
"contador_total_a = 1; contador_total_b = 2; return contador_total_a" -> 2
```

### Hallazgo 2: La variable 17 se pierde sin avisar

Cuando la tabla está llena, la IA simplemente no guarda la nueva variable, y después leerla da 0 como si nunca se hubiera asignado. `q + 1` debería valer 10:

```text
17 variables, return q + 1 (q = 9) -> 1
```

### Hallazgo 3: Un operador no admitido se ignora

El contrato solo admite `+`, `-` y `*`. Con `/`, la IA lee el `5` y descarta lo demás sin quejarse, así que `5 / 2` vale 5:

```text
"x = 5 / 2; return x" -> 5
```

### Hallazgo 4: Un número que no cabe en `long` desborda

La lectura del número multiplica por 10 sin revisar, y `9999999999999999999` termina como un negativo cualquiera:

```text
ia_sesion40_c.c:38:50: runtime error: signed integer overflow: 999999999999999999 * 10 cannot be represented in type 'long int'
"x = 9999999999999999999; return x" -> -8446744073709551617
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Dos nombres largos se vuelven la misma variable** — si un nombre pasa de 15 caracteres rechazo el programa en lugar de cortarlo.

```text
"contador_total_a = 1; contador_total_b = 2; return contador_total_a" -> 0
```

**La variable 17 se pierde sin avisar** — si se llena la tabla rechazo el programa en lugar de perder la variable.

```text
17 variables, return q + 1 (q = 9) -> 0
```

**Un operador no admitido se ignora** — si después de la expresión sobra algo que no sea `;` o el final, rechazo el programa.

```text
"x = 5 / 2; return x" -> 0
```

**Un número que no cabe en `long` desborda** — uso `__builtin_mul_overflow` y `__builtin_add_overflow` al leer números y al operar; si desborda, rechazo el programa.

```text
"x = 9999999999999999999; return x" -> 0
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Dos nombres largos se vuelven la misma variable** | **FALLA** | Pasa | No |
| **La variable 17 se pierde sin avisar** | **FALLA** | Pasa | No |
| **Un operador no admitido se ignora** | **FALLA** | Pasa | No |
| **Un número que no cabe en `long` desborda** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(L · V) en tiempo, con L la longitud del programa y V ≤ 16 variables (cada lectura busca en la tabla), y O(1) en memoria por la tabla fija. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Dos nombres largos se vuelven la misma variable.** *Lo que hice:* si un nombre pasa de 15 caracteres rechazo el programa en lugar de cortarlo.
>
> **2. La variable 17 se pierde sin avisar.** *Lo que hice:* si se llena la tabla rechazo el programa en lugar de perder la variable.
>
> **3. Un operador no admitido se ignora.** *Lo que hice:* si después de la expresión sobra algo que no sea `;` o el final, rechazo el programa.
>
> **4. Un número que no cabe en `long` desborda.** *Lo que hice:* uso `__builtin_mul_overflow` y `__builtin_add_overflow` al leer números y al operar; si desborda, rechazo el programa.
>
> **Lo que me llevo.** Esta sesión junta todo el curso: leer el texto, reconocer sentencias, guardar símbolos y evaluar. La IA lo resolvió bien para programas correctos, pero todos sus errores fueron de aceptar en silencio algo que no debía: un nombre cortado, una variable perdida, un operador ignorado, un número desbordado. En un compilador eso es peor que un error de compilación, porque el programa corre y da un resultado equivocado sin que nadie se entere. El problema que me queda es que el contrato no tiene un valor de error, así que tuve que usar 0, que también es un resultado válido.

---
**Firma digital:** pablouriellopez68-sketch