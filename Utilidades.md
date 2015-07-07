<div style="text-align: justify;">
# Inicializar hoja

Esta utilidad habrá de ejecutarse la primera, antes de introducir ningún dato en la hoja. De esta manera, se crearán en la primera fila una serie de campos que indicarán la forma de cumplimentar los datos. 

Algunos de estos campos deberán ser cumplimentados de forma obligatoria; otros podrán quedar vacíos, ya que no serán necesarios para la creación del usuario (aunque sí útiles en algunos casos). Los campos que se crearán serán:
* <b>Nombre de usuario</b>: nombre que tendrá el nuevo usuario en el dominio (ejemplo: manuel.ruiz).
* <b>Contraseña</b>: contraseña asignada a la nueva cuenta.
* Nombre</b>: nombre del usuario.
* <b>Apellidos</b>: apellidos del alumno.
* <b>Dominio</b>: dominio en el que se creará la cuenta. Puede ser que la cuenta de Google Apps tenga más de un dominio, por lo que habrá que decidir en que dominio se le creará cuenta al nuevo usuario (ejemplo: colegio.com).
* <b>Unidad organizativa</b>: lo habitual es ordenar a los usuarios por unidad organizativa, por lo que se habrá de decidir una para introducir al nuevo usuario. Puedes hacerlo introduciendo la ruta de la unidad organizativa a mano o seleccionándola desde la opción correspondiente en el menú del complemento.
* <b>Centro</b>: centro educativo al que pertenece.
* <b>Grupo</b>: grupo al que se asignará.
* <b>Nombre tutor 1</b>: nombre del primer tutor legal del usuario (esto esta pensado para cuando los usuarios sean alumnos del centro).
* <b>Apellidos tutor 1</b>: apellidos del primer tutor legal.
* <b>Nombre tutor 2</b>: nombre del segundo tutor legal.
* <b>Apellidos tutor 2</b>: apellidos del segundo tutor legal.
* <b>Correo de contacto</b>: correo al que se enviarán las credenciales del nuevo usuario para que pueda acceder a su cuenta.
* <b>Éxito</b>: este último campo no se debe tocar. Servirá para mostrar mensajes de error cuando haya algún problema al crear el nuevo usuario.

# Elegir Unidad Organizativa

Antes de crear los usuarios se debe seleccionar la Unidad Organizativa donde van a ser emplazados. Antes hablamos que se podía escribir la ruta de la U.O. de forma manual pero que también podríamos usar la utilidad que tiene incorporada el complemento.

Esta utilidad cambiará el valor de dicho campo en esa hoja de cálculo para todos los usuarios a crear. Lo recomendable entonces es que crees diferentes hojas en la misma Spreadsheet y que vayas cumplimentando los datos de los usuarios en función de la Unidad Organizativa a la que vayan a pertenecer. Cuando ya hayas cumplimentado los datos, en cada hoja seleccionas la Unidad Organizativa en la que se emplazarán.

Para seleccionar la Unidad Organizativa, selecciona la opción correspondiente en el menú del complemento. Se abrirá un cuadro de diálogo en el que habrás de pulsar el botón "Cargar Un. Org." para que aparezcan todas las unidades organizativas de tu dominio en el desplegable de la izquierda. Elige una y pulsa el botón "Seleccionar". El cuadro de diálogo se cerrará y todos los usuarios de la hoja actual tendrán su campo de Unidad Organizativa con la ruta de la que se ha seleccionado.

# Crear usuarios

Por último, esta utilidad se encargará de validar los datos introducidos en la hoja de cálculo y de crear los usuarios en caso de que la validación sea correcta. Además, si el usuario se ha creado correctamente se enviará un correo electrónico a la dirección de contacto con las credenciales de acceso a su nueva cuenta.

Si tenemos varias hojas dentro de una misma Spreadsheet, deberemos ejecutar esta utilidad en cada una de las que tengan usuarios a crear.
</div>