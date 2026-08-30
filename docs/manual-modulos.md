# Manual de Módulos

El proyecto está diseñado bajo una arquitectura modular inicial simple pero extensible. 

*(Actualmente en fase de inicialización. A medida que se escriba el código fuente, los módulos se documentarán aquí).*

## Estructura Proyectada

* **`main.py`**
  * **Responsabilidad:** Punto de entrada de la aplicación.
  * **Funciones:** Iniciar el bucle de la aplicación (`QApplication`) e instanciar la ventana principal.
* **`gui/` (Módulo de interfaz gráfica)**
  * **Responsabilidad:** Manejar la ventana principal, los menús y el visor de contenido.
* **`parser/` (Módulo de procesamiento)**
  * **Responsabilidad:** Leer el archivo en disco, invocar la librería `markdown` y retornar el HTML procesado.
