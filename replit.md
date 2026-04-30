# Programadores para la Paz — Semana 2, Día 5

## Project Overview
A static HTML/CSS educational project for the "Programadores para la Paz" (Programmers for Peace) program. It contains a community participation web form ("Formulario Participa") focused on accessibility, clear language, data minimization, and responsible information handling.

## Project Structure
```
/
├── README.md                          # Main instructions and project overview
├── instrucciones/                     # Supplementary guidance files
│   └── guia-practica-semana2-dia5.txt
└── semana2/                           # Core activity directory (served as web root)
    ├── index.html                     # Community participation form
    ├── styles.css                     # Form styles
    ├── checklist-accesibilidad.txt    # Accessibility verification task
    └── reflexion-verificacion.txt     # Ethical reflection task
```

## Tech Stack
- **Frontend**: Static HTML5 + CSS3
- **Server (dev)**: Python's built-in HTTP server (`python3 -m http.server`)
- **Deployment**: Static site deployment via Replit

## Running the App
- The workflow "Start application" serves `semana2/` on port 5000
- Command: `python3 -m http.server 5000 --directory semana2`

## Deployment
- Target: static
- Public directory: `semana2/`
