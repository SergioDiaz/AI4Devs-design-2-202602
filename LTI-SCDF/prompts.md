# Prompts usados para generar el backlog de LTI

Autor: SG  
Asistente utilizado: ChatGPT / Codex  
Fecha: 2026-04-27

## Prompt 1 - General backlog generation

```text
Act as a Senior Product Manager and Business Analyst. Based on a basic PRD for an online learning platform called LTI, generate a product backlog with user stories. Include priority, business value, acceptance criteria, dependencies, and an effort estimate using Fibonacci story points.
```

## Prompt 2 - Structured user story template

```text
Act as a Product Manager and Business Analyst. Using the following PRD summary for LTI: users can register and log in, students can browse courses and enroll, instructors can create courses and content, students can track progress, and instructors can create assessments and grade submissions. Generate user stories using a consistent template with: ID, title, user role, goal, benefit, acceptance criteria in Given/When/Then format, business rules, dependencies, main data entities, technical notes, priority, and Fibonacci estimate.
```

## Prompt 3 - Prioritized backlog with methodology

```text
Act as a Product Manager preparing an implementation-ready backlog. Based on the LTI user stories, prioritize the backlog using MoSCoW and RICE. Explain the ordering decisions, identify the MVP scope, and separate Must Have, Should Have, Could Have, and Won't Have items. Keep the output concise and suitable for a technical planning session.
```

## Prompt 4 - Technical ticket breakdown

```text
Act as a Technical Product Manager and Engineering Lead. Choose the user story "Student enrollment in a published course" and break it down into implementation tickets. Each ticket must include objective, technical scope, backend/frontend/database tasks, acceptance criteria, dependencies, risks, and estimate using Planning Poker Fibonacci story points and approximate hours.
```

## Prompt con mejor resultado

El mejor resultado fue el Prompt 2. Fue el mas efectivo porque pidio una plantilla concreta, incluyo el resumen del PRD y forzo al asistente a generar criterios de aceptacion, reglas de negocio, dependencias, entidades y estimacion en una misma estructura.

El Prompt 3 funciono mejor como complemento para priorizar, y el Prompt 4 fue util para convertir una User Story en tickets tecnicos listos para planificacion.
