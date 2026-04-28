# Actividad: Asistente de Estudio en Terminal

## 1) Descripción general
En esta actividad vas a **diseñar la propuesta de una práctica temática pequeña** para GitHub Classroom.  
El objetivo principal es que planees y documentes bien tu idea **antes de escribir mucho código**.

Tu propuesta debe enfocarse en un proyecto compacto que pueda desarrollarse con recursos limitados (por ejemplo, versión gratuita de Codex u otra IA con límites de uso).

Debes elegir **un lenguaje principal**:
- ARM64 Assembly
- C
- Python
- Bash

> **Nota importante:** ARM64 Assembly se recomienda **solo para programas muy pequeños** y con alcance bien acotado.

La prioridad de esta actividad es:
1. Documentación clara.
2. Justificación académica y técnica de la idea.
3. Estructura ordenada del repositorio.
4. Plan básico de pruebas.

No se busca un sistema grande ni una solución con infraestructura compleja.

---

## 2) Alcance y restricciones
Para mantener el proyecto viable y evaluable, tu propuesta debe cumplir lo siguiente:

- Ser una práctica **pequeña** y temática.
- Evitar frameworks grandes.
- No usar APIs pagadas.
- No usar bases de datos externas.
- No usar servicios de nube.
- No usar contenedores.
- Evitar dependencias difíciles de instalar.

Ejemplos de temáticas aceptables:
- Mini Toolkit en ARM64
- Asistente de Estudio en Terminal
- Reporteador de Información del Sistema
- Organizador de Archivos
- Juego de Aprendizaje en Línea de Comandos

---

## 3) Entregables del estudiante
Tu repositorio debe incluir, como mínimo, los siguientes archivos:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`

Opcionales:
- `src/`
- `scripts/`
- `tests/`

---

## 4) Estructura recomendada del repositorio
Usa como base la siguiente estructura mínima:

```text
nombre-del-proyecto/
├── README.md
├── docs/
│   ├── propuesta.md
│   ├── caso_de_uso.md
│   ├── estructura_repositorio.md
│   └── plan_de_pruebas.md
├── src/
│   └── main.<ext>
├── scripts/
│   └── run.sh
└── tests/
    └── test_plan.md
```

> `<ext>` debe corresponder al lenguaje elegido (`s`, `c`, `py` o `sh`).

---

## 5) Contenido esperado por archivo

### `README.md`
Incluye:
- Nombre de la práctica.
- Resumen de 5–10 líneas.
- Lenguaje principal seleccionado y justificación breve.
- Instrucciones mínimas para ejecutar (si ya hay prototipo).
- Estructura general del repositorio.

### `docs/propuesta.md`
Incluye:
- Título de la propuesta.
- Problema u oportunidad que atiende.
- Objetivo general.
- 3 objetivos específicos.
- Alcance (qué sí incluye / qué no incluye).
- Lenguaje elegido y motivo de elección.
- Complejidad estimada (baja/media) y por qué.

### `docs/caso_de_uso.md`
Incluye:
- Contexto del usuario.
- Usuario objetivo.
- Escenario principal paso a paso.
- Entradas esperadas.
- Salidas esperadas.
- Criterios de éxito del caso de uso.

### `docs/estructura_repositorio.md`
Incluye:
- Árbol del repositorio (actual o planeado).
- Propósito de cada carpeta/archivo.
- Convenciones de nombres.
- Flujo sugerido de trabajo (ej. editar, ejecutar, probar, documentar).

### `docs/plan_de_pruebas.md`
Incluye:
- Objetivo de pruebas.
- Casos de prueba mínimos (al menos 5).
- Para cada caso: identificador, entrada, procedimiento, resultado esperado.
- Criterios de aceptación final.
- Riesgos o limitaciones conocidas.

---

## 6) Criterios de evaluación sugeridos
| Criterio | Porcentaje |
|---|---:|
| Claridad y calidad de la documentación | 35% |
| Coherencia técnica de la propuesta | 25% |
| Definición del caso de uso | 15% |
| Estructura del repositorio | 15% |
| Calidad del plan de pruebas | 10% |

---

## 7) Guía para Codex (uso recomendado)
Si usas Codex para apoyar tu trabajo, sigue este orden:

1. Planifica primero la estructura completa del repositorio.
2. Genera cada archivo de forma independiente.
3. Asegúrate de incluir **todos** los archivos requeridos.
4. Verifica al final:
   - ¿Hay múltiples archivos?
   - ¿Cada archivo tiene contenido?
   - ¿Se respetó el formato de delimitadores y Markdown?
5. Mantén la salida total debajo de 500 líneas.

---

## 8) Setup Script
No se requiere configuración adicional.

---

## 9) Entrega en GitHub Classroom
1. Crea tu repositorio desde la liga de GitHub Classroom publicada por el docente.
2. Sube todos los archivos solicitados.
3. Confirma que la documentación esté completa y legible.
4. Realiza al menos un commit con mensaje descriptivo (ejemplo: `docs: propuesta inicial de práctica temática`).
5. Entrega dentro de la fecha indicada por el docente.

---

## 10) Recomendaciones finales
- Empieza simple: una buena propuesta pequeña vale más que una idea ambiciosa mal definida.
- Prioriza claridad y orden documental.
- Si decides programar un prototipo, que sea mínimo y coherente con la propuesta.
- Enfócate en que otra persona pueda entender, ejecutar y evaluar tu idea sin depender de herramientas complejas.
