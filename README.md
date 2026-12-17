# Gestor de tareas con inteligencia artificial

## Actividad 5 - Diseño Web II

**Estudiante:** Juan Carlos Choque Huallpa

## Descripción

Aplicación web de gestión de tareas desarrollada con Vue 3,
Composition API, Vite e inteligencia artificial local mediante Ollama.

El proyecto permite organizar actividades, establecer prioridades,
clasificar tareas y consultar a un asistente de inteligencia artificial
para mejorar la productividad.

## Repositorio original

https://github.com/mukhlisakhusanboyeva/Todo-List

Se conserva el historial original del repositorio y se amplían
sus funcionalidades mediante nuevas características y mejoras visuales.

## Tecnologías utilizadas

- Vue 3
- Composition API
- Vite
- JavaScript
- HTML5
- CSS3
- LocalStorage
- Node.js
- npm
- Ollama
- Qwen2.5-Coder 1.5B
- MiniOS Linux
- Git y GitHub

## Funcionalidades CRUD

| Operación | Funcionalidad |
|---|---|
| Create | Crear nuevas tareas |
| Read | Visualizar, buscar y filtrar tareas |
| Update | Editar contenido, categoría, prioridad y estado |
| Delete | Eliminar tareas con confirmación |

Las tareas se almacenan mediante LocalStorage, permitiendo
conservar la información después de recargar la página.

Cada dirección y puerto mantiene su propio almacenamiento.

## Características adicionales

- Interfaz moderna y adaptable.
- Modo claro y oscuro.
- Estadísticas de tareas.
- Indicador de progreso.
- Categorías y prioridades.
- Buscador de tareas.
- Filtros de tareas pendientes y completadas.
- Asistente de inteligencia artificial.
- Historial de conversación durante la sesión.

## Integración con Ollama

El asistente utiliza el modelo qwen2.5-coder:1.5b,
desarrollado por el equipo Qwen de Alibaba Cloud.

Las consultas se realizan mediante la API local de Ollama,
utilizando el endpoint /api/chat.

La inteligencia artificial recibe las tareas como contexto
para generar recomendaciones, establecer prioridades y
proponer planes de trabajo personalizados.

Las respuestas a las consultas son generadas directamente
por el modelo de inteligencia artificial.

El procesamiento se realiza localmente, sin depender de
servicios de inteligencia artificial en la nube.

La inteligencia artificial no modifica las tareas automáticamente.

## Requisitos de instalación

- MiniOS Linux.
- Node.js 18 o superior.
- npm.
- Git.
- Ollama.

## Instalación del proyecto

Clonar el repositorio:

```bash
git clone https://github.com/choquehuallpajuancarlos-commits/actividad5-disenoweb2-choque.git
cd actividad5-disenoweb2-choque
npm ci
```

Descargar el modelo de inteligencia artificial:

```bash
ollama pull qwen2.5-coder:1.5b
ollama list
```

Si el servicio Ollama no está ejecutándose:

```bash
ollama serve
```

Verificar el servicio:

```bash
curl http://127.0.0.1:11434/api/tags
```

## Ejecución de la aplicación

### Puerto 5173 - Desarrollo

```bash
npm run dev
```

### Puerto 8080 - Vista previa de la compilación

```bash
npm run build
npm run preview
```

Ambos servidores están configurados para escuchar
en la dirección 0.0.0.0.

## Direcciones de acceso

| Entorno | Dirección |
|---|---|
| Desarrollo local | http://localhost:5173 |
| Vista previa local | http://localhost:8080 |
| Desarrollo - Universidad | http://172.25.4.220:5173 |
| Vista previa - Universidad | http://172.25.4.220:8080 |
| Desarrollo - Red virtual | http://192.168.56.101:5173 |
| Vista previa - Red virtual | http://192.168.56.101:8080 |

El acceso desde Windows mediante la dirección 192.168.56.101
fue comprobado correctamente en ambos puertos.

La comprobación mediante 172.25.4.220 queda pendiente
hasta disponer de acceso a la red universitaria.

La máquina virtual MiniOS y los servicios correspondientes
deben estar en ejecución para acceder a la aplicación.

## Dificultades encontradas y soluciones

### Error HTTP 403 de Ollama

Durante las pruebas desde Windows, Ollama rechazaba
las solicitudes debido a la cabecera Origin.

Se modificó el archivo vite.config.js para configurar
un proxy hacia el servicio local de Ollama en
127.0.0.1:11434 y retirar dicha cabecera antes de
reenviar las solicitudes.

Esta configuración permite utilizar el asistente
desde los puertos 5173 y 8080.

### Puerto 8080 ocupado

El puerto 8080 estaba siendo utilizado por un contenedor
Docker correspondiente a un proyecto anterior.

Se desactivó el reinicio automático y se detuvo
el contenedor, liberando el puerto para la aplicación.

### Selección del modelo

Se utilizó Qwen2.5-Coder 1.5B debido a sus menores
requisitos de recursos, facilitando su ejecución
dentro de la máquina virtual MiniOS.

## Seguridad

El servicio Ollama funciona localmente mediante un proxy.

No es necesario exponer directamente el puerto 11434
a la red externa.

Los servidores web deben utilizarse únicamente en redes
de confianza y no exponerse públicamente en Internet.

## Evidencias de funcionamiento

Las evidencias se encuentran documentadas en el informe
académico de la Actividad 5.

El informe contiene capturas reales de:

- Interfaz principal de la aplicación.
- Gestión y organización de tareas.
- Consultas respondidas por la inteligencia artificial.
- Acceso a la aplicación desde Windows.

## Relación con el ODS 8

El proyecto se relaciona con el Objetivo de Desarrollo
Sostenible 8: Trabajo decente y crecimiento económico.

La gestión de tareas y la inteligencia artificial local
favorecen la organización, la productividad y el
aprovechamiento de herramientas tecnológicas.

Asimismo, el desarrollo de la aplicación fortalece
las competencias en programación web, integración
de APIs e inteligencia artificial, contribuyendo
a la formación profesional y la empleabilidad.

## Repositorio del proyecto

https://github.com/choquehuallpajuancarlos-commits/actividad5-disenoweb2-choque

## Autor

Juan Carlos Choque Huallpa.
