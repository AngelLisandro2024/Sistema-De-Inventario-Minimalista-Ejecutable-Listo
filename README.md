# 📦 Distribución Ejecutable (.EXE) - Sistema Web Minimalista de Inventario

Paquete ejecutable portátil y autónomo del **Sistema Web Minimalista de Gestión de Inventario**. Esta compilación empaqueta la aplicación web desarrollada en **Python (Flask)**, la base de datos **SQLite** y el frontend en **Bootstrap 5** en un único archivo binario listo para desplegar en sistemas Windows.

Al ejecutarse, el programa arranca un servidor Flask interno en `http://127.0.0.1:5000` y abre automáticamente la interfaz de usuario en el navegador predeterminado.

---

## ✨ Características Principales

* **🚀 Portabilidad Standalone:** Ejecutable listo para usar en Windows sin requerir instalación previa de Python, Flask ni servidores web externos.
* **🌐 Interfaz Web Nativa:** Frontend dinámico con Bootstrap 5, búsqueda en tiempo real e indicadores de stock.
* **💾 Base de Datos Autocontenida:** Generación y gestión automática del archivo de base de datos `inventario.db` en el mismo directorio del ejecutable.
* **📊 Dashboard de Métricas y Reportes:** Visualización del valor total del inventario, stock acumulado y generación de reportes impresos en PDF.
* **⚡ Servidor Embebido:** Despliegue inmediato en entorno local seguro (`127.0.0.1`).

---

## 🛠️ Stack Tecnológico

* **Núcleo App:** Python 3 (Flask + Flask-SQLAlchemy)
* **Frontend:** HTML5, Bootstrap 5, FontAwesome, JavaScript (Jinja2 Templates)
* **Empaquetador:** PyInstaller / Auto PY to EXE
* **Sistemas Compatibles:** Windows x64

---

## 📁 Estructura del Proyecto

```text
Sistema-De-Inventario-Minimalista-Ejecutable-Listo/
├── Sistema Inventario Minimalista.exe   # Aplicación ejecutable autónoma para Windows
└── README.md                            # Documentación del proyecto
```
⚙️ Guía de Uso Rápido
Descargar Ejecutable: Clona el repositorio o descarga el archivo Sistema Inventario Minimalista.exe.

Ejecutar: Haz doble clic sobre el archivo .exe.

Acceso Automatizado: El ejecutable iniciará el servidor local y abrirá la aplicación en tu navegador web.

Persistencia: Los datos ingresados se guardarán automáticamente en el archivo inventario.db que se creará junto al ejecutable.

👨‍💻 Sobre el Desarrollador
Ángel Fernández | T.S.U en Informática

Desarrollador de software backend y creador de aplicaciones ligeras orientadas a la optimización de procesos de negocio.
