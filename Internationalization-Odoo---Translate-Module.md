Cuando desarrollamos un módulo, deseamos que cuando el usario de Odoo cambie su idioma afecte a todo el interfaz de nuestro módulo. Para eso hacemos lo siguiente:
* Crear una carpeta llamada i18n en nuestro modulo.
* Cargamos la traducción de nuestro idioma: Configuración/Traducciones/Cargar una traducción. Si hemos desarrollado en ingles elegimos español.
* Sincronizamos los términos: Configuración/Traducciones/Términos de la aplicacion/Sincronizar términos.
* Exportamos la plantilla y el archivo de traducción (Ambos son archivos .PO y se debe elegir el módulo a traducir. El segundo archivo debe ser eligiendo el idioma que deseamos).    Configuración/ Traducciones/  Importar-exportar/ Exportar traducción.
Ambos archivos se debe poner en la carpeta i18n y se procede a traducir los elementos (msgid es el origen y msgstr es la traducción)
* Para que se vean los cambios se debe Sincronizar los términos eligiendo el idioma español y luego actualizar el módulo.

Hay términos y mensajes que no se muestran en el archivo de tradución para traducirlo. Básicamente sucede con los mensajes de los métodos. Para eso debemos implementar openerp._
`from openerp import _`

Luego se antepone a cada string
`'message': _("The number of available seats may not be negative")`

Seguidamente sincronizamos los términos, exportamos nuevamente los archivos y los tendremos para traducirlos. Para ver los cambios no olvidar sincronizar los cambios y actualizar le módulo.