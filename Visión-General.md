# Visión General

> *LabSim nació para resolver un problema real: los estudiantes de salud no tienen acceso a los equipos que necesitan aprender a usar.*

---

## Qué es LabSim

LabSim es una **plataforma de simulación clínica educativa** donde estudiantes de ciencias de la salud practican con equipamiento médico simulado que replica la experiencia de usar instrumentos reales. No es un sistema de informes ni un tutorial — es una réplica funcional del entorno clínico.

## El problema

| Equipo | Costo USD | Consecuencia |
|--------|-----------|--------------|
| Audiómetro clínico | $5.000 - $15.000 | Estudiantes no practican enmascaramiento |
| Campímetro | $20.000+ | No interpretan defectos de campo visual |
| OCT | $50.000 - $150.000 | No leen scans retinianos |
| VNG | $30.000+ | Nunca ven un nistagmo en vivo |
| Topógrafo corneal | $25.000+ | No reconocen queratocono |

Las universidades tienen pocos equipos y muchos estudiantes. El resultado: los profesionales llegan a sus primeras prácticas sin haber tocado el instrumental de su disciplina.

## La solución

El estudiante **vive un día clínico completo**:

1. Abre la app y ve su **agenda** de pacientes
2. **Llama al paciente** — un personaje con personalidad, voz e historia
3. **Usa los simuladores** que responden con datos del paciente
4. **Crea evoluciones clínicas** en la ficha (norma MINSAL Chile)
5. **Deriva** si es necesario mediante interconsultas
6. **Participa en reuniones clínicas** con compañeros
7. Todo bajo la presión de **Karime**, la secretaria del centro

## Arquitectura — 9 capas

| Capa | Función |
|------|---------|
| **0-1** | Instituciones, usuarios, cursos, inscripción CSV |
| **2** | Agenda global con visibilidad cruzada y conflictos |
| **3-4** | Pacientes vivos (personalidad, memoria, LLM) + simuladores conectados |
| **5-6** | Larissa (ficha clínica real) + Karime (presión de tiempo) |
| **7-8** | Reuniones clínicas, planes de mejora, supervisión con checkpoints |
| **9** | Estadísticas y reportes del centro |

## Roles

| Rol | Responsabilidad |
|-----|-----------------|
| **Admin** | Infraestructura: instituciones, docentes, cursos, apps activas, pacientes base |
| **Docente** | Pedagogía: unidades de aprendizaje, agenda, pacientes, actividades. Crea estudiantes por CSV |
| **Instructor** | Apoyo: ajusta sesiones, supervisa en tiempo real |
| **Estudiante** | El día clínico: atiende pacientes, usa equipos, crea evoluciones, reuniones |

> **El admin gestiona infraestructura. El docente gestiona pedagogía. No se mezclan.**

## Stack tecnológico

| Capa | Tecnología | Propósito |
|------|------------|-----------|
| Frontend | React 19 + TypeScript + Tailwind CSS 4 | UI del escritorio simulado |
| Estado | Zustand + React Hook Form + Zod | Stores reactivos + validación |
| Gráficos | D3.js + SVG + Canvas | Audiogramas, trazas, mapas |
| Runtime | Tauri 2 (Rust) | App nativa multiplataforma |
| Audio | cpal | Síntesis en tiempo real (<10ms) |
| IA | llama.cpp (Qwen) | Pacientes conversacionales, sin nube |
| Voz | Whisper (STT) + Piper (TTS) | Reconocimiento y síntesis offline |
| Servidor | PHP 8.1 + SQLite | API REST, JWT, bcrypt |
