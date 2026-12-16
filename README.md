# TaskFlow AI — Actividad 5 Diseño Web II

Proyecto académico para Juan Carlos Choque Huallpa. Base original: [Todo-List](https://github.com/mukhlisakhusanboyeva/Todo-List), Vue 3 y Composition API. Se conserva el historial original y las claves LocalStorage `todos` y `name`.

## Instalación en MiniOS Linux

Requisitos: Node.js 18 o 20+ (preferiblemente 22), npm, Git y Ollama. Si Ollama no está instalado: `curl -fsSL https://ollama.com/install.sh | sh`.

```bash
ollama pull qwen2.5-coder:1.5b
ollama list
```

Si el servicio no está iniciado, ejecutar `ollama serve` en otra terminal. Si ya está iniciado, no iniciar una segunda instancia. Verificar con `curl http://127.0.0.1:11434/api/tags`.

En la carpeta del proyecto:

```bash
npm ci
npm run dev
```

Desde Windows: http://172.25.4.220:5173. Para usar también el puerto 8080, en otra terminal dentro del proyecto:

```bash
npm run build
npm run preview
```

Desde Windows: http://172.25.4.220:8080. Ambos servidores escuchan en 0.0.0.0. Verificar la IP con `hostname -I`; la red de la VM debe permitir acceso desde Windows. Si hay firewall activo, permitir TCP 5173 y 8080 únicamente desde la red de confianza. No es necesario exponer 11434. La vista previa es para demostración, no un servidor de producción público. No publicar estos puertos en Internet.

## Integración

`src/Assistant.vue` envía `fetch('/api/chat')` con POST, modelo `qwen2.5-coder:1.5b`, historial, contexto de tareas y prompt de sistema que identifica a Qwen de Alibaba Cloud y distingue el modelo del desarrollador de la aplicación. Vite reenvía la llamada a la API nativa de Ollama en 127.0.0.1:11434 tanto en desarrollo como en vista previa. Se muestran carga, errores, historial de sesión y limpieza. No se usa IA en la nube. El prompt reduce errores de identidad, pero no los elimina.

## CRUD y cambios visuales

Crear con formulario, leer con lista y filtros, actualizar contenido (Enter o salir del campo), categoría, prioridad y estado, eliminar con confirmación. LocalStorage conserva tareas por origen del navegador: los puertos 5173 y 8080 tienen almacenamientos independientes. Se añaden estadísticas, progreso, búsqueda, categorías, prioridades, tema claro/oscuro, interfaz adaptable y panel de chat. La IA recibe las tareas como contexto y no las modifica automáticamente.

## Dificultades y verificación

El acceso desde Windows no puede usar su propio localhost para Ollama: se resuelve mediante proxy en MiniOS. El modelo ligero reduce requisitos de memoria. La compilación Vite se verificó durante la preparación; falta comprobar en la VM real la conexión, respuestas y consola. Probar crear, editar, completar, recargar y eliminar una tarea; preguntar «¿Qué modelo eres?» y «Prioriza mis tareas». Capturar respuestas reales y guardar evidencia en `evidencias/`. No se incluyen capturas simuladas.

## ODS 8

La integración de IA local favorece el trabajo decente y el crecimiento económico al reducir la dependencia de servicios de pago en la nube y permitir que pequeños emprendimientos accedan a herramientas de productividad. También desarrolla competencias en Vue, APIs y modelos de lenguaje que fortalecen la empleabilidad tecnológica.

## Publicación

Crear un repositorio público vacío `actividad5-disenoweb2-choque` en la cuenta `choquehuallpajuancarlos-commits`. El remoto original se conserva como `upstream`. El remoto `origin` apunta al destino previsto, aún no verificado. Ejecutar `git push -u origin main` con la cuenta autorizada. El historial incluye tres commits de preparación además de los originales. Confirmar que la URL de `enlace_github.txt` existe y añadir evidencia antes de comprimir la entrega final, excluyendo node_modules y dist.
