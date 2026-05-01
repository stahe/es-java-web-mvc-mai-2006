# Desarrollo web MVC en Java

Este repositorio contiene recursos y ejercicios que te ayudarán a aprender los fundamentos del desarrollo web en Java, utilizando **servlets** y **páginas JSP**.

> [!CONSEJO]
> **Accede al curso completo:** [https://stahe.github.io/es-java-web-mvc-mai-2006/](https://stahe.github.io/es-java-web-mvc-mai-2006/)

---

## 📖 Introducción

El objetivo de este recurso es cubrir los conceptos fundamentales de la programación web en Java a través de una arquitectura **MVC de tres capas**. Este documento se basa en el artículo de enero de 2005 «Desarrollo web en Java con Eclipse y Tomcat», añadiendo:
* El uso del complemento **Eclipse WTP**.


* Una estructura basada en la **arquitectura de tres capas**.


* Un ejemplo práctico utilizando un **SGBD**.



## 🏗️ Arquitectura de la aplicación

El proyecto sigue una estructura de tres capas para garantizar la modularidad y la estabilidad del código:

**Capa web [web]** | Interfaz que permite al usuario controlar la aplicación y recibir información.

**Capa de negocio [business]** | Contiene la lógica de negocio. Independiente de la interfaz (web, consola, etc.), es la capa más estable.

**Capa de acceso a datos [DAO]** | Gestiona el acceso a datos persistentes (SGBD) o datos externos (sensores, red).


## 🚀 Métodos de aprendizaje

Existen varios enfoques posibles para este contenido, que van desde el más rápido hasta el más eficaz:

1. **Enfoque para usuarios experimentados:** Instala las herramientas y prueba el código descargado directamente (solo para desarrolladores familiarizados con Eclipse/WTP).


2. **Enfoque rápido:** Copia y pega el código siguiendo el documento. Te permite avanzar rápidamente, pero algunos conceptos pueden seguir resultándote «misteriosos».


3. **Enfoque guiado:** Idéntico al método 2, pero consulta el documento de referencia `[ref1]` (Introducción a la programación web en Java) siempre que se indique.


4. **Enfoque recomendado:** Escribe todo el código a mano mientras lees con atención. Este es el método más eficaz para comprender la lógica y corregir tus propios errores de sintaxis.

