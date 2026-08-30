# Manual de Desarrollo

## Arquitectura y Tecnologías
Este proyecto se basa en **Python** como lenguaje central para asegurar compatibilidad multiplataforma entre Windows y Linux manteniendo una única base de código. 

La elección de **PyQt6** se debe a que, a diferencia de otras librerías GUI en Python como Tkinter, PyQt6 incluye componentes avanzados (`QTextBrowser`, `QWebEngineView`) que facilitan la representación de contenido HTML resultante de la conversión de documentos Markdown, ofreciendo una experiencia de lectura muy superior.

## Empaquetado y Distribución
Se ha decidido usar **PyInstaller** para la compilación del código fuente. PyInstaller toma los scripts y las dependencias (PyQt6, markdown) y los encapsula en un ejecutable monolítico, lo que evita que el usuario final deba lidiar con entornos virtuales o instalación de dependencias en Python.

### Estrategia de Instaladores
1. **Windows:** Se utilizará un ejecutable generado por PyInstaller que a su vez se empaquetará utilizando **Inno Setup**. La responsabilidad de Inno Setup no solo es extraer los archivos en `Archivos de Programa`, sino también manipular el registro de Windows (`HKEY_CLASSES_ROOT`) para añadir la aplicación al menú contextual "Abrir con" de los archivos `.md`.
2. **Linux:** Se utilizará PyInstaller para generar el binario y, posteriormente, se puede distribuir como archivo `.deb` o AppImage, gestionando los archivos `.desktop` correspondientes para asegurar la integración con el menú contextual de los exploradores de archivos de Linux (como Nautilus o Dolphin).
