# Encargo 3 - Programación Web (Flask)

Este repositorio contiene el desarrollo del **Encargo 3** para la asignatura de **Programación Web** de Iplacex. Consiste en una aplicación web interactiva desarrollada con Python y el framework Flask, diseñada para resolver dos ejercicios prácticos mediante formularios web, aplicando herencia de plantillas HTML y estilos con Bootstrap.

## 🛠️ Tecnologías utilizadas

- **Python 3:** Lenguaje de programación principal.
- **Flask:** Framework web para el enrutamiento y la renderización de plantillas.
- **Jinja2:** Motor de plantillas para integrar lógica de Python en HTML mediante `{% extends %}` y `{% block content %}`.
- **Bootstrap:** Framework CSS utilizado para implementar un diseño responsivo y estilizar formularios y botones.
- **HTML5:** Lenguaje utilizado para estructurar la interfaz web.
- **CSS3:** Hoja de estilos personalizada (`style.css`) para complementar el diseño.
- **Entorno virtual (venv):** Herramienta para aislar las dependencias del proyecto.

## 📂 Estructura del proyecto

```text
proyecto-flask/
│
├── .venv/                 # Entorno virtual (no se sube al repositorio)
├── app.py                 # Archivo principal con la lógica y rutas de Flask
├── requirements.txt       # Dependencias del proyecto (Flask)
├── README.md              # Documentación del proyecto
│
├── static/
│   └── style.css          # Hoja de estilos personalizada
│
└── templates/
    ├── base.html          # Plantilla base con estructura HTML y Bootstrap
    ├── index.html         # Menú principal con los dos botones
    ├── ejercicio1.html    # Formulario y resultados de las notas
    └── ejercicio2.html    # Formulario y resultados de los nombres
```

## ⚙️ Descripción de los ejercicios

### Ejercicio 1: Formulario de notas

Permite ingresar tres notas, cada una dentro del rango de 10 a 70, y un porcentaje de asistencia entre 0 y 100.

La aplicación calcula el promedio de las tres notas y evalúa las siguientes condiciones:

- **Aprobado:** Promedio igual o superior a 40 y asistencia igual o superior al 75%.
- **Reprobado:** Si no se cumplen ambas condiciones.

### Ejercicio 2: Comparador de nombres

Permite ingresar tres nombres diferentes y utiliza funciones de Python para identificar cuál contiene la mayor cantidad de caracteres.

El resultado muestra el nombre con mayor longitud y el total de letras que contiene.

## 🚀 Instalación y ejecución local

Sigue los siguientes pasos para descargar e iniciar el proyecto en tu computadora.

### 1. Clonar el repositorio

```bash
git clone https://github.com/EliasFullStack/unidad3-programacion-flask.git
```

### 2. Ingresar al directorio del proyecto

```bash
cd unidad3-programacion-flask
```

### 3. Crear y activar el entorno virtual

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Mac / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 5. Ejecutar la aplicación

```bash
python app.py
```

### 6. Abrir en el navegador

Una vez iniciada la aplicación, ingresa a la siguiente dirección:

```text
http://127.0.0.1:5000
```

## 👨‍💻 Autor

**Elías Antonio Ortiz Gálvez**

Estudiante de Técnico en Informática  
Iplacex
