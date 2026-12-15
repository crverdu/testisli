## 📖 Descripción

**TestISLI** es un entorno de desarrollo y validación utilizado para diseñar, probar y evaluar la futura página institucional.

Este proyecto funciona como una versión preliminar o *sandbox*, permitiendo que directivos, docentes y responsables institucionales visualicen en tiempo real nuevas funcionalidades, cambios de diseño, mejoras de experiencia de usuario y actualizaciones de contenido antes de su implementación definitiva.

El objetivo es centralizar el proceso de revisión y facilitar la comunicación de observaciones, correcciones y propuestas de mejora durante el desarrollo de la plataforma oficial.

## 🎯 Objetivos del proyecto

- Visualizar prototipos funcionales del sitio institucional.
- Validar la estructura de navegación y experiencia de usuario.
- Probar contenidos académicos y secciones informativas.
- Recibir observaciones y solicitudes de modificación por parte de los responsables institucionales.
- Reducir tiempos de revisión durante el desarrollo.

## 🌐 Demo

Versión de pruebas disponible en:

https://crverdu.github.io/testisli/

## 🛠️ Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript Vanilla
- Tailwind CSS
- Google Fonts
- GitHub Pages

## 🏗️ Arquitectura

El proyecto está desarrollado utilizando una estructura modular basada en componentes HTML independientes cargados dinámicamente mediante JavaScript.

### Componentes principales

```text
components/
├── header.html
├── main-content.html
├── footer.html
├── modals/
│   └── contact-modal.html
└── sections/
    ├── hero-nosotros.html
    ├── cards-system.html
    ├── programas.html
    ├── redes-cta.html
    └── contacto.html
```

Esta organización permite:

- Mantener el código desacoplado.
- Facilitar actualizaciones por sección.
- Mejorar la mantenibilidad del proyecto.
- Agilizar la revisión de contenidos.

## 🚀 Ejecución local

Debido a la carga dinámica de componentes mediante `fetch()`, el proyecto debe ejecutarse desde un servidor web local.

### Python

```bash
python -m http.server 8000
```

### Node.js

```bash
npx serve .
```

Luego abrir:

```text
http://localhost:8000
```

> Abrir directamente el archivo `index.html` puede generar errores de CORS debido a las restricciones del navegador para las peticiones locales.

## 📋 Estado del proyecto

🚧 En desarrollo activo.

Las funcionalidades, contenidos, diseño visual y estructura general pueden sufrir modificaciones en cualquier momento como resultado del proceso de revisión institucional.

## ✅ Flujo de validación

1. Se implementa una propuesta o mejora.
2. Se publica en el entorno de pruebas.
3. Los responsables institucionales revisan los cambios.
4. Se registran observaciones y correcciones.
5. Se realizan ajustes.
6. Una vez aprobados, los cambios se incorporan a la versión definitiva.

## 🤝 Participación

Este repositorio tiene como finalidad principal servir como entorno de validación para el desarrollo del sitio institucional del ISLI.

Las sugerencias y observaciones generadas durante las revisiones forman parte del proceso habitual de mejora continua del proyecto.

## 👨‍💻 Desarrollo

GitHub: https://github.com/crverdu

## 📄 Licencia

Todos los contenidos institucionales, imágenes, marcas y textos pertenecen a sus respectivos propietarios.

El uso de este repositorio está destinado exclusivamente a fines de desarrollo, pruebas y validación del sitio web institucional.
