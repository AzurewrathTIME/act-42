# 🎓 Sistema Escolar Integral - Arquitectura Refactorizada (Actividad 42)

¡Bienvenido al sistema definitivo de gestión escolar! Este proyecto es el resultado de la **refactorización general** de todas las actividades anteriores. El objetivo principal de esta versión no fue añadir nuevas funciones, sino **mejorar la arquitectura, el diseño y el código limpio**, dividiendo un servidor monolítico en módulos especializados.

---

## 🏗️ Nueva Arquitectura (Refactorización)

El antiguo archivo `servidor.cpp` de más de 700 líneas ha sido eliminado. Ahora el proyecto está dividido por capas y responsabilidades:

| Capa / Módulo | Archivos | Responsabilidad |
| :--- | :--- | :--- |
| **Punto de Entrada** | `src/main.cpp` | Solo instancia y arranca el servidor (menos de 10 líneas). |
| **Red y Servidor** | `src/Servidor.cpp` | Escucha en el puerto, acepta conexiones y delega. |
| **Protocolo HTTP** | `src/HTTP.cpp` | Parsea peticiones, construye respuestas, maneja MIME types. |
| **Enrutamiento y Auth**| `src/Router.cpp` | Define qué roles pueden acceder a qué rutas. |
| **Modelo de Datos** | `src/Usuario.cpp` | Representa al usuario y valida sus campos. |
| **Persistencia** | `src/BaseDatosTXT.cpp` | Abstrae la lectura/escritura en `cuentas.txt`. |

---

## 📂 Estructura del Proyecto

```text
Mi-Proyecto/
│
├── Makefile           # Compilación automatizada de todo el proyecto
│
├── src/               # Código fuente (.cpp)
│   ├── main.cpp
│   ├── Servidor.cpp
│   ├── HTTP.cpp
│   ├── Usuario.cpp
│   ├── BaseDatosTXT.cpp
│   └── Router.cpp
│
├── include/           # Cabeceras (.h)
│   ├── Servidor.h
│   ├── HTTP.h
│   ├── Usuario.h
│   ├── BaseDatosTXT.h
│   └── Router.h
│
├── public/            # Archivos estáticos (Frontend)
│   ├── index.html
│   ├── panel.html
│   ├── admin.html
│   ├── archivos.html
│   ├── styless.css
│   ├── app.js
│   ├── admin.js
│   ├── mi.png
│   └── fondo.gif
│
└── data/              # Datos persistentes
    ├── cuentas.txt    # Base de datos de usuarios
    └── uploads/       # Carpeta para archivos subidos
