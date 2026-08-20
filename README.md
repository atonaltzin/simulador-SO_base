# 🖥️ Simulador de Funciones del Sistema Operativo

Simulador web interactivo desarrollado como recurso didáctico para la asignatura de **Sistemas Operativos**.

El proyecto permite visualizar de manera simplificada cómo un sistema operativo participa en la administración de los principales recursos de una computadora, mostrando la relación entre las aplicaciones, el procesador, la memoria RAM y los dispositivos de entrada/salida.

---

## 🎯 Objetivo

Facilitar la comprensión inicial de las funciones de un sistema operativo mediante una representación visual e interactiva.

El simulador busca que el estudiante comprenda que el sistema operativo actúa como intermediario entre:

**Usuario → Aplicaciones → Sistema Operativo → Hardware**

y que es responsable de administrar los recursos necesarios para la ejecución de los programas.

---

## ⚙️ Funciones representadas

### 🔌 Inicio del sistema

El simulador comienza con el equipo apagado.

Al presionar **Encender sistema**, se representa de manera simplificada el proceso de inicialización:

- Inicialización del procesador.
- Inicialización de memoria RAM.
- Detección del disco.
- Detección del teclado.
- Detección del mouse.
- Inicialización de la interfaz de red.
- Carga de controladores.
- Inicialización de servicios.
- Inicio del sistema operativo.

Una consola permite observar los eventos durante este proceso.

---

### 🖥️ Ejecución de aplicaciones

Una vez iniciado el sistema, pueden ejecutarse diferentes aplicaciones:

- 📝 Procesador de textos
- 🌐 Navegador
- 🎵 Reproductor multimedia
- 💻 Terminal

Cuando se ejecuta una aplicación, el simulador representa cómo el sistema operativo:

1. Recibe la solicitud de ejecución.
2. Mantiene el programa en ejecución.
3. Le proporciona acceso al procesador.
4. Asigna espacio en memoria RAM.

Cada aplicación puede detenerse individualmente.

Cuando una aplicación termina, el espacio de memoria utilizado es liberado.

---

## 🧠 Administración del procesador

Cuando existen varias aplicaciones abiertas, el simulador muestra visualmente cómo el sistema operativo distribuye el uso del procesador entre ellas.

> Esta representación es conceptual y no implementa todavía un algoritmo real de planificación de procesos.

El objetivo es introducir la idea de que el sistema operativo administra el acceso de los programas al procesador.

---

## 💾 Administración de memoria

El simulador representa gráficamente la memoria RAM dividida entre:

- Sistema operativo.
- Aplicaciones abiertas.
- Memoria disponible.

Al abrir aplicaciones aumenta el espacio utilizado.

Al detenerlas, el sistema operativo libera el espacio correspondiente.

Los valores utilizados son **representativos y no corresponden al consumo real de las aplicaciones**.

---

## ⌨️ Administración de dispositivos

El simulador incluye diferentes dispositivos de entrada y salida:

- Disco
- Teclado
- Mouse
- Red
- USB

Durante el arranque, algunos dispositivos son detectados e inicializados por el sistema.

También es posible simular la conexión y desconexión de dispositivos mientras el sistema se encuentra funcionando.

Esto permite representar el papel del sistema operativo en la comunicación entre hardware y aplicaciones.

---

## 🔌 Conexión de dispositivos durante la ejecución

La memoria USB permite representar de manera sencilla la incorporación de un dispositivo después del inicio del sistema.

Cuando se conecta:

**USB → Sistema Operativo → Detección del dispositivo**

Cuando se desconecta:

**USB → Desconexión → Sistema Operativo detecta el cambio**

Este comportamiento permite introducir el concepto de administración dinámica de dispositivos.

---

## 📋 Registro de actividad

El simulador incorpora un registro donde se muestran eventos como:

- Inicio del sistema.
- Ejecución de aplicaciones.
- Detención de aplicaciones.
- Asignación y liberación de recursos.
- Conexión de dispositivos.
- Desconexión de dispositivos.

Esto permite observar las acciones realizadas durante la simulación.

---

## 🧩 Arquitectura conceptual

El simulador representa de manera simplificada la siguiente relación:

                USUARIO
                   │
                   ▼
              APLICACIONES
                   │
                   ▼
        ┌─────────────────────┐
        │  SISTEMA OPERATIVO  │
        │       NÚCLEO        │
        └─────────────────────┘
            │       │       │
            ▼       ▼       ▼
           CPU      RAM     E/S
                            │
                  ┌─────────┼─────────┐
                  ▼         ▼         ▼
               Disco      Teclado    Red
               Mouse       USB       ...

---

## 🛠️ Tecnologías utilizadas

El proyecto está desarrollado únicamente con tecnologías web:

- HTML5
- CSS3
- JavaScript

No requiere:

- Base de datos.
- Servidor web.
- Framework.
- Instalación de dependencias.

---

## 🚀 Ejecución

Descarga o clona el repositorio.

Si el proyecto contiene un único archivo:

`index.html`

puede abrirse directamente desde cualquier navegador web moderno.

También puede publicarse utilizando servicios de alojamiento para sitios estáticos como **GitHub Pages**.

---

## 📚 Uso didáctico

Este simulador fue diseñado como material introductorio para la asignatura de **Sistemas Operativos**.

Puede utilizarse antes de abordar temas más específicos como:

- Procesos.
- Estados de los procesos.
- PID.
- Planificación del procesador.
- Administración de memoria.
- Sistemas de archivos.
- Entrada y salida.
- Servicios.
- Administración de dispositivos.

El objetivo de esta primera versión es que el estudiante comprenda primero:

> **¿Qué administra un sistema operativo?**

antes de estudiar:

> **¿Cómo lo administra internamente?**

---

## ⚠️ Alcance del simulador

Este proyecto es una **representación didáctica simplificada**.

No reproduce internamente el funcionamiento real de:

- Kernel.
- Scheduler.
- Controladores.
- Gestión física de memoria.
- Interrupciones.
- Procesos reales del sistema.

Los tiempos, porcentajes de memoria y eventos mostrados tienen fines educativos.

---

## 🔮 Evolución del proyecto

El simulador podrá ampliarse posteriormente para incorporar:

- PID.
- Estados de los procesos.
- Cola de procesos.
- Procesos bloqueados.
- Prioridades.
- Algoritmos de planificación.
- Round Robin.
- FCFS.
- SJF.
- Memoria virtual.
- Paginación.
- Interrupciones.
- Sistemas de archivos.
- Servicios del sistema.

De esta manera, el simulador podrá evolucionar conforme avance el contenido de la asignatura.

---

## 👨‍🏫 Propósito académico

Proyecto desarrollado como recurso educativo para apoyar el aprendizaje práctico y visual de los conceptos fundamentales de **Sistemas Operativos**.

Su propósito es complementar la explicación teórica y las prácticas realizadas posteriormente sobre un sistema Linux real mediante **Ubuntu Server**.

---

## 📄 Licencia

Proyecto desarrollado con fines educativos.

Puede utilizarse y modificarse para actividades académicas y de aprendizaje.