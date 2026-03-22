<h1 align="center">LabSim 3.0</h1>

<p align="center">
  <strong>Plataforma de Simulación Clínica Educativa</strong><br>
  <sub>Simulación realista de equipamiento médico para la formación de profesionales de la salud</sub>
</p>

---

## El día clínico del estudiante

LabSim no es un tutorial ni un sistema de informes. Es la réplica funcional de un **día completo de trabajo** en un centro clínico:

> El estudiante abre su agenda, llama al paciente por micrófono, le hace preguntas, usa los equipos para evaluarlo, registra sus hallazgos en la ficha clínica, lo deriva si es necesario, y participa en reuniones con sus compañeros — todo bajo la presión de Karime, la secretaria que avisa si se atrasa.

Los pacientes tienen **personalidad**, **voz** y **memoria**. Los equipos responden con **datos reales** del paciente. Los docentes diseñan la actividad configurando artefactos y situaciones pedagógicas que el estudiante **no ve** — solo experimenta.

---

## Simuladores activos

| Equipo | ID LabSim | Especialidad |
|--------|-----------|--------------|
| Audiómetro | AU-2000 | Audiología |
| Impedanciómetro | Z-400 | Audiología |
| Logoaudiometría | — | Audiología |
| Emisiones Otoacústicas | — | Audiología |
| Audífonos | — | Audiología |
| Potenciales Evocados (ABR) | — | Otoneurología |
| Electrococleografía | — | Otoneurología |
| Videonistagmografía | VN-200 | Vestibular |
| Video Head Impulse Test | HI-600 | Vestibular |
| Tomografía Coherencia Óptica | — | Oftalmología |
| Campímetro | HFA-III | Oftalmología |
| Retinógrafo | — | Oftalmología |
| Topógrafo de Placido | — | Oftalmología |
| Tomógrafo Scheimpflug | SA-1 | Oftalmología |
| Autorefractómetro | AR-500 | Oftalmología |

---

## Arquitectura del sistema

```
Capa 0-1   Instituciones · Usuarios · Cursos · Inscripción CSV
Capa 2     Agenda global con visibilidad cruzada y detección de conflictos
Capa 3-4   Pacientes vivos (personalidad, memoria, LLM) · Simuladores conectados
Capa 5-6   Larissa (ficha clínica MINSAL) · Karime (presión de tiempo)
Capa 7-8   Reuniones clínicas · Planes de mejora · Supervisión con checkpoints
Capa 9     Estadísticas y reportes del centro
```

---

## Documentación

| | Página | Descripción |
|-|--------|-------------|
| 1 | **[[Visión General]]** | Qué es LabSim, el problema que resuelve, roles, stack tecnológico |
| 2 | **[[Flujo del Sistema]]** | Cómo funciona: admin → docente → estudiante. El Centro emergente |
| 3 | **[[Simuladores]]** | Detalle técnico de cada equipo y modelo de datos del paciente |
| 4 | **[[Pacientes Vivos]]** | Personalidad, voz, memoria, evolución, artefactos en la agenda |
| 5 | **[[Larissa y Centro]]** | Ficha clínica, Karime, reuniones, planes de mejora |
| 6 | **[[Agregar Simulador]]** | Guía paso a paso para crear nuevos módulos |
| 7 | **[[Instalación]]** | Requisitos, setup de desarrollo, estructura del proyecto |

---

## Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Frontend | React 19 · TypeScript · Tailwind CSS 4 · Zustand · D3.js |
| Runtime | Tauri 2 · Rust |
| Audio | cpal (nativo, <10ms latencia) |
| IA | llama.cpp (LLM local) · Whisper (STT) · Piper (TTS) |
| Servidor | PHP 8.1 · SQLite · JWT · bcrypt |
