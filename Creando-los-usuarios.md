El complemento te guiará por una serie de pasos que deberás completar ordenadamente. Son los siguientes:

# 1.- Rellena la hoja de cálculo

Al instalar el complemento, en la primera fila de la nueva hoja que se crea, se habrán rellenado una serie de campos para indicarte de qué manera cumplimentarla.

Algunos de estos campos deberán ser cumplimentados de forma obligatoria y otros podrán quedar vacíos. Para diferenciarlos fíjate en el <b>*</b> al final de cada campo. Los campos vacíos no se van a usar en la creación de nuevos usuarios, pero puede ser útil tenerlos para tener más información sobre los mismos. Los campos que se crearán serán:
* <b>Nombre de usuario *</b>: nombre que tendrá el nuevo usuario en el dominio. Por ejemplo, si queremos crear a "judith.smith@example.com", entonces el nombre de usuario es "judith.smith".
* <b>Contraseña *</b>: contraseña asignada a la nueva cuenta. Debe ser una contraseña válida y segura.
* <b>Nombre *</b>: nombre del usuario. Por ejemplo "Judith".
* <b>Apellidos *</b>: apellidos del usuario. Por ejemplo "Smith".
* <b>Dominio *</b>: dominio en el que se creará la cuenta. Puede ser que tu dominio de Google Apps tenga diferentes alias de dominio activo, por lo que tendrás que decidir en que dominio se va a crear la cuenta del nuevo usuario. Para el ejemplo de "judith.smith@example.com" el dominio sería "example.com", sin el carácter @.
* <b>Unidad organizativa *</b>: no rellenes este campo a mano, en el Paso 2 se describe cómo hacerlo.
* <b>Centro</b>: centro de trabajo o educativo al que pertenece.
* <b>Grupo</b>: grupo de usuarios al que va a pertenecer.
* <b>Nombre tutor 1</b>: nombre del primer tutor legal del usuario (este campo y los tres siguientes están pensados para cuando el usuario es un alumno de un centro educativo).
* <b>Apellidos tutor 1</b>: apellidos del primer tutor legal .
* <b>Nombre tutor 2</b>: nombre del segundo tutor legal.
* <b>Apellidos tutor 2</b>: apellidos del segundo tutor legal.
* <b>Correo de contacto</b>: correo al que se enviarán las credenciales del nuevo usuario para que pueda acceder a su cuenta, en caso de que se configure el envío de correo electrónico de bienvenida.
* <b>Éxito</b>: este último campo no se debe tocar. Servirá para mostrar mensajes de error cuando haya algún problema al crear el nuevo usuario, o de éxito si todo va bien.

# 2.- Selecciona Unidad Organizativa

Aquí podrás elegir en qué unidad organizativa se van a emplazar los nuevos usuarios de la hoja actual.

Al pulsar en el botón "<b>Seleccionar</b>" de la barra lateral, se abre un cuadro de diálogo que tiene un menú desplegable. Este desplegable contiene todas las unidades organizativas de tu dominio, ordenadas por el nombre. Elige la que consideres oportuno y pulsa "<b>Seleccionar</b>" en el cuadro de diálogo para establecer la seleccionada en el campo "Unidad Organizativa" de cada uno de los usuarios.

Además, tiene la opción de actualizar las unidades organizativas. ¿Para qué? Muy sencillo: si no existe la unidad organizativa en la que quieres crear los usuarios, puedes ir a tu consola de Google Apps, crearla y pulsar en el botón "<b>Actualizar</b>" del cuadro de diálogo del complemento para que se carguen también las nuevas unidades organizativas que hayas creado.

Cuando termines pulsa en "<b>Hecho</b>".

# 3.- Configura el complemento

Puedes configurar si enviar o no un correo electrónico de bienvenida al usuario en el momento de la creación de su cuenta, con sus credenciales de acceso. Puedes seleccionar la opción que desees por medio de dos botones.

Si decides enviar correo de bienvenida debes elegir si quieres establecer un limite o no al uso de tu cuota diaria de envío de correos electrónicos:
 * <b>Establecer limite</b>: escribe un número en el campo de texto que se te ofrece. Si tu cuota está por debajo de este número ya no se crearán más usuarios ni se enviarán más correos electrónicos. Por ejemplo, supongamos que escribes 45 en el campo de texto: esto quiere decir que cuando te queden 45 mensajes o menos de tu cuota diaria el programa parará su ejecución aunque queden más usuarios por crear. <b>Importante</b>: con esta opción activa deberás establecer obligatoriamente una dirección de contacto válida.

 * <b>No establecer límite</b>: no escribas nada en el campo de texto para usar la cuota que sea necesaria. Cuando no te quede más cuota, los usuarios que queden se seguirán creando pero no recibirán el correo de bienvenida.

Si decides no enviar correo electrónico de bienvenida, los usuarios se crearán directamente sin enviar mensajes de correo.

# 4.- Crea los usuarios

En este último paso, al pulsar el botón "<b>Crear</b>", se validarán los datos introducidos en la hoja de cálculo y se crearán los usuarios en caso de que dicha validación sea correcta. Al finalizar la ejecución se mostrará un mensaje en un cuadro de diálogo que informará de la cantidad de usuarios creados.