# 🔒 DLP-Policy-USB-Restriction

Informe técnico sobre la creación e implementación de políticas de **Prevención de Pérdida de Datos (DLP)** y la restricción de dispositivos USB en Windows mediante el Editor de Directivas de Grupo Local.

---

## 📋 Descripción

Este repositorio contiene el informe de la práctica de seguridad informática enfocada en dos áreas principales:

1. **Políticas DLP** — Definición de un marco de clasificación de datos, control de acceso basado en el Principio del Menor Privilegio, monitoreo, auditoría y prevención de filtraciones.
2. **Restricción de dispositivos USB en Windows** — Implementación paso a paso de políticas de grupo (`gpedit.msc`) para denegar el acceso de lectura y escritura a discos extraíbles, con validación mediante usuarios estándar y administradores.

---

## 📁 Contenido del repositorio

```
DLP-Policy-USB-Restriction/
│
├── Informe_DLP_Restriccion_USB.pdf   # Informe completo en formato PDF
├── Informe_DLP_Restriccion_USB.docx  # Informe completo en formato Word
└── README.md                         # Este archivo
```

---

## 🎯 Objetivos

- Comprender el concepto de DLP y su importancia en la protección de datos organizacionales.
- Diseñar políticas de clasificación y control de acceso aplicando el **Principio del Menor Privilegio**.
- Implementar restricciones de acceso a dispositivos USB en Windows a través de directivas de grupo locales.
- Validar las restricciones con diferentes tipos de usuarios (estándar y administrador).
- Investigar cómo habilitar excepciones para usuarios o grupos específicos.

---

## 🛠️ Herramientas utilizadas

| Herramienta | Uso |
|---|---|
| Windows 10 (VM) | Entorno de pruebas |
| VirtualBox + Extension Pack | Soporte de dispositivos USB en la VM |
| `gpedit.msc` | Editor de Directivas de Grupo Local |
| Dispositivo USB físico | Pruebas de restricción y acceso |

---

## 📂 Estructura del informe

### Parte 1 — Políticas de Seguridad DLP
- Introducción al Data Loss Prevention
- Clasificación de datos (Públicos, Internos, Sensibles)
- Acceso y control bajo el Principio del Menor Privilegio
- Monitoreo y auditoría (SIEM, herramientas DLP)
- Prevención de filtraciones (cifrado, control de transferencias)
- Educación y concientización del personal

### Parte 2 — Restricción de Dispositivos USB en Windows
- Configuración de la máquina virtual con soporte USB
- Apertura del Editor de Directivas de Grupo (`gpedit.msc`)
- Navegación a *Sistema > Acceso de almacenamiento extraíble*
- Habilitación de políticas de denegación de lectura y escritura
- Verificación con usuario estándar (acceso denegado) y administrador (acceso permitido)

### Parte 3 — Excepciones para Usuarios Específicos
- Método 1: Filtrado por seguridad en GPO de dominio (Active Directory)
- Método 2: Permisos de registro en equipos locales (`USBSTOR`)
- Verificación de excepciones con distintos usuarios

---

## ⚙️ Pasos clave de la implementación

1. Abrir el cuadro **Ejecutar** (`Win + R`) y escribir `gpedit.msc`.
2. Navegar a **Configuración del equipo > Plantillas administrativas > Sistema > Acceso de almacenamiento extraíble**.
3. Habilitar **Discos extraíbles: denegar acceso de lectura**.
4. Habilitar **Discos extraíbles: denegar acceso de escritura**.
5. Reiniciar la VM para aplicar los cambios.
6. Conectar un USB e intentar acceder con un usuario estándar → se muestra *Acceso denegado*.
7. Acceder con una cuenta administradora → acceso completo confirmado.

---

## 📌 Conceptos clave

- **DLP (Data Loss Prevention):** Conjunto de estrategias y tecnologías para evitar la fuga o pérdida de datos sensibles.
- **Principio del Menor Privilegio:** Cada usuario debe tener acceso únicamente a los recursos estrictamente necesarios para su rol.
- **GPO (Group Policy Object):** Mecanismo de Windows para aplicar configuraciones y restricciones de seguridad a usuarios y equipos.
- **SIEM:** Plataforma de monitoreo y correlación de eventos de seguridad en tiempo real.

---

## 📄 Licencia

Este repositorio es de uso académico. El contenido fue desarrollado como parte de una práctica de la materia de **Seguridad Informática**.
