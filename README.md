# HomeSolution - Sistema de Gestión de Proyectos

Sistema de gestión desarrollado en Java para la administración de proyectos de mantenimiento y construcción de la empresa "HomeSolution".

## Descripción

Este proyecto permite administrar el ciclo de vida de proyectos de refacción, desde el alta del cliente y la creación de tareas, hasta la asignación de empleados y el cálculo final de costos.

El sistema resuelve problemáticas de negocio como la gestión de empleados (contratados vs. planta permanente), control de retardos, cálculo de costos con penalizaciones/bonificaciones y asignación de recursos.

## 🚀 Funcionalidades Principales

* **Gestión de Proyectos:**
    * Alta de proyectos con múltiples tareas y estimación de días.
    * Seguimiento de estado: Pendiente, Activo, Finalizado.
    * Control de fechas (Estimada vs. Real).
* **Gestión de Recursos Humanos:**
    * Registro de empleados de Planta y Contratados (Polimorfismo).
    * Asignación de empleados a tareas basada en disponibilidad.
    * **Algoritmo de Eficiencia:** Funcionalidad para asignar automáticamente al empleado con menos retrasos históricos.
* **Cálculo de Costos:**
    * Lógica de negocio compleja para calcular el costo final del proyecto.
    * Inclusión de costos de mano de obra, bonus por eficiencia y penalizaciones por retraso en la entrega.
* **Interfaz Gráfica (GUI):**
    * Formularios de carga y tablas de visualización de estado.

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Java (JDK 17+)
* **Estructuras de Datos:** Collections (HashMap, ArrayList, HashSet)
* **Testing:** JUnit (Pruebas unitarias)
* **IDE:** Eclipse

## 📂 Estructura del Proyecto

El proyecto está organizado en paquetes para separar responsabilidades:

* `entidades`: Contiene el modelo de dominio (Cliente, Empleado, Proyecto, Tarea).
* `gui`: Contiene todas las vistas y la lógica de interfaz (Forms, Paneles).
* `test`: Pruebas unitarias para asegurar el correcto funcionamiento de la lógica.

---
