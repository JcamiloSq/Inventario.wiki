El ORM utilizado para este proyecto es TypeORM, Puede ejecutarse en las plataformas NodeJS, Browser, Cordova, PhoneGap, Ionic, React Native, NativeScript, Expo y Electron y puede usarse con TypeScript y JavaScript, ademas de ofrecer una gran cantidad de funciones utilitarias entre nuestro back y la base de datos.

Para conocer mas acerca de este ORM visitar: https://typeorm.io/#installation

Una vez clonado el proyecto su instalación será muy facil, una vez se ejecute el comando npm install en el proyecto del back, las dependencias se instalaran automaticamente, de lo contrario correr el comando:

npm install typeorm --save

Esto instalará la libreria y sus funcionalidades.

Se debe tener un archivo de configuración (.env) para la conexión de la base de datos, se deben configurar los siguientes parametros por defecto.

DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=
DATABASE_USERNAME=
DATABASE_PASSWORD=

Se deben asignar los valores requeridos, esto creara la conexion con la base de datos.