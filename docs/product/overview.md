# lernja

mode: new · commercial

App que acompaña al estudiante de alemán en dos horizontes de tiempo:
los exámenes de su propia escuela (quizzes y parciales mensuales) y la
certificación oficial Goethe-Institut (A1–C2, Fit in Deutsch, TestDaF,
Goethe-Test PRO). Con base en las fechas conocidas de cada evaluación,
lernja propone ejercicios de reforzamiento dirigidos a los temas y puntos
débiles reales del alumno — con énfasis en gramática, el área que Duolingo
y el repaso de apuntes no cubren en profundidad.

Capa gratuita: el alumno indica su nivel (A1–C2), los temas del temario
Goethe que necesita reforzar y las fechas de sus próximos quizzes o
parciales; lernja genera ejercicios sin necesidad de subir materiales.
Capa de pago: el alumno sube sus propios materiales (temario de su escuela,
apuntes, exámenes calificados) y lernja personaliza los ejercicios a partir
de sus errores reales. Cobro por suscripción mensual o créditos de IA.

## Para quién

Estudiantes de 15–18 años y adultos en México que se preparan para las
certificaciones oficiales de alemán (Fit in Deutsch A1/A2, Goethe-Zertifikat
B1–C2) o para los exámenes regulares de su propia escuela. Sus prepas
adoptan el temario y estándares del Goethe-Institut — la entidad que dicta
los lineamientos de certificación, no el lugar donde estudian. Para el
segmento de preparatoria, el pago lo realizan los padres — directamente
con tarjeta o depositando al alumno. El mercado de menores de 15 años se
descarta por restricciones de uso de apps y reducción significativa del
mercado potencial.

## Referencia de certificaciones Goethe-Institut

| Nivel | Examen adultos | Examen jóvenes | Uso principal |
|-------|---------------|----------------|---------------|
| A1 | Goethe-Zertifikat A1: Start Deutsch 1 | Fit in Deutsch 1 | Visa reagrupación familiar, Au Pair |
| A2 | Goethe-Zertifikat A2 | Fit in Deutsch | Situaciones cotidianas |
| B1 | Goethe-Zertifikat B1 | Goethe-Zertifikat B1 | Nacionalidad alemana, Ausbildung |
| B2 | Goethe-Zertifikat B2 | Goethe-Zertifikat B2 | Empleos calificados, universidades |
| C1 | Goethe-Zertifikat C1 | — | Entornos académicos exigentes |
| C2 | Großes Deutsches Sprachdiplom | — | Dominio nativo, exime prueba adicional |

Notas: Los certificados no caducan. A partir de B1, los módulos son independientes
(se puede repetir solo la destreza reprobada). Certificaciones especializadas:
TestDaF (acceso universitario B2–C1), Goethe-Test PRO (laboral, adaptativo A1–C2),
Goethe-Test PRO Pflege (sector salud, B2).

## Creencias no verificadas

Ordenadas por impacto × incertidumbre — la primera es la siguiente a atacar.

1. [product] [viability] Los alumnos tienen acceso a sus exámenes calificados (con
   respuestas y correcciones) y están dispuestos a subirlos, lo que hace viable el
   insumo de la capa de pago — 4/8 alumnos entrevistados no conservan el examen y hay
   objeciones de privacidad; agregada a partir de
   [evidence/insights/2026-12-09-1808-insights-entrevistas-alumnos-padres.md].

2. [product] [value] Los alumnos de preparatoria no cuentan con apoyo suficiente
   fuera de sus clases de alemán en el colegio y buscarían activamente un
   reforzamiento equivalente a clases particulares — no validado con usuarios reales.
   — weakened by [evidence/insights/2026-12-09-1808-insights-entrevistas-alumnos-padres.md] (2026-12-09)

3. [product] [viability] Los padres no tienen contemplado en su presupuesto el
   costo de clases particulares de alemán adicionales al colegio, lo que convierte
   a lernja en una alternativa y no en un gasto extra — no hay datos de presupuesto
   familiar disponibles.
   — weakened by [evidence/insights/2026-12-09-1808-insights-entrevistas-alumnos-padres.md] (2026-12-09)

4. [product] [value] Los profesores de alemán de preparatorias particulares
   recomendarían lernja a sus alumnos si perciben que complementa su clase en lugar
   de competir con ellas o amenazar su empleo — no se ha hablado con profesores.

5. [product] [value] Los alumnos que suban sus exámenes calificados usarán
   activamente el ciclo de retroalimentación (error → ejercicio generado) en lugar
   de abandonar el flujo tras la primera sesión — riesgo de adopción no probado.

6. [product] [value] La comparación con Duolingo como referencia de precio no es
   relevante para el segmento de preparatorias particulares: los padres no perciben
   Duolingo como una herramienta seria para el aprendizaje de idiomas.
   — weakened by [evidence/insights/2026-12-09-1808-insights-entrevistas-alumnos-padres.md] (2026-12-09)

7. [opportunity: reforzamiento-pertinente] [value] Los alumnos que practican antes de
   un parcial con ejercicios en el formato de su examen y limitados a lo que vieron en
   clase pierden menos puntos en los temas que practicaron que en los que no practicaron,
   y lo atribuyen a esa práctica — no probado.
   (Reformulada 2026-12-09; antes: "perciben una mejora al recibir ejercicios alineados a
   sus temas débiles y fecha de examen".)

8. [opportunity: reforzamiento-pertinente] [viability] Después de ver un diagnóstico
   legible de los errores de su hijo, al menos un tercio de los padres paga una
   suscripción mensual y la mantiene dos meses o más, aunque el uso se concentre en las
   semanas de parcial — no probado.
   (Reformulada 2026-12-09 desde "al menos un segmento paga antes de ver resultados, solo
   con la promesa de práctica pertinente", que quedó weakened by
   [evidence/insights/2026-12-09-1804-analisis-encuesta-reforzamiento.md].)

9. [feature: practica-formato-examen] [value] La semana antes de un parcial, al menos 3 de
   cada 5 alumnos saben qué entra y lo pueden capturar (foto del aviso o de la página) sin
   ayuda del profesor — no probado. Origen:
   [opportunities/reforzamiento-pertinente/solutions.md].

10. [feature: practica-formato-examen] [usability] Sin recordatorios, al menos 3 de cada 5
    alumnos completan dos sesiones de práctica en la semana previa al parcial — no probado.
    Origen: [opportunities/reforzamiento-pertinente/solutions.md].

11. [feature: diagnostico-padre] [value] Un padre que no habla alemán, tras leer el
    diagnóstico, puede decir con sus palabras qué está fallando su hijo y qué se va a
    practicar — no probado. Origen: [opportunities/reforzamiento-pertinente/solutions.md].
