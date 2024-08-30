Bienvenido a Pluis wiki!

# Problemas

En el desarrollo de la app se pasó por varios problemas uno de ellos el siguiente

## Error:0308010C
Este error ocurrió al intentar correr por primera vez la aplicación React, se investigó en internet cual era la posible falla donde se encontró que era falla de una paquetería llamada OpenSSL. 
Algunas soluciones eran desde: 
- Reinstalar React
- Actualizar esa paquetería (OpenSSL)
- Cambiar versión de node y npm por una más antigua o estable.

![Error React](https://imgur.com/wgWDhZa.png)

Se creo un proyecto nuevo luego de probar todas estas soluciones, sin embargo, seguía dando problemas en la instalación

![Error react al instalar](https://imgur.com/4lacw2g.png)

### Solucion
La solucion fue crear de cero el proyecto de react con la condicion de crear la carpeta `npm` en `C:\Users\{user}\AppData\Roaming` antes de ejecutar el comando 
```sh
npx create-react-app@latest {app-name}
```
