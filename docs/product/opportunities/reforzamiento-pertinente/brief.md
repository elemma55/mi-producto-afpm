---
status: active
created: 2026-12-07 00:00
updated: 2026-12-09
---

# Oportunidad: reforzamiento-pertinente

## Enunciado

Los alumnos de alemán de prepa repasan fuera de clase con material y en formatos que no
corresponden a lo que su examen les va a pedir, y sin una señal de cuándo están listos.
Por eso llegan al parcial habiendo "estudiado" y pierden puntos en temas que creían dominar.

**Por qué ahora:** ya hay evidencia real (12 entrevistas, encuesta con n=36) de que el
problema existe, pero con otra forma de la que se suponía: el fallo está en el formato y la
alineación, no solo en no conocer los puntos débiles. Antes de construir hay que decidir
qué mecanismo lo ataca.

## Segmento y personas

Alumnos de prepa privada en México (15–18 años) que cursan alemán como materia; sus padres
como pagadores.

| Persona | Tipo | ¿Sufre el problema? |
|---------|------|---------------------|
| Mariana Ortega | primary | ✅ Sí — derived de 3–4/8 alumnos reales y la encuesta: formato, material desalineado, sin señal de "listo" (reemplaza a Sofía Reyes, retirada) |
| Patricia Gutiérrez | tertiary | ✅ Indirectamente — paga y no puede verificar el avance (validada por gabriela-trevino.md, derived) |
| Marco Fischer | tertiary | ❌ No lo sufre — responde la creencia #4 (profesores como canal de confianza) |
| Andrés Villanueva | primary | ❌ Fuera de esta oportunidad — sin parciales escolares; su problema (estudiar solo sin retroalimentación) va en una oportunidad aparte |
| Diego Morales | negative | ❌ No |

**Personas faltantes (con evidencia real):** el alumno que solo quiere aprobar (Bruno) como
persona negativa del segmento, y el alumno que llega de otra escuela con desventaja
(Renata, hijo de Valeria), posible subsegmento de mayor dolor. → `/derive-personas`.

## Señales

| Señal | Procedencia |
|-------|-------------|
| 7/8 alumnos fallan cuando el examen cambia el formato de lo practicado | `real` |
| Solo 2/8 alumnos tienen un criterio objetivo para saber si están listos | `real` |
| 5/16 frustraciones por material que no corresponde a lo visto en clase; 4/8 alumnos abandonaron una herramienta por eso | `survey`, `real` |
| 7/8 usuarios de YouTube salieron peor de lo esperado | `survey` |
| Gramática: 38% en la encuesta, principal solo para 2/8 entrevistados; comprensión auditiva y escritura pesan igual | `survey`, `real` |
| 4/8 alumnos no conservan el examen con las respuestas correctas | `real` |
| 4/4 padres pagan solo por una necesidad diagnosticada y acotada | `real` |
| 7/12 padres aceptan $50 o más al mes; 58% de los alumnos no pagaría | `survey` |
| Errores frecuentes en hispanohablantes: declinaciones, género, orden del verbo | `secondary` |
| Ningún competidor genera ejercicios desde los materiales del alumno ni conecta con la fecha del parcial | `secondary` |

Fuentes: evidence/insights/2026-12-09-1808-insights-entrevistas-alumnos-padres.md,
evidence/insights/2026-12-09-1804-analisis-encuesta-reforzamiento.md,
research-secundario.md.

## Resultado de negocio

Retención mensual: porcentaje de alumnos que renuevan su suscripción mes a mes. Riesgo
registrado en la creencia #8: la evidencia muestra uso episódico alrededor de los parciales.

## Restricciones

- Menores de 15 años excluidos.
- Usuarios menores de edad (15–18): cualquier dato personal requiere consentimiento de los padres.
- Los exámenes calificados son dato educativo sensible; hay objeción real a subirlos con
  nombre y matrícula. Almacenamiento y acceso por definir.
- Sin restricción de fecha ni presupuesto declarada.

## Creencias

Viven en `docs/product/overview.md`.

**Referenciadas del registro product-wide:**
- #1 [product] [viability] — Alumnos tienen acceso a sus exámenes calificados
- #2 [product] [value] — Alumnos sin apoyo suficiente fuera de clase (weakened)
- #3 [product] [viability] — Padres sin presupuesto para clases particulares (weakened)
- #4 [product] [value] — Profesores recomendarían lernja

**Propias de esta oportunidad:**
- #7 [opportunity: reforzamiento-pertinente] [value] — Práctica en formato de examen y
  limitada a lo visto en clase reduce los puntos perdidos en los temas practicados
- #8 [opportunity: reforzamiento-pertinente] [viability] — Tras un diagnóstico legible, al
  menos un tercio de los padres paga mensual y retiene dos meses o más

## Agenda de investigación

| Creencia | Instrumento más barato | Decisión que desbloquea | Cuándo |
|----------|------------------------|-------------------------|--------|
| #1 Acceso a exámenes | Pedir a los 10 alumnos opt-in una foto de lo que conservan de su último examen | Qué insumo puede usar la capa de pago | Ya, antes de explorar soluciones |
| #7 Valor | Concierge con 3–5 alumnos del pool la semana antes de un parcial; comparar puntos en temas practicados vs. no practicados | Si el mecanismo formato + alineación vale la pena | Próximo ciclo de parciales |
| #8 Viabilidad | Mostrar a 4–6 padres del pool un diagnóstico real con precio mensual y pedir preventa | Modelo de precio y retención mensual | En paralelo al concierge |
| #4 Profesores | 3–5 entrevistas con profesores de prepa | Si el profesor es canal de confianza | Antes de diseñar distribución |

## Ideas candidatas

*Evaluadas el 2026-12-09 en [solutions.md](solutions.md).*

- **A:** Subir materiales propios (temario, apuntes, exámenes calificados) + IA que genera
  ejercicios por tema y fecha de examen. → `parked` hasta resolver #1 ([solutions.md](solutions.md))
- **B:** Capa gratuita con temario Goethe y selección de temas débiles por nivel, sin subir
  nada. (Antes figuraba como restricción.) → `chosen`, fusionada con C como BC ([solutions.md](solutions.md))
- **C:** Pegar el temario de la semana y practicar en formato de examen, con corrección de un
  error a la vez y su fuente. → `chosen`, fusionada con B como BC ([solutions.md](solutions.md))
- **D:** Diagnóstico concierge para el padre antes del parcial, con plan de dos semanas.
  → `chosen` ([solutions.md](solutions.md))
- **E:** Kit de formato de examen distribuido por el profesor en Classroom/Teams.
  → `parked` hasta entrevistar profesores (#4) ([solutions.md](solutions.md))
