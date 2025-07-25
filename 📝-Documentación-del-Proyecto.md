📌 Proyecto: Gestor de Tareas

Descripción:
Este es un mini proyecto desarrollado como práctica final del curso de GitHub. Se trata de una aplicación básica en Python que permite crear, listar y eliminar tareas desde la terminal.

🔧 Funcionalidades
✅ Agregar tareas
✅ Listar tareas
✅ Eliminar tareas
✅ Salir del programa

📁 Estructura del Proyecto

gestor-tareas/
├── gestor_tareas.py           # Código fuente principal
├── README.md                  # Descripción general del proyecto
└── .github/
    └── workflows/
        └── linter.yml         # Acción para análisis automático con flake8


🧪 Análisis Estático del Código
Para asegurar la calidad del código, se usó la herramienta flake8. Esta se ejecuta automáticamente mediante GitHub Actions.


✔️ Proceso:
1. Se instaló flake8 localmente con pip
2. Se ejecutó el análisis del archivo con:
flake8 gestor_tareas.py
3. Se corrigieron errores detectados (estilo, espacios, indentación)
4. Se configuró una acción automática para que flake8 se ejecute cada vez que se hace un push.

⚙️ GitHub Actions
Se implementó un archivo de workflow (.github/workflows/linter.yml) con la siguiente configuración:
name: Python Lint

on: [push, pull_request]

jobs:
  flake8-lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.x'
      - name: Install flake8
        run: pip install flake8
      - name: Run flake8
        run: flake8 gestor_tareas.py

Este flujo garantiza que cualquier cambio en el código sea verificado automáticamente para mantener buenas prácticas.

📌 Lecciones Aprendidas
* Uso adecuado de Git y GitHub
* Manejo de ramas, commits y pushes
* Documentación con README y Wiki
* Implementación de análisis estático (flake8)
* Automatización con GitHub Actions



