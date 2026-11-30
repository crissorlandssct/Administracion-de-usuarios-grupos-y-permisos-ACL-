Benjamin Gonzalez y Cristián Ardiles 3°A
# 🔐 Administración de usuarios, grupos y permisos ACL

**Manual técnico educativo – Grupo 7**

Proyecto educativo desarrollado para estudiantes de 3.º Medio de Formación Técnico Profesional, enfocado en la administración de usuarios, grupos y permisos de acceso en sistemas operativos Linux y Windows.

## 📌 Descripción del proyecto

Este proyecto consiste en un manual técnico interactivo que explica cómo administrar usuarios, grupos y permisos mediante comandos de consola, utilizando los sistemas operativos Linux y Windows.

El objetivo es comprender la importancia de la seguridad informática y el control de acceso a archivos y directorios mediante permisos tradicionales y listas de control de acceso (ACL).

El manual incluye explicaciones teóricas, tutoriales prácticos, ejemplos de comandos, actividades guiadas y evaluaciones interactivas.

## 🎯 Objetivos

- Comprender la administración de usuarios y grupos.
- Aprender a configurar permisos de archivos y carpetas.
- Utilizar permisos POSIX (`rwx`) en Linux.
- Administrar permisos NTFS mediante `icacls` en Windows.
- Implementar listas de control de acceso (ACL).
- Verificar y solucionar problemas relacionados con los permisos.

## 🛠️ Tecnologías y herramientas utilizadas

| Tecnología | Utilización |
|---|---|
| HTML5 | Estructura del manual web. |
| Tailwind CSS | Diseño y estilos de la interfaz. |
| JavaScript | Funciones e interacciones del sitio. |
| Linux | Administración de usuarios, grupos y permisos. |
| Windows | Administración de permisos NTFS. |
| GitHub | Publicación y almacenamiento del proyecto. |

## 📚 Contenido del manual

El proyecto está organizado en las siguientes secciones:

1. **Introducción:** importancia del control de acceso y la seguridad del sistema.
2. **Objetivos:** conocimientos que se desarrollan durante el manual.
3. **Fundamentos técnicos:** usuarios, grupos, permisos POSIX, NTFS y ACL.
4. **Herramientas y comandos:** comandos esenciales para administrar permisos.
5. **Tutorial Linux:** creación de usuarios, grupos, carpetas y configuración de permisos con `chmod`, `chown` y `setfacl`.
6. **Tutorial Windows:** administración de usuarios, grupos y permisos NTFS mediante `icacls`.
7. **Laboratorio guiado:** ejercicios prácticos sobre matrices de acceso y herencia de permisos.
8. **Evidencias:** procedimientos paso a paso para comprobar las configuraciones.
9. **Diagnóstico:** identificación y solución de errores frecuentes.
10. **Evaluación:** cuestionario interactivo y retos prácticos.
11. **Bibliografía:** fuentes de consulta y herramientas utilizadas.

## 💻 Comandos principales

### Linux

```bash
# Crear un usuario
sudo useradd -m ana

# Crear un grupo
sudo groupadd ventas

# Agregar un usuario a un grupo
sudo usermod -aG ventas ana

# Cambiar el propietario de un archivo
sudo chown ana:ventas informe.txt

# Modificar permisos
sudo chmod 750 carpeta

# Asignar permisos ACL
sudo setfacl -m u:ana:rwx carpeta

# Consultar permisos ACL
getfacl carpeta
```

### Windows (CMD)

```cmd
:: Crear un usuario
net user ana * /add

:: Crear un grupo local
net localgroup ventas /add

:: Agregar usuario al grupo
net localgroup ventas ana /add

:: Crear una carpeta
mkdir C:\Empresa

:: Asignar permisos al grupo
icacls C:\Empresa /grant ventas:(OI)(CI)M

:: Verificar permisos
icacls C:\Empresa
```

## 🚀 Cómo utilizar el proyecto

1. Descargar o clonar este repositorio.
2. Extraer los archivos si se descargó en formato ZIP.
3. Abrir la carpeta del proyecto.
4. Buscar el archivo `code.html`.
5. Abrirlo con un navegador web como Google Chrome, Microsoft Edge o Firefox.
6. Navegar por las distintas secciones del manual.

**Importante:** el sitio utiliza Tailwind CSS mediante CDN, por lo que se necesita conexión a Internet para cargar correctamente sus estilos.

## 📂 Estructura del proyecto

```text
stitch_manual_acl_y_usuarios/
│
├── manual_t_cnico_acl_design_system.md
│
└── manual_t_cnico_acl_grupo_7/
    └── code.html
│
└── README.md
```

## 👨‍💻 Autores

**Grupo 7**

- Cristian
- Benjamin González

**Curso:** 3.º Medio A  
**Área:** Formación Técnico Profesional  
**Asignatura:** Administración y configuración de sistemas operativos.

## 📖 Finalidad educativa

Este proyecto busca fortalecer los conocimientos prácticos sobre administración de sistemas operativos, seguridad informática y gestión de permisos, permitiendo aplicar los conceptos aprendidos mediante ejercicios y ejemplos reales.

---

⭐ **Proyecto educativo – Grupo 7 | Administración de usuarios, grupos y permisos ACL**
