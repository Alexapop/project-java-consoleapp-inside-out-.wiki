## 1. Añadir un momento vivido

> **Como** usuario<br>
> **Quiero** añadir un momento vivido<br>
> **Para** poder visualizarlo cuando necesite recordarlo.


### Criterios de aceptación

#### CA1 — Añadir un momento correctamente

> **Dado** que el usuario ha accedido correctamente a la aplicación<br>
> **Y** se encuentra en el menú principal<br>
> **Cuando** selecciona la opción de añadir un momento<br>
> **Y** introduce un título válido<br>
> **Y** introduce una fecha válida para el momento vivido<br>
> **Y** introduce una descripción<br>
> **Y** selecciona una de las emociones disponibles<br>
> **Entonces** el sistema debe registrar el nuevo momento<br>
> **Y** asignarle automáticamente un identificador único<br>
> **Y** registrar automáticamente la fecha de creación<br>
> **Y** mostrar el mensaje: **"Momento vivido añadido correctamente."**<br>

#### CA2 — Título obligatorio

> **Dado** que el usuario está creando un momento<br>
> **Cuando** deja el título vacío<br>
> **Entonces** el sistema no debe guardar el momento<br>
> **Y** debe informar al usuario de que el título es obligatorio.<br>

#### CA3 — Fecha inválida

> **Dado** que el usuario está creando un momento<br>
> **Cuando** introduce una fecha que no cumple el formato establecido o que no existe<br>
> **Entonces** el sistema no debe guardar el momento<br>
> **Y** debe solicitar una fecha válida.<br>

#### CA4 — Emoción válida

> **Dado** que el usuario está creando un momento<br>
> **Cuando** selecciona una emoción<br>
> **Entonces** únicamente se deben aceptar las emociones: Alegría, Tristeza, Ira, Asco, Miedo, Ansiedad, Envidia, Vergüenza, Aburrimiento o Nostalgia.<br>

---

## 2. Recuperar la lista de momentos vividos

> **Como** usuario<br>
> **Quiero** recuperar la lista de los momentos vividos registrados<br>
> **Para** poder repasarlos.

### Criterios de aceptación

#### CA1 — Mostrar momentos existentes

> **Dado** que existen momentos registrados<br>
> **Cuando** el usuario selecciona la opción de ver todos los momentos disponibles<br>
> **Entonces** el sistema debe mostrar la lista completa de momentos registrados.<br>

#### CA2 — Información mostrada

> **Dado** que existen momentos registrados<br>
> **Cuando** se muestra la lista su identificador, título,fecha del momento, descripción y emoción.<br>

#### CA3 — Lista vacía

> **Dado** que no existe ningún momento registrado<br>
> **Cuando** el usuario solicita ver todos los momentos<br>
> **Entonces** el sistema debe informar de que no existen momentos registrados<br>
> **Y** no debe producir ningún error.<br>

---

## 3. Suprimir un momento vivido

> **Como** usuario<br>
> **Quiero** suprimir un momento vivido<br>
> **Para** evitar duplicados y mantener la lista de momentos organizada.

### Criterios de aceptación

#### CA1 — Eliminar un momento existente

> **Dado** que existe un momento registrado con un identificador determinado<br>
> **Cuando** el usuario selecciona la opción de eliminar un momento<br>
> **Y** introduce su identificador<br>
> **Entonces** el sistema debe eliminar dicho momento<br>
> **Y** mostrar el mensaje: **"Momento vivido eliminado correctamente."**<br>

#### CA2 — Identificador inexistente

> **Dado** que el usuario desea eliminar un momento<br>
> **Cuando** introduce un identificador que no corresponde a ningún momento registrado<br>
> **Entonces** el sistema no debe eliminar ningún momento<br>
> **Y** debe informar de que el momento no ha sido encontrado.<br>

#### CA3 — Verificación posterior

> **Dado** que un momento ha sido eliminado correctamente<br>
> **Cuando** el usuario consulta posteriormente la lista de momentos<br>
> **Entonces** el momento eliminado ya no debe aparecer.<br>

---

## 4. Obtener momentos vividos según su emoción


> **Como** usuario<br>
> **Quiero** obtener los momentos vividos según su emoción<br>
> **Para** poder visualizarlos.

### Criterios de aceptación

#### CA1 — Filtrar por emoción

> **Dado** que existen momentos registrados<br>
> **Cuando** el usuario selecciona la opción de filtrar por emoción<br>
> **Y** selecciona una emoción válida<br>
> **Entonces** el sistema debe mostrar únicamente los momentos asociados a dicha emoción.<br>

#### CA2 — Mostrar varios resultados

> **Dado** que existen varios momentos asociados a la misma emoción<br>
> **Cuando** el usuario filtra por dicha emoción<br>
> **Entonces** el sistema debe mostrar todos los momentos que cumplen el criterio.<br>

#### CA3 — Sin resultados

> **Dado** que no existe ningún momento asociado a la emoción seleccionada<br>
> **Cuando** el usuario realiza el filtro<br>
> **Entonces** el sistema debe informar de que no se han encontrado momentos para esa emoción.<br>

#### CA4 — Emoción inválida

> **Dado** que el usuario está seleccionando una emoción<br>
> **Cuando** introduce una opción que no corresponde a ninguna de las emociones disponibles<br>
> **Entonces** el sistema debe informar de que la opción no es válida<br>
> **Y** solicitar nuevamente una emoción válida.<br>

---

## 5. Obtener los momentos vividos en un mes determinado


> **Como** usuario<br>
> **Quiero** obtener los momentos vividos en un mes determinado<br>
> **Para** poder consultar los recuerdos de ese periodo.

### Criterios de aceptación

#### CA1 — Filtrar por mes y año

> **Dado** que existen momentos registrados<br>
> **Cuando** el usuario selecciona la opción de filtrar por fecha<br>
> **Y** indica un mes y un año válidos<br>
> **Entonces** el sistema debe mostrar todos los momentos cuya fecha corresponda al mes y año indicados.<br>

#### CA2 — Varios momentos en el mismo mes

> **Dado** que existen varios momentos registrados dentro del mismo mes y año<br>
> **Cuando** el usuario realiza el filtro correspondiente<br>
> **Entonces** el sistema debe mostrar todos los momentos encontrados.<br>

#### CA3 — Mes sin momentos

> **Dado** que no existen momentos registrados en el mes y año seleccionados<br>
> **Cuando** el usuario realiza el filtro<br>
> **Entonces** el sistema debe informar de que no se han encontrado momentos para ese periodo.<br>

#### CA4 — Fecha inválida

> **Dado** que el usuario desea filtrar los momentos por mes<br>
> **Cuando** introduce un mes o año con un formato o valor inválido<br>
> **Entonces** el sistema debe mostrar un mensaje de error<br>
> **Y** solicitar nuevamente un valor válido.<br>

---

## 6. Salir del programa


> **Como** usuario<br>
> **Quiero** salir del programa<br>
> **Para** poder iniciar otro.

### Criterios de aceptación

#### CA1 — Salida correcta

> **Dado** que el usuario se encuentra en el menú principal<br>
> **Cuando** selecciona la opción **"Salir"**<br>
> **Entonces** el sistema debe finalizar la ejecución de la aplicación correctamente<br>
> **Y** mostrar el mensaje: **"Hasta la próxima!!!"**<br>

#### CA2 — No continuar después de salir

> **Dado** que el usuario ha seleccionado la opción de salir<br>
> **Cuando** el programa muestra el mensaje de despedida<br>
> **Entonces** el menú principal no debe volver a mostrarse<br>
> **Y** la aplicación debe finalizar.<br>

---

# Refinamiento de historias de usuario

## 7. Modificar datos de un momento vivido


> **Como** usuario<br>
> **Quiero** modificar cualquier dato de un momento vivido, como título, descripción, emoción o fecha del momento<br>
> **Para** mantener mi diario actualizado cuando necesite corregir o ampliar información.

### Criterios de aceptación

#### CA1 — Seleccionar un momento existente

> **Dado** que existe un momento registrado<br>
> **Cuando** el usuario selecciona la opción de modificar un momento<br>
> **Y** introduce un identificador válido<br>
> **Entonces** el sistema debe localizar el momento correspondiente<br>
> **Y** permitir modificar sus datos.<br>

#### CA2 — Modificar uno o varios campos

> **Dado** que el usuario ha seleccionado un momento existente<br>
> **Cuando** modifica el título, descripción, emoción, fecha o varios de estos campos<br>
> **Entonces** el sistema debe guardar los nuevos valores<br>
> **Y** conservar sin cambios los campos que no hayan sido modificados.<br>

#### CA3 — Actualización de la fecha de modificación

> **Dado** que un momento ha sido modificado correctamente<br>
> **Cuando** el sistema guarda los cambios<br>
> **Entonces** debe actualizar automáticamente la fecha de modificación<br>
> **Y** mantener sin cambios la fecha de creación.<br>

#### CA4 — Mensaje de confirmación

> **Dado** que los cambios realizados son válidos<br>
> **Cuando** se completa la modificación<br>
> **Entonces** el sistema debe informar al usuario de que el momento ha sido modificado correctamente.<br>

#### CA5 — Identificador inexistente

> **Dado** que el usuario desea modificar un momento<br>
> **Cuando** introduce un identificador que no existe<br>
> **Entonces** el sistema no debe modificar ningún dato<br>
> **Y** debe informar de que el momento no ha sido encontrado.<br>

#### CA6 — Valores inválidos

> **Dado** que el usuario está modificando un momento<br>
> **Cuando** introduce una fecha inválida, una emoción inexistente o un título vacío<br>
> **Entonces** el sistema no debe guardar esos cambios<br>
> **Y** debe informar del error correspondiente.<br>

---

## 8. Generar un archivo de momentos vividos en formato CSV


> **Como** usuario<br>
> **Quiero** generar la lista completa de momentos vividos en un archivo CSV<br>
> **Para** guardar, compartir o analizar mis recuerdos fuera de la aplicación.

### Criterios de aceptación

#### CA1 — Exportación correcta

> **Dado** que existen momentos registrados<br>
> **Cuando** el usuario selecciona la opción de exportar los momentos a CSV<br>
> **Entonces** el sistema debe generar un archivo con formato `.csv`<br>
> **Y** debe incluir todos los momentos registrados.<br>

#### CA2 — Datos incluidos

> **Dado** que se genera el archivo CSV<br>
> **Cuando** se escriben los momentos en el archivo<br>
> **Entonces** cada registro debe incluir el identificador, título, descripción, emoción, fecha del momento, fecha de creación y fecha de modificación.<br>

#### CA3 — Cabecera del archivo

> **Dado** que se genera un archivo CSV<br>
> **Cuando** el archivo es creado<br>
> **Entonces** la primera línea debe contener los nombres de las columnas correspondientes a los datos exportados.<br>

#### CA4 — Confirmación de exportación

> **Dado** que el archivo se ha generado correctamente<br>
> **Cuando** finaliza el proceso de exportación<br>
> **Entonces** el sistema debe informar al usuario de que el archivo CSV ha sido generado correctamente.<br>

#### CA5 — Lista vacía

> **Dado** que no existen momentos registrados<br>
> **Cuando** el usuario intenta generar el archivo CSV<br>
> **Entonces** el sistema debe informar de que no existen momentos para exportar<br>
> **Y** no debe producir ningún error.<br>

#### CA6 — Error durante la creación del archivo

> **Dado** que ocurre un problema durante la creación o escritura del archivo<br>
> **Cuando** el sistema no puede completar la exportación<br>
> **Entonces** debe informar al usuario de que no se ha podido generar el archivo CSV.<br>

---

## 9. Acceso protegido por contraseña

> **Como** usuario<br>
> **Quiero** acceder a mi diario únicamente mediante una contraseña<br>
> **Para** asegurar que mis momentos vividos estén protegidos y solo yo pueda consultarlos.

### Criterios de aceptación

#### CA1 — Solicitud de contraseña

> **Dado** que el usuario inicia la aplicación<br>
> **Cuando** el programa comienza su ejecución<br>
> **Entonces** el sistema debe solicitar una contraseña antes de mostrar el menú principal.<br>

#### CA2 — Contraseña correcta

> **Dado** que el sistema solicita una contraseña<br>
> **Cuando** el usuario introduce la contraseña correcta<br>
> **Entonces** el sistema debe permitir el acceso al diario<br>
> **Y** mostrar el menú principal.<br>

#### CA3 — Contraseña incorrecta

> **Dado** que el sistema solicita una contraseña<br>
> **Cuando** el usuario introduce una contraseña incorrecta<br>
> **Entonces** el sistema debe denegar el acceso al diario<br>
> **Y** informar de que la contraseña es incorrecta.<br>

#### CA4 — Protección de los datos

> **Dado** que el usuario todavía no se ha autenticado correctamente<br>
> **Cuando** intenta acceder a la aplicación<br>
> **Entonces** el sistema no debe mostrar los momentos almacenados<br>
> **Y** no debe permitir añadir, consultar, modificar, eliminar, filtrar o exportar momentos.<br>

#### CA5 — Acceso después de autenticarse

> **Dado** que el usuario ha introducido correctamente la contraseña<br>
> **Cuando** la autenticación finaliza<br>
> **Entonces** debe disponer de acceso a todas las funcionalidades permitidas de la aplicación.<br>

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
