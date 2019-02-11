# Pasos para ejecutar la aplicación

Para correr la aplicación son necesarios los siguientes prerequisitos:

* .Net Core Runtime 2.1.7 o posterior -> [Instalación de .Net Core Runtime](https://github.com/JorgeNiebla/ServiciosSOAP/wiki/Instalaci%C3%B3n-de-.Net-Core)
* Git
* Verificar que el puerto 5000 no esta ocupado o bloqueado por algun firewall.

Ejecutar de la siguiente manera:

1. Abrir la consola de comandos, para windows seria msdos (cmd) y para linux seria su shell correspondiente.

![Consola de comandos](https://raw.githubusercontent.com/JorgeNiebla/ServiciosSOAP/master/Documentacion/Imagenes/Consola%20de%20comandos.PNG)

2. Siguiente paso es posicionarse en la ubicación para descargar el proyecto, como por ejemplo en mi caso sería la carpeta projects (cd projects) y descargar el proyecto ejecutando "git clone https://github.com/JorgeNiebla/ClienteWSDL.git".

![Descargar solucion](https://raw.githubusercontent.com/JorgeNiebla/ClienteWSDL/master/Documentacion/Ejecutar%20Aplicacion/Descargar%20solucion.PNG)

3. Una vez descargado el proyecto, procedemos a ejecutar los paquetes compilados posicionándonos en el proyecto (ClienteWSDL) desde la consola de comandos y posteriormente en la carpeta de "Compilacion".

![Ubicar Compilacion](https://raw.githubusercontent.com/JorgeNiebla/ClienteWSDL/master/Documentacion/Ejecutar%20Aplicacion/Ubicar%20en%20folder%20de%20compilacion.PNG)

4. Corremos la aplicacion (ClienteWSDL.dll) ejecutando desde la consola "dotnet ClienteWSDL.dll"

![Correr aplicacion](https://raw.githubusercontent.com/JorgeNiebla/ClienteWSDL/master/Documentacion/Ejecutar%20Aplicacion/Aplicacion%20corriendo.PNG)

5. Finalmente para entrar a nuestra aplicacion debemos entrar desde un navegador, ya que es una aplicacion web, la dirección es la siguiente: [http://localhost:5000/cliente_wsdl.html](Dirección aplicación)

![Aplicacion Web](https://raw.githubusercontent.com/JorgeNiebla/ClienteWSDL/master/Documentacion/Ejecutar%20Aplicacion/Cliente%20Web.PNG)

Nota Importante: los ejecutables/compilados son portables por lo que no deberia existir algun problema ejecutandolos independientemente del SO, ya sea windows, linux o macOs.

El servicio Web contiene 4 operaciones basicas que representan a las de una calculadora, como son:
Sumar
Restar
Multiplicar
Divider

Todos las operaciones requieren 2 parametros de tipo enteros y regresan un resultado de tipo entero tambien.

Para ver información del servicio web, su WSDL, son las siguientes direcciones:
http://www.dneonline.com/calculator.asmx
http://www.dneonline.com/calculator.asmx?WSDL