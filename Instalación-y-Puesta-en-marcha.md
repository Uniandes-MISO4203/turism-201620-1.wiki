**Instalación y Puesta en marcha**
==============================

### **Clonar el repositorio**
Clone el repositorio con el comando `git clone`, para efectos de este tutorial la ubicación del proyecto será C:\Users\da.prieto1\Documents\turism-201620-1

### **Instalar NVM y Bower**
NVM(Node Version Manager) sirve para administrar múltiples versiones de Node en una misma máquina, siga los siguientes pasos para instalarlo en Windows:

1. Descargar la última versión de NVM en formato .zip desde este [enlace](https://github.com/coreybutler/nvm-windows/releases).
2. Descomprima el .zip y ejecute el instalador. Puede ser posible que esta acción desinstale versiones anteriores de node.
3. Verifique que NVM este instalado ejecutando el comando `nvm -v`.
4. Verifique sobre qué arquitectura se esta ejecutando NVM con el comando `nvm arch`.
5. Instale la versión de Node que prefiera con el comando `nvm install 4.4.0 64`. Este comando indica que se instalará la versión 4.4.0 de Node para una arquitectura de 64-bit.
6. Indíquele a NVM que versión de Node debe usar con el comando `nvm use 4.4.0 64`. Este comando indica que se usará la versión 4.4.0 de Node para una arquitectura de 64-bit.

Ahora NVM y Node ya están instalados, pero hace falta instalar Bower para esa determinada versión de Node. Para ello basta con ejecutar el comando `npm install bower -g`. Para saber más siga este [enlace](https://github.com/coreybutler/nvm-windows).

### **Instalar Dependencias de Bower**
Diríjase a la ruta C:\Users\da.prieto1\Documents\turism-201620-1\turism-api y ejecute el comando `bower install`.

### **Configurar Stormpath**
Esta configuración no es necesaria sí por lo menos un miembro del grupo ya la realizo, de ser así omita las siguientes instrucciones y diríjase a la sección de Configuración de variables de entorno.

 1. Crear una cuenta en Stormpath si aún no tiene una.
 2. Descargue el archivo de API-KEYS.
 3. Crear una aplicación.
 4. Dentro de la aplicación en la parte izquierda hay una opción que dice Groups, entre allí y a continuación cree tres Grupos con los nombres Agency, Admin y Client.
 5. Finalmente en la parte superior donde dice Accounts cree una cuenta nueva y asígnele los tres grupos creados anteriormente.

### **Configurar Variables de Entorno**
Esta configuración se hace usando el IDE NetBeans en Windows.

 1. Importe el proyecto de Tourism, el cual contiene los proyectos Tuorism.api y Tourism.logic, debe asegurarse de importarlo de forma correcta ya que las dependencias necesarias para que el proyecto sea ejecutado están configuradas también en este proyecto.
 2. Click derecho sobre Turism.api > Properties > Actions. Seleccione Run project click en el botón Add y seleccione Skip Tests
 3. Luego manualmente adicione estas variables de entorno, los valores de estas variables serán los generados en el paso de Configuración de Stormpath. Si usted se salto ese paso porque alguien ya había realizado la configuración, pídale al lider del proyecto que le entregue las credenciales.
	 1. Env.STORMPATH_API_KEY_ID
	 2. Env.STORMPATH_API_KEY_SECRET
	 3. Env.USERNAME_USER
	 4. Env.PASSWORD_USER
 4. Haga lo mismo para la opción Test project pero evite adicionar la propiedad para saltar las pruebas. 
 5. Ahora hay que configurar las variables de entorno en el sistema operativo, para ello cree un archivo .bat o pídaselo a el líder de proyecto con el siguiente formato y ejecutelo:

`setx STORMPATH_API_KEY_ID XXXXX
setx STORMPATH_API_KEY_SECRET XXXXXX
setx USERNAME_USER user
setx PASSWORD_USER Password1`
