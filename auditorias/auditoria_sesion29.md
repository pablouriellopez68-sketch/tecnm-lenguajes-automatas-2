# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Pablo Uriel Desiderio López  
**Matrícula:** 24531372  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Esta sesión me salió sin errores, pero tuve que entender cómo borrar líneas sin usar otro arreglo. Usé dos posiciones: `i` lee cada línea y `escribe` marca dónde va la siguiente que sobrevive. Cuando una línea se queda, la copio a `lineas[escribe]` con `strcpy` y avanzo `escribe`; cuando está muerta, la brinco con `continue` y el hueco se cierra solo.
>
> Lo que más pensé fue el orden de la variable `muerto`. Primero reviso si la línea es una etiqueta, porque una etiqueta siempre está viva y termina la zona muerta. Después de copiar la línea reviso si es un `GOTO` o un `RETURN` y apenas ahí marco `muerto = 1`. Así el salto se conserva y solo se borra lo que viene después.
>
> También entendí por qué hay que comparar la palabra completa: si solo reviso que la línea empiece con `GOTO`, una variable llamada `GOTOX` se tomaría como salto y se borraría código vivo. Por eso uso una función auxiliar que revisa que después de la palabra venga un espacio o el fin de la línea.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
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
Implementa exactamente estas declaraciones de api_sesion29.h, sin alterarlas:

int eliminar_muerto(char lineas[][64], int n);

Reglas del contrato:
- Una etiqueta termina en dos puntos y siempre es alcanzable: corta la zona muerta.
- El GOTO y el RETURN se conservan; solo se descarta lo que viene después.
- Compacta en el mismo arreglo y no cambies el orden de las instrucciones que sobreviven.

Indica la complejidad en tiempo y memoria.

[OUTPUT]
Entrega únicamente el código C y el análisis de complejidad.
No incluyas explicación en prosa fuera de los comentarios del código.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion29.h"
#include <string.h>

static int es_etiqueta(const char *s) {
    size_t n = strlen(s);
    return n > 0 && s[n - 1] == ':';
}

static int corta_flujo(const char *s) {
    return strncmp(s, "GOTO", 4) == 0 || strncmp(s, "RETURN", 6) == 0;
}

int eliminar_muerto(char lineas[][64], int n) {
    if (lineas == NULL || n <= 0) return 0;
    int escribe = 0, muerto = 0;
    for (int i = 0; i < n; i++) {
        if (es_etiqueta(lineas[i])) muerto = 0;
        if (muerto) continue;
        if (escribe != i) strcpy(lineas[escribe], lineas[i]);
        escribe++;
        if (corta_flujo(lineas[i])) muerto = 1;
    }
    return escribe;
}
```

**Modelo usado:** Claude (Anthropic).

**Complejidad declarada por el modelo:** O(n) en tiempo, con n las líneas, porque cada línea se revisa una vez, y O(1) de memoria extra: compacta en el mismo arreglo.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables

### Salida del harness

Ejecutado en Google Colab.

Contra la implementación propia de la Fase 1 (`test_artesano`):

```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

Contra el código devuelto por la IA (`test_ia`):

```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks* (en la versión corregida; ver hallazgos).
* [x] La complejidad teórica coincide con la implementada.

**Entorno:** GCC 13.3.0 (Ubuntu 24.04), compilado con `-std=c11 -Wall -Wextra -Werror`. Para los casos extra usé además `-fsanitize=address,undefined`.

*Nota de transparencia:* para buscar casos borde fuera del harness me apoyé en Claude para escribir los programas de prueba extra; cada resultado de abajo lo corrí y lo revisé.

La IA recorre las líneas con un índice de escritura, descarta lo que viene después de un `GOTO` o `RETURN` hasta la siguiente etiqueta, conserva el salto y compacta en el mismo arreglo sin cambiar el orden. Pasa los seis casos. Lo que revisé es cómo reconoce los saltos y las etiquetas.

### Hallazgo 1: Una variable que empieza con GOTO o RETURN borra código vivo

La IA usa `strncmp(s, "GOTO", 4)`, que solo mira las primeras letras. Una variable llamada `GOTOX` o `RETURN_VAL` se toma como salto y todo lo que sigue se borra:

```text
variables GOTOX y RETURN_VAL -> quedan 1 de 4 lineas: "GOTOX = 1"
```

### Hallazgo 2: Cualquier cosa que termine en dos puntos se toma como etiqueta

La IA solo revisa el último carácter. `"L1 :"`, con un espacio, no es una etiqueta válida, pero corta la zona muerta y deja vivo el código que sigue:

```text
etiqueta con espacio "L1 :" -> quedan 3: "GOTO L1" "L1 :" "_t1 = 2"
```

### Resultados tras endurecer la implementación

Mismas pruebas extra contra la versión corregida:

**Una variable que empieza con GOTO o RETURN borra código vivo** — reviso que `GOTO` y `RETURN` sean la palabra completa, seguida de un espacio o del fin de la línea.

```text
variables GOTOX y RETURN_VAL -> quedan 4 de 4 lineas: "GOTOX = 1" "_t0 = GOTOX + 2" "RETURN_VAL = _t0" "_t1 = RETURN_VAL"
```

**Cualquier cosa que termine en dos puntos se toma como etiqueta** — una etiqueta es `L` seguida de dígitos y dos puntos, sin nada más.

```text
etiqueta con espacio "L1 :" -> quedan 1: "GOTO L1"
```

Y el harness sigue en verde con la versión corregida:

```text
RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

| Caso borde | IA | Corregido | ¿Lo prueba el harness? |
| :--- | :--- | :--- | :--- |
| Los casos del harness | Pasa | Pasa | Sí |
| **Una variable que empieza con GOTO o RETURN borra código vivo** | **FALLA** | Pasa | No |
| **Cualquier cosa que termine en dos puntos se toma como etiqueta** | **FALLA** | Pasa | No |

**Complejidad verificada:** O(n) en tiempo, con n las líneas, porque cada línea se revisa una vez, y O(1) de memoria extra: compacta en el mismo arreglo. Los chequeos que agregué son comparaciones constantes y no cambian el orden, salvo donde lo indico.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> **1. Una variable que empieza con GOTO o RETURN borra código vivo.** *Lo que hice:* reviso que `GOTO` y `RETURN` sean la palabra completa, seguida de un espacio o del fin de la línea.
>
> **2. Cualquier cosa que termine en dos puntos se toma como etiqueta.** *Lo que hice:* una etiqueta es `L` seguida de dígitos y dos puntos, sin nada más.
>
> **Lo que me llevo.** Eliminar código muerto es peligroso porque borra instrucciones. Si se equivoca hacia el lado de conservar, el programa solo queda más grande; si se equivoca hacia el lado de borrar, el programa hace otra cosa. El error de la IA con `GOTOX` es del segundo tipo. Aprendí que para reconocer palabras clave hay que comparar la palabra completa, no solo el principio.

---
**Firma digital:** pablouriellopez68-sketch