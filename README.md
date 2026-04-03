# 🎮 Juego Pokémon - Trabajo Práctico Algo III

Este repositorio contiene la implementación de un **Simulador de Batallas Pokémon**, desarrollado como Trabajo Práctico para la materia Algoritmos y Programación III. El proyecto implementa la lógica completa de los combates, habilidades, uso de ítems y estadísticas, contando con una Interfaz Gráfica (GUI) desarrollada utilizando **JavaFX** y el patrón de diseño MVC (Modelo-Vista-Controlador).

**El objetivo principal** de este proyecto es aplicar conceptos de diseño orientado a objetos, programación modular, testeo automatizado y uso de herramientas modernas de construcción y gestión de proyectos Java.

## ✨ Características Principales

* **Batallas por Turnos:** Lógica de combates fiel al estilo clásico, con efectividad de tipos elementales.
* **Interfaz Gráfica:** Interfaz moderna e interactiva implementada al 100% en JavaFX.
* **Manejo de Estados:** Condiciones de estado, cambios en estadísticas y mecánicas especiales.
* **Múltiples Datos:** Carga de Pokémones, ítems y habilidades a través de archivos JSON y CSV.

## 🛠️ Tecnologías y Herramientas

* **Lenguaje:** Java 17 o superior (Eclipse Adoptium)
* **Gestor de Dependencias:** Apache Maven 3.6.3 o superior
* **Interfaz Gráfica:** JavaFX (versión 21) y FXML
* **Testing:** JUnit5, Mockito
* **Manejo de JSON/CSV:** org.json, Jackson Databind

## ⚙️ Requisitos Previos

Asegúrate de tener instalados en tu computadora:
- [Java Development Kit (JDK) 17](https://adoptium.net/es/temurin/releases/) o superior.
- [Apache Maven 3.6.3](https://maven.apache.org/) o superior.

## 🚀 Instalación y Ejecución

1. **Clonar el repositorio:**

2. **Limpiar e instalar las dependencias necesarias:**
   ```bash
   mvn clean install
   ```

3. **Ejecutar el juego:**
   
   Al utilizar JavaFX, la forma recomendada con el plugin de Maven incluido es:
   ```bash
   mvn javafx:run
   ```
   *(Alternativamente, puedes usar `mvn exec:java`)*
