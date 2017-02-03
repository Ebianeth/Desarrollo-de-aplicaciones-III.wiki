## Java Platform, Micro Edition (Java ME)
Ofrece un entorno flexible y sólido para aplicaciones que se ejecutan en dispositivos móviles e integrados: teléfonos móviles, TDT, reproductores Blu-ray, dispositivos multimedia digitales, módulos M2M, impresoras y mucho más.

La tecnología Java ME se creó originalmente para paliar las limitaciones asociadas a la creación de aplicaciones para pequeños dispositivos. Con este fin Oracle ha definido los fundamentos de la tecnología Java ME para adaptarse a entornos limitados y hacer posible la creación de aplicaciones Java que se ejecuten en pequeños dispositivos con memoria, visualización y potencia limitadas.

## MIDlets
MIDlet es un programa desarrollado en lenguaje de programación Java para dispositivos embedidos, más específicamente para la máquina virtual Java MicroEdition (Java ME). Generalmente son juegos y aplicaciones que corren en un teléfono móvil. Está desarrollada bajo la especificación MIDP (Mobile Information Device Profile).
El MIDlets suele ser un archivo JAR, formado por los siguientes elementos:
Un archivo manifiesto que describe el contenido del archivo JAR.
Las clases Java que forman el MIDlet.
Los archivos de recursos usados por el MIDlet.
## Screen
En Screen se puede definir rápidamente lo que aparecerá
en la pantalla principal, es decir, el formulario
especificado a donde se va después de correr la
aplicación
## Flow 
Esta vista es la primera que aparece cuando inicialmente creamos un MIDlet. Esta vista resulta muy interesante ya que nos indica cuál es el flujo de ventanas de nuestra aplicación, es decir, qué ventana lleva a qué otra ventana y a través de qué botón o comando. También nos permite editar fácilmente dicho flujo simplemente arrastrando y soltando elementos sobre el panel principal.
## Source
La vista Source permite ver y modificar el código fuente Java de nuestra aplicación
