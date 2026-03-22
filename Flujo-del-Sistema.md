# Flujo del Sistema

> *El Centro no se crea — emerge cuando dos docentes comparten estudiantes y ambos les ponen agenda.*

---

## Tres capas de gestión

### Admin — Infraestructura

| Función | Detalle |
|---------|---------|
| Instituciones | Multi-tenant, configuración por institución |
| Aplicaciones | Qué simuladores están activos en el desktop |
| Docentes | Crear cuentas de staff |
| Cursos | Estructura organizacional (docente gestiona contenido) |
| Pacientes base | Pool de pacientes simulados del sistema |

### Docente — Pedagogía

| Función | Detalle |
|---------|---------|
| Unidades de aprendizaje | Objetivos claros y verificables |
| Actividades | Semanales, diarias, o por sesiones cortas |
| Crear pacientes | Compartidos o privados (configurable por admin) |
| Registrar estudiantes | **CSV** con contraseña temporal = identificador |
| Agenda | Visibilidad cruzada con otros docentes |
| Configuración de sesión | Cooperación, artefactos por equipo (invisible para estudiante) |

### Estudiante — El día clínico

| Estado | Qué puede hacer |
|--------|----------------|
| **Sin agenda** | Explorar simuladores libremente. Sin pacientes. Sin Karime. |
| **Con agenda** | Día clínico completo |

---

## Flujo del día clínico

```
 Abrir agenda
    │
    ▼
 Llamar paciente ──→ Paciente aparece en chat (voz, personalidad)
    │                 Karime inicia timer de presión
    ▼
 Hacer exámenes ───→ Simuladores muestran datos del paciente
    │                 Eventos se registran en timeline
    ▼
 Crear evolución ──→ Ficha clínica MINSAL (motivo, anamnesis, examen, plan)
    │
    ▼
 ¿Derivar? ────────→ Interconsulta a otra especialidad
    │
    ▼
 Finalizar ────────→ Log de memoria del paciente
    │                 Karime avisa del siguiente
    ▼
 Reuniones ────────→ Actas + planes de mejora
```

---

## El Centro Emergente

Nadie dice "voy a crear un Centro". No hay botón para eso.

El Centro **aparece** cuando:
1. Docente A tiene curso con estudiantes [1, 2, 3]
2. Docente B tiene curso con estudiantes [2, 3, 4]
3. Ambos agendan citas
4. Docente A ve que estudiantes 2 y 3 tienen citas de Docente B

**La agenda es global por estudiante, no por curso.**

### Detección de conflictos

Si Docente A agenda audiometría a las 10:00 para María, y Docente B agenda OCT a las 10:00 para María → conflicto marcado, ambos lo ven.

---

## Supervisión docente

| Mecanismo | Descripción |
|-----------|-------------|
| **Tablero** | Quién se presentó, quién atiende, quién se atrasó |
| **Checkpoints** | Paciente no se retira hasta validación del docente |
| **Configurable** | Principiantes: más checkpoints. Avanzados: menos |

---

## La clínica nunca cierra

El Centro es permanente. Los procesos pedagógicos tienen inicio y fin. Cuando terminan, los estudiantes simplemente dejan de asistir. Se guardan estadísticas para ver evolución.
