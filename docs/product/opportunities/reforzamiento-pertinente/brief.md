---
status: active
created: 2026-12-07 00:00
---

# Oportunidad: reforzamiento-pertinente

## Enunciado

Los estudiantes de alemán de preparatoria (15–19 años) y adultos autónomos invierten
tiempo de repaso que no se traduce en resultado: practican sin saber cuáles temas son
sus puntos débiles reales, llegan al examen habiendo "estudiado" y aun así reprueban
o bajan promedio — porque ninguna herramienta conecta su material real con práctica
pertinente a tiempo.

**Por qué ahora:** el producto está en etapa de idea, sin usuarios ni señales `real`.
Esta oportunidad es la hipótesis central que justifica construir lernja — validarla o
descartarla es la primera decisión.

## Segmento y personas

| Persona | Tipo | ¿Sufre el problema? |
|---------|------|---------------------|
| Sofía Reyes | primary | ✅ Sí — repasa apuntes en papel, no sabe qué temas son sus puntos débiles, invierte tiempo y falla los casos |
| Andrés Villanueva | primary | ✅ Sí — estudia solo en huecos del día, sin exámenes calificados, no sabe dónde está parado hasta el mock test |
| Patricia Gutiérrez | secondary | ✅ Indirectamente — ve que su hija "ya estudió" y reprueba; sufre el costo como frustración, no como experiencia de estudio |
| Marco Fischer | tertiary | ⚠️ Lo observa en su grupo — no lo sufre, pero puede confirmar qué tan frecuente es |
| Diego Morales | negative | ❌ No — sin fecha de examen, el costo de tiempo-sin-resultado no le importa |

**Persona faltante:** no hay representación del alumno adulto trabajador (Andrés) validada
con evidencia real. La persona existe como sintética; pendiente de contraste con usuarios
reales.

## Señales

| Señal | Procedencia |
|-------|-------------|
| Alumnos repasan apuntes y hacen ejercicios del libro; Duolingo no les ayuda con gramática | `unverified` |
| Crear listas en Quizlet consume el tiempo de repaso sin que el alumno estudie con ellas | `unverified` |
| Los errores más frecuentes en hispanohablantes son declinaciones, género y orden de verbos — lo que Duolingo no trabaja en profundidad | `secondary` |
| Andrés estudia solo y no tiene exámenes calificados — no sabe dónde falla hasta el mock test | `synthetic` |
| Los profesores observan que los alumnos no practican entre clases y el avance se reinicia cada sesión | `synthetic` |

Sin señales `real` aún. La agenda de investigación apunta directamente a este hueco.

## Resultado de negocio

Adquisición y conversión freemium → pago: porcentaje de alumnos que renuevan tras su
primer parcial usando lernja. Sin resultado percibido no hay retención ni revenue.

## Restricciones

- Menores de 15 años excluidos (restricción de apps para ese segmento)
- Capa gratuita debe seguir el temario oficial del Goethe-Institut
- Los exámenes calificados subidos son dato educativo sensible — almacenamiento y acceso por definir
- Sin restricción de fecha ni presupuesto declarada

## Creencias

Las creencias viven en `docs/product/overview.md`. Las que tocan esta oportunidad:

**Referenciadas del registro product-wide:**
- [product] [value] #1 — Alumnos sin apoyo suficiente fuera de clase
- [product] [viability] #2 — Padres sin presupuesto para clases particulares

**Propias de esta oportunidad (registradas en overview):**
- [opportunity: reforzamiento-pertinente] [value] — Los alumnos que reciben ejercicios
  alineados a sus temas débiles y fecha de examen perciben una mejora en su resultado
  y la atribuyen a la práctica con lernja
- [opportunity: reforzamiento-pertinente] [viability] — El problema es suficientemente
  doloroso para que al menos un segmento pague antes de ver resultados, solo con la
  promesa de práctica pertinente

## Agenda de investigación

| Creencia | Instrumento más barato | Decisión que desbloquea | Cuándo |
|----------|----------------------|------------------------|--------|
| [product][value] #1 — alumnos sin apoyo fuera de clase | 5–8 entrevistas con alumnos tipo Sofía, semana previa a un parcial | ¿Vale la pena construir el core loop? | Antes de cualquier desarrollo |
| [product][viability] #2 — padres sin presupuesto para clases particulares | 5 entrevistas cortas (10 min) con padres tipo Patricia | Modelo de precio: ¿alternativa o competencia? | Misma semana que las de alumnos |
| [opp][value] — perciben mejora y la atribuyen a lernja | Prototipo mínimo con 3–5 alumnos en ciclo de un parcial | ¿Construir el ciclo error → ejercicio o pivotar mecanismo? | Después de validar las dos anteriores |
| [opp][viability] — disposición a pagar antes de ver resultados | Landing page con pricing real + entrevistas a padres sobre intención de pago | Confirmar modelo freemium vs. pago directo | Paralelo al prototipo |

## Ideas candidatas

*No evaluadas — punto de partida para `/explore-solutions`.*

- **Candidata A:** App con carga de materiales personales (temario, apuntes, exámenes
  calificados) + motor de IA que genera ejercicios por tema y fecha de examen
- **Candidata B:** Capa gratuita con temario Goethe + selección de temas débiles por
  nivel, sin subir nada
