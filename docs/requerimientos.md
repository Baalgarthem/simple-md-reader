# Requerimientos Técnicos

Este documento define las tecnologías y dependencias necesarias para desarrollar, ejecutar, construir y mantener el proyecto Simple MD Reader.

## Tecnologías Principales

### Python
* **Función:** Lenguaje base del proyecto.
* **Motivo:** Facilidad de desarrollo multiplataforma y amplio ecosistema para GUIs e instaladores.
* **Versión mínima:** 3.10+
* **Instalación:** Descargar desde python.org o mediante gestor de paquetes del OS.

### PyQt6
* **Función:** Framework para la Interfaz Gráfica de Usuario (GUI).
* **Motivo:** Robusto, rápido y con excelente soporte para renderizado de texto enriquecido (HTML/Markdown) y características multiplataforma.
* **Instalación:** `pip install PyQt6`

### Markdown (Librería Python)
* **Función:** Convertir texto Markdown a HTML para visualizarlo en la interfaz.
* **Motivo:** Ligero y estándar para parsing en Python.
* **Instalación:** `pip install markdown`

## Herramientas de Construcción e Instaladores

### PyInstaller
* **Función:** Empaquetar la aplicación en un ejecutable independiente (standalone).
* **Motivo:** Permite distribuir la aplicación a usuarios que no tienen Python instalado, creando ejecutables tanto en Windows como en Linux.
* **Instalación:** `pip install pyinstaller`
* **Comando importante:** `pyinstaller --noconsole --onefile main.py`

### Inno Setup (Solo Windows)
* **Función:** Crear el instalador `.exe` para Windows.
* **Motivo:** Permite registrar la aplicación en el menú contextual de Windows ("Abrir con") modificando el registro (`HKCR`), crear accesos directos y gestionar la desinstalación.
* **Instalación:** Descargar desde jrsoftware.org
* **Configuración esencial:** Script `.iss` para definir rutas, entradas de registro y binario.

## Herramientas Adicionales / Dependencias
Las dependencias en Python se gestionarán mediante un archivo `requirements.txt`.
* **Comando para instalar todo:** `pip install -r requirements.txt`
