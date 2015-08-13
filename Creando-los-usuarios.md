# 1.- Rellena la hoja de cálculo

Al instalar el complemento, en la primera fila de la nueva hoja que se crea, se habrán rellenado una serie de campos para indicarte de qué manera cumplimentarla.

Algunos de estos campos deberán ser cumplimentados de forma obligatoria y otros podrán quedar vacíos. Para diferenciarlos fíjate en el * al final de cada campo. Los campos vacíos no se van a usar en la creación de nuevos usuarios, pero puede ser útil tenerlos para tener más información sobre los mismos. Los campos que se crearán serán:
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
* <b>Éxito</b>: este último campo no se debe tocar. Servirá para mostrar mensajes de error cuando haya algún problema al crear el nuevo usuario.

# Elegir Unidad Organizativa

Antes de crear los usuarios se debe seleccionar la Unidad Organizativa donde van a ser emplazados. Antes hablamos que se podía escribir la ruta de la U.O. de forma manual pero que también podríamos usar la utilidad que tiene incorporada el complemento.

Esta utilidad cambiará el valor de dicho campo en esa hoja de cálculo para todos los usuarios a crear. Lo recomendable entonces es que crees diferentes hojas en la misma Spreadsheet y que vayas cumplimentando los datos de los usuarios en función de la Unidad Organizativa a la que vayan a pertenecer. Cuando ya hayas cumplimentado los datos, en cada hoja seleccionas la Unidad Organizativa en la que se emplazarán.

Para seleccionar la Unidad Organizativa, selecciona la opción correspondiente en el menú del complemento. Se abrirá un cuadro de diálogo en el que habrás de pulsar el botón "Cargar Un. Org." para que aparezcan todas las unidades organizativas de tu dominio en el desplegable de la izquierda. Elige una y pulsa el botón "Seleccionar". El cuadro de diálogo se cerrará y todos los usuarios de la hoja actual tendrán su campo de Unidad Organizativa con la ruta de la que se ha seleccionado.

# Crear usuarios

Por último, esta utilidad se encargará de validar los datos introducidos en la hoja de cálculo y de crear los usuarios en caso de que la validación sea correcta. Además, si el usuario se ha creado correctamente se enviará un correo electrónico a la dirección de contacto con las credenciales de acceso a su nueva cuenta.

Si tenemos varias hojas dentro de una misma Spreadsheet, deberemos ejecutar esta utilidad en cada una de las que tengan usuarios a crear.