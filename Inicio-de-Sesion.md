# Pantalla de Inicio de Sesion
![SDCLogin](https://github.com/ArielCalix/DistribucionDeClases/blob/master/SDC%20Wiki/SDCLogin.jpg)

En esta pantalla deberás introducir tus credenciales (nombre de usuario y contraseña), pulsar el botón aceptar, y luego aceptar en el mensaje de bienvenida.

Si la barra indicadora tiene un color rojo puedes revisar lo siguiente:
1. _Si al inicio de la aplicación lanzo un error donde decía el siguiente mensaje **A network related or instance-especific error ocurred while stablishing a conection to SQL server**, ponte en contacto con el administrador de tu servidor de base de datos, en caso de que la aplicación se este ejecutando desde un servidor local o de desarrollo, revisa que la instancia de SQL se este ejecutando_
2. _Si la aplicación se está conectando a un servidor remoto, también puedes Revisar tu conexión a internet ya que la aplicación se conecta a la base de datos a por medio de este_
3. _Revisa las reglas de firewall de windows (o antivirus que uses) y comprueba que los puertos de escucha del SQL Server estén abiertos, estos puertos suelen ser:_
      * 1433
      * 445

Sí has seguido estos pasos y aun sigues sin lograr tener acceso, puedes crear una petición de revisión desde [aquí](https://github.com/ArielCalix/DistribucionDeClases/issues/new?assignees=&labels=&template=bug_report.md&title=).