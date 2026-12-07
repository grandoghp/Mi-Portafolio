# Simón · Portafolio de desarrollo

Sitio personal con proyectos de desarrollo web, backend y videojuegos. Permite explorar el código de cada proyecto y conocer las tecnologías utilizadas.

**[Abrir portafolio](https://grandoghp.github.io/Mi-Portafolio/) · [Perfil de GitHub](https://github.com/grandoghp)**

## Proyectos para explorar

| Proyecto | Qué puedes revisar |
| --- | --- |
| [Mesa de ayuda](https://github.com/grandoghp/mesa-ayuda) | Incidencias, historial, SQLite y pruebas HTTP. |
| [Conciliador de inventario](https://github.com/grandoghp/conciliador-inventario) | Validación de CSV, comparación de existencias y pruebas de CLI. |
| [Inventario en Kubernetes](https://github.com/grandoghp/inventory-k8s-app) | API con FastAPI, PostgreSQL, pruebas y despliegue con Docker y Kubernetes. |
| [BodyRun](https://github.com/grandoghp/ABP-alimentacion) | Interfaz web, calculadoras y persistencia local con IndexedDB. |
| [IS-TALLER](https://github.com/grandoghp/IS-TALLER) | Proyecto académico de gestión de productos. |

## Ejecutar localmente

```sh
git clone https://github.com/grandoghp/Mi-Portafolio.git
cd Mi-Portafolio
```

Abre `index.html` en el navegador. También puedes servir la carpeta con `python -m http.server 8000` y entrar a `http://localhost:8000`.

No hay un paso de compilación. Bootstrap, Font Awesome, AOS, Typed.js y Vanta.js se cargan desde CDN y requieren conexión a Internet.

## Organización

```text
index.html      Contenido, navegación y proyectos
css/style.css   Tema oscuro, tarjetas y adaptación visual
js/main.js      Filtros, navegación y efectos opcionales
```

## Decisiones de interfaz

- Filtros por categoría para encontrar proyectos rápidamente.
- Enlaces directos a repositorios con código y documentación.
- Foco visible para navegación con teclado y etiquetas en los controles.
- Texto inicial y fondo legibles aunque no carguen las animaciones.
- Respeto por la preferencia de movimiento reducido.

## Alcance

El sitio nació como trabajo académico de Desarrollo Web y se mantiene como portafolio personal. Los proyectos sin enlace son referencias de trabajo en desarrollo. El acceso de contacto lleva al perfil de GitHub; no hay un servicio de envío de mensajes.
