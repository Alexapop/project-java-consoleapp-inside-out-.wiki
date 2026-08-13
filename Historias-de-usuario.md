## Historias de usuario

# Criterios de aceptación — Mi Diario

## 1. Añadir un momento vivido

**Historia de usuario**
**Como** usuario
**Quiero** añadir un momento vivido
**Para** poder visualizarlo cuando necesite recordarlo.

### Criterios de aceptación

**CA1 — Añadir un momento correctamente**
**Dado** que el usuario ha accedido correctamente a la aplicación
**Y** se encuentra en el menú principal
**Cuando** selecciona la opción de añadir un momento
**Y** introduce un título válido
**Y** introduce una fecha válida para el momento vivido
**Y** introduce una descripción
**Y** selecciona una de las emociones disponibles
**Entonces** el sistema debe registrar el nuevo momento
**Y** asignarle automáticamente un identificador único
**Y** registrar automáticamente la fecha de creación
**Y** mostrar el mensaje: **"Momento vivido añadido correctamente."**

**CA2 — Título obligatorio**
**Dado** que el usuario está creando un momento
**Cuando** deja el título vacío
**Entonces** el sistema no debe guardar el momento
**Y** debe informar al usuario de que el título es obligatorio.

**CA3 — Fecha inválida**
**Dado** que el usuario está creando un momento
**Cuando** introduce una fecha que no cumple el formato establecido o que no existe
**Entonces** el sistema no debe guardar el momento
**Y** debe solicitar una fecha válida.

**CA4 — Emoción válida**
**Dado** que el usuario está creando un momento
**Cuando** selecciona una emoción
**Entonces** únicamente se deben aceptar las emociones: Alegría, Tristeza, Ira, Asco, Miedo, Ansiedad, Envidia, Vergüenza, Aburrimiento o Nostalgia.

---

## 2. Recuperar la lista de momentos vividos

**Historia de usuario**
**Como** usuario
**Quiero** recuperar la lista de los momentos vividos registrados
**Para** poder repasarlos.

### Criterios de aceptación

**CA1 — Mostrar momentos existentes**
**Dado** que existen momentos registrados
**Cuando** el usuario selecciona la opción de ver todos los momentos disponibles
**Entonces** el sistema debe mostrar la lista completa de momentos registrados.

**CA2 — Información mostrada**
**Dado** que existen momentos registrados
**Cuando** se muestra la lista su identificador, título,fecha del momento, descripción y emoción.

**CA3 — Lista vacía**
**Dado** que no existe ningún momento registrado
**Cuando** el usuario solicita ver todos los momentos
**Entonces** el sistema debe informar de que no existen momentos registrados
**Y** no debe producir ningún error.

---

## 3. Suprimir un momento vivido

**Historia de usuario**
**Como** usuario
**Quiero** suprimir un momento vivido
**Para** evitar duplicados y mantener la lista de momentos organizada.

### Criterios de aceptación

**CA1 — Eliminar un momento existente**
**Dado** que existe un momento registrado con un identificador determinado
**Cuando** el usuario selecciona la opción de eliminar un momento
**Y** introduce su identificador
**Entonces** el sistema debe eliminar dicho momento
**Y** mostrar el mensaje: **"Momento vivido eliminado correctamente."**

**CA2 — Identificador inexistente**
**Dado** que el usuario desea eliminar un momento
**Cuando** introduce un identificador que no corresponde a ningún momento registrado
**Entonces** el sistema no debe eliminar ningún momento
**Y** debe informar de que el momento no ha sido encontrado.

**CA3 — Verificación posterior**
**Dado** que un momento ha sido eliminado correctamente
**Cuando** el usuario consulta posteriormente la lista de momentos
**Entonces** el momento eliminado ya no debe aparecer.

---

## 4. Obtener momentos vividos según su emoción

**Historia de usuario**
**Como** usuario
**Quiero** obtener los momentos vividos según su emoción
**Para** poder visualizarlos.

### Criterios de aceptación

**CA1 — Filtrar por emoción**
**Dado** que existen momentos registrados
**Cuando** el usuario selecciona la opción de filtrar por emoción
**Y** selecciona una emoción válida
**Entonces** el sistema debe mostrar únicamente los momentos asociados a dicha emoción.

**CA2 — Mostrar varios resultados**
**Dado** que existen varios momentos asociados a la misma emoción
**Cuando** el usuario filtra por dicha emoción
**Entonces** el sistema debe mostrar todos los momentos que cumplen el criterio.

**CA3 — Sin resultados**
**Dado** que no existe ningún momento asociado a la emoción seleccionada
**Cuando** el usuario realiza el filtro
**Entonces** el sistema debe informar de que no se han encontrado momentos para esa emoción.

**CA4 — Emoción inválida**
**Dado** que el usuario está seleccionando una emoción
**Cuando** introduce una opción que no corresponde a ninguna de las emociones disponibles
**Entonces** el sistema debe informar de que la opción no es válida
**Y** solicitar nuevamente una emoción válida.

---

## 5. Obtener los momentos vividos en un mes determinado

**Historia de usuario**
**Como** usuario
**Quiero** obtener los momentos vividos en un mes determinado
**Para** poder consultar los recuerdos de ese periodo.

### Criterios de aceptación

**CA1 — Filtrar por mes y año**
**Dado** que existen momentos registrados
**Cuando** el usuario selecciona la opción de filtrar por fecha
**Y** indica un mes y un año válidos
**Entonces** el sistema debe mostrar todos los momentos cuya fecha corresponda al mes y año indicados.

**CA2 — Varios momentos en el mismo mes**
**Dado** que existen varios momentos registrados dentro del mismo mes y año
**Cuando** el usuario realiza el filtro correspondiente
**Entonces** el sistema debe mostrar todos los momentos encontrados.

**CA3 — Mes sin momentos**
**Dado** que no existen momentos registrados en el mes y año seleccionados
**Cuando** el usuario realiza el filtro
**Entonces** el sistema debe informar de que no se han encontrado momentos para ese periodo.

**CA4 — Fecha inválida**
**Dado** que el usuario desea filtrar los momentos por mes
**Cuando** introduce un mes o año con un formato o valor inválido
**Entonces** el sistema debe mostrar un mensaje de error
**Y** solicitar nuevamente un valor válido.

---

## 6. Salir del programa

**Historia de usuario**
**Como** usuario
**Quiero** salir del programa
**Para** poder iniciar otro.

### Criterios de aceptación

**CA1 — Salida correcta**
**Dado** que el usuario se encuentra en el menú principal
**Cuando** selecciona la opción **"Salir"**
**Entonces** el sistema debe finalizar la ejecución de la aplicación correctamente
**Y** mostrar el mensaje: **"Hasta la próxima!!!"**

**CA2 — No continuar después de salir**
**Dado** que el usuario ha seleccionado la opción de salir
**Cuando** el programa muestra el mensaje de despedida
**Entonces** el menú principal no debe volver a mostrarse
**Y** la aplicación debe finalizar.

---

# Refinamiento de historias de usuario

## 7. Modificar datos de un momento vivido

**Historia de usuario**
**Como** usuario
**Quiero** modificar cualquier dato de un momento vivido, como título, descripción, emoción o fecha del momento
**Para** mantener mi diario actualizado cuando necesite corregir o ampliar información.

### Criterios de aceptación

**CA1 — Seleccionar un momento existente**
**Dado** que existe un momento registrado
**Cuando** el usuario selecciona la opción de modificar un momento
**Y** introduce un identificador válido
**Entonces** el sistema debe localizar el momento correspondiente
**Y** permitir modificar sus datos.

**CA2 — Modificar uno o varios campos**
**Dado** que el usuario ha seleccionado un momento existente
**Cuando** modifica el título, descripción, emoción, fecha o varios de estos campos
**Entonces** el sistema debe guardar los nuevos valores
**Y** conservar sin cambios los campos que no hayan sido modificados.

**CA3 — Actualización de la fecha de modificación**
**Dado** que un momento ha sido modificado correctamente
**Cuando** el sistema guarda los cambios
**Entonces** debe actualizar automáticamente la fecha de modificación
**Y** mantener sin cambios la fecha de creación.

**CA4 — Mensaje de confirmación**
**Dado** que los cambios realizados son válidos
**Cuando** se completa la modificación
**Entonces** el sistema debe informar al usuario de que el momento ha sido modificado correctamente.

**CA5 — Identificador inexistente**
**Dado** que el usuario desea modificar un momento
**Cuando** introduce un identificador que no existe
**Entonces** el sistema no debe modificar ningún dato
**Y** debe informar de que el momento no ha sido encontrado.

**CA6 — Valores inválidos**
**Dado** que el usuario está modificando un momento
**Cuando** introduce una fecha inválida, una emoción inexistente o un título vacío
**Entonces** el sistema no debe guardar esos cambios
**Y** debe informar del error correspondiente.

---

## 8. Generar un archivo de momentos vividos en formato CSV

**Historia de usuario**
**Como** usuario
**Quiero** generar la lista completa de momentos vividos en un archivo CSV
**Para** guardar, compartir o analizar mis recuerdos fuera de la aplicación.

### Criterios de aceptación

**CA1 — Exportación correcta**
**Dado** que existen momentos registrados
**Cuando** el usuario selecciona la opción de exportar los momentos a CSV
**Entonces** el sistema debe generar un archivo con formato `.csv`
**Y** debe incluir todos los momentos registrados.

**CA2 — Datos incluidos**
**Dado** que se genera el archivo CSV
**Cuando** se escriben los momentos en el archivo
**Entonces** cada registro debe incluir el identificador, título, descripción, emoción, fecha del momento, fecha de creación y fecha de modificación.

**CA3 — Cabecera del archivo**
**Dado** que se genera un archivo CSV
**Cuando** el archivo es creado
**Entonces** la primera línea debe contener los nombres de las columnas correspondientes a los datos exportados.

**CA4 — Confirmación de exportación**
**Dado** que el archivo se ha generado correctamente
**Cuando** finaliza el proceso de exportación
**Entonces** el sistema debe informar al usuario de que el archivo CSV ha sido generado correctamente.

**CA5 — Lista vacía**
**Dado** que no existen momentos registrados
**Cuando** el usuario intenta generar el archivo CSV
**Entonces** el sistema debe informar de que no existen momentos para exportar
**Y** no debe producir ningún error.

**CA6 — Error durante la creación del archivo**
**Dado** que ocurre un problema durante la creación o escritura del archivo
**Cuando** el sistema no puede completar la exportación
**Entonces** debe informar al usuario de que no se ha podido generar el archivo CSV.

---

## 9. Acceso protegido por contraseña

**Historia de usuario**
**Como** usuario
**Quiero** acceder a mi diario únicamente mediante una contraseña
**Para** asegurar que mis momentos vividos estén protegidos y solo yo pueda consultarlos.

### Criterios de aceptación

**CA1 — Solicitud de contraseña**
**Dado** que el usuario inicia la aplicación
**Cuando** el programa comienza su ejecución
**Entonces** el sistema debe solicitar una contraseña antes de mostrar el menú principal.

**CA2 — Contraseña correcta**
**Dado** que el sistema solicita una contraseña
**Cuando** el usuario introduce la contraseña correcta
**Entonces** el sistema debe permitir el acceso al diario
**Y** mostrar el menú principal.

**CA3 — Contraseña incorrecta**
**Dado** que el sistema solicita una contraseña
**Cuando** el usuario introduce una contraseña incorrecta
**Entonces** el sistema debe denegar el acceso al diario
**Y** informar de que la contraseña es incorrecta.

**CA4 — Protección de los datos**
**Dado** que el usuario todavía no se ha autenticado correctamente
**Cuando** intenta acceder a la aplicación
**Entonces** el sistema no debe mostrar los momentos almacenados
**Y** no debe permitir añadir, consultar, modificar, eliminar, filtrar o exportar momentos.

**CA5 — Acceso después de autenticarse**
**Dado** que el usuario ha introducido correctamente la contraseña
**Cuando** la autenticación finaliza
**Entonces** debe disponer de acceso a todas las funcionalidades permitidas de la aplicación.

***

## Ejemplo de interacción con la consola

```
My diario:
1. Añadir momento
2. Ver todos los momentos disponibles
3. Eliminar un momento
4. Filtrar los momentos
5. Salir
Seleccione una opción: 1

Ingrese el título: Un día en el parque de atracciones
Ingresa la fecha (dd/mm/year): 01/05/2024
Ingrese la descripción: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus sed eros vel massa scelerisque convallis interdum ut purus.

Selecciona una emoción:
1. Alegría
2. Tristeza
3. Ira
4. Asco
5. Miedo
6. Ansiedad
7. Envidia
8. Vergüenza
9. Aburrimiento
10. Nostalgia
Ingrese su opción: 1
Momento vivído añadido correctamente.

My diario:
1. Añadir momento
2. Ver todos los momentos disponibles
3. Eliminar un momento
4. Filtrar los momentos
5. Salir
Seleccione una opción: 2

Lista de momentos vividos:
1. Ocurrio el: 01/01/2024. Título: Un día en el parque de atracciones. Descripción: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus sed eros vel massa scelerisque convallis interdum ut purus. Emoción: Alegría

My diario:
1. Añadir momento
2. Ver todos los momentos disponibles
3. Eliminar un momento
4. Filtrar los momentos
5. Salir
Seleccione una opción: 3

Ingresa el identificador del momento: 1
Momento vivído eliminado correctamente.

My diario:
1. Añadir momento
2. Ver todos los momentos disponibles
3. Eliminar un momento
4. Filtrar los momentos
5. Salir
Seleccione una opción: 4

Filtar por ...:
1. Emoción
2. Fecha
Ingrese una opción: 1

Selecciona una emoción:
1. Alegría
2. Tristeza
3. Ira
4. Asco
5. Miedo
6. Ansiedad
7. Envidia
8. Vergüenza
9. Aburrimiento
10. Nostalgia
Ingrese su opción: 1

Lista de momentos vividos:
1. Ocurrio el: 01/01/2024. Título: Un día en el parque de atracciones. Descripción: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus sed eros vel massa scelerisque convallis interdum ut purus. Emoción: Alegría

My diario:
1. Añadir momento
2. Ver todos los momentos disponibles
3. Eliminar un momento
4. Filtrar los momentos
5. Salir
Seleccione una opción: 4

Filtrar por ...:
1. Emoción
2. Fecha
Ingrese una opción: 2

Ingrese la fecha (dd/mm/year): 01/01/2024

Lista de momentos vividos:
1. Ocurrio el: 01/01/2024. Título: Un día en el parque de atracciones. Descripción: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus sed eros vel massa scelerisque convallis interdum ut purus. Emoción: Alegría

My diario:
1. Añadir momento
2. Ver todos los momentos disponibles
3. Eliminar un momento
4. Filtrar los momentos
5. Salir
Seleccione una opción: 5

Hasta la próxima!!!


```
