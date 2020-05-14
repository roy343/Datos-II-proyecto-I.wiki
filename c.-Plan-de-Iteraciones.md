## Minimal System Span
### Como usuario quiero inicializar la extensión
- Abrir ventana
- Mostrar acciones
- Desplegar opciones
### Como usuario quiero poder acceder a la extensión mediante un comando.
- Habilitar texto
- Recibir comando
- Comparar con los disponibles
- Acceder
### Como usuario quiero llamar al método New de VSPointer.
- Esperar comando
- Acceder a VsPointer
- Llamar metodo
### Como usuario quiero que el Garbage Collector guarde las direcciones de las instancias de VS Pointer.
- Ejecutar garbage collector
- Comprobar método new
- Asignar ID
- Guardar direcciones
### Como usuario quiero poder conectarme a un servidor remoto para guardar los punteros en el heap del servidor.
- Pedir IP, contraseña y puerto del server
- Comprobar si el server existe
- Pasar al siguiente paso
### Como usuario quiero probar la conexión.
- Detectar boton
- Comprobar conexion con el servidor
- Generar archivo json
## Segunda Iteración
### Como usuario quiero ver como se administra la memoria.
- Ejecutar visualizer
- Conectar con garbage collector
- Mostrar representacion del garbage collector
### Como usuario quiero ingresar los datos para ingresar al servidor.
- Pedir nombre de usuario
- Generar boton
### Como usuario quiero guardar los datos en un servidor
- Pedir IP, contraseña y puerto del server
- Encriptar contraseña
- Generar Json de datos
- Asignar ID a Json datos
- Guardar datos
### Como usuario quiero poder extraer elementos del servidor
- Comprobar peticion
- Comparar ID
- Enviar Json
## Tercera Iteración
### Como usuario quiero eliminar referencias.
- Comprobar llamada del destructor
- Eliminar referencia
- Comprobar conteo de referencias
- Liberar VsPointer
### Como usuario quiero ver los datos del VsPointer.
- Tomar VsPointer
- Mostrar tipo, valor, ubicación en memoria y numero de referencia
- Pasar al siguiente