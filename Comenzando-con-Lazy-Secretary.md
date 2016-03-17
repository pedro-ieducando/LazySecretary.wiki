# Introducción

LazySecretary es un complemento para Hojas de Cálculo de Google que va a permitir a los Administradores de la Consola de Google Apps añadir nuevos usuarios a su dominio de forma sencilla a partir de la recopilación de una serie de datos.

# Prerrequisitos

Para poder hacer uso del complemento debemos realizar algunas comprobaciones:
* Asegurarnos, en el panel de administración del dominio, que el acceso a la API de Administración está autorizado. Puedes comprobar esto si vas a Seguridad > Referencia de API. La casilla de verificación "Habilitar el acceso a la API" debe estar marcada. Si no lo está, márcala y haz click en "Guardar".
* Confirmar que somos Super Administradores en el dominio, o, como mínimo, ser Administrador con los siguientes privilegios sobre la API de Administración:
   * Unidades Organizativas: leer
   * Usuarios: todos

El último punto lo puedes comprobar también en la consola de administración. Para ello, ve a Usuarios > tu usuario > Privilegios y funciones de administración > Administrar Funciones. La casilla "Administrador de usuarios" deberá estar marcada. Si no lo está, márcala y pulsa el botón "Actualizar funciones".

# Instalación

Puedes instalar este complemento en cualquier hoja de cálculo desde la galería de complementos, a la que podrás acceder desde el menú principal. Para ello, ve a "Complementos" > "Obtener complementos..." y en el cuadro de búsqueda situado en la parte superior derecha introduce "LazySecretary" y pulsa "Intro". Si haces click en el botón "+ Gratis" se añadirá el complemento a la hoja de cálculo, después de que se te haya solicitado autorización para administrar algunos aspectos de tu dominio.