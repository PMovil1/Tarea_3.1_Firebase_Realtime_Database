# Tarea 3.1 — Firebase Realtime Database

Aplicación Android del Grupo 3 de Programación Móvil I para administrar un directorio de empleados. La interfaz está desarrollada con Kotlin y Jetpack Compose. Los registros se guardan en Firebase Realtime Database y la lista se actualiza cuando cambia un empleado.

## Funciones

- Registrar, consultar, editar y eliminar empleados.
- Buscar empleados por nombre o departamento.
- Mostrar el estado de conexión con Firebase y los mensajes de error.

## Datos del empleado

Cada registro incluye un identificador, nombre, apellido, puesto, departamento, correo electrónico, teléfono, salario y fecha de ingreso.

Los empleados se guardan bajo el nodo `empleados`. Al registrar uno, la app usa `push()` para generar una clave única. Esa clave permite editar o eliminar el registro aunque dos empleados tengan el mismo nombre.

## Ejecutar el proyecto

1. Clona el repositorio:

   ```bash
   git clone https://github.com/PMovil1/Tarea_3.1_Firebase_Realtime_Database.git
   ```

2. Abre la carpeta del proyecto en Android Studio y espera a que termine la sincronización de Gradle.
3. Selecciona un emulador o un teléfono Android y pulsa **Run**.

El repositorio incluye `app/google-services.json` con la configuración del proyecto Firebase del grupo.

## Cómo comprobar la sincronización en tiempo real

1. Registra un empleado de prueba desde la app y deja abierta la lista.
2. En la consola de Firebase del grupo, abre **Realtime Database → Datos** y localiza al empleado bajo `empleados`.
3. Cambia su apellido desde la consola y guarda el cambio.
4. Comprueba que el nuevo apellido aparece en el teléfono sin recargar la lista.
5. Elimina el empleado de prueba desde la app y comprueba que su registro desaparece de la consola.

## Archivos principales

| Archivo | Función |
| --- | --- |
| `MainActivity.kt` | Punto de entrada de la aplicación. |
| `Employee.kt` | Modelo del empleado y lógica de búsqueda. |
| `EmployeeDirectory.kt` | Pantalla del directorio. |
| `EmployeeEditor.kt` | Formulario de registro y edición. |
| `EmployeeDirectoryViewModel.kt` | Operaciones del CRUD, escucha de cambios en Firebase y estado de conexión. |
