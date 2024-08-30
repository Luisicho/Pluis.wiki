Welcome to the Pluis wiki!

# Problemas

En el desarrollo de la app se paso por varios problemas uno de ellos el siguiente

## Error:0308010C
Este error ocurrio al intentar correr por primera vez la aplicacion React, se investigo en internet cual era la posible falla donde se encontro que era falla de una paqueteria llamada OpenSSL. 
Algunas soluciones eran desde: 
- Reinstalar react
- Actualizar esa paqueteria (OpenSSL)
- Cambiar versión de node y npm por una mas antigua o estable.

![Error React](https://imgur.com/wgWDhZa.png)

Se creo un proyecto nuevo luego de probar todas estas soluciones, sin embargo, seguía dando problemas en la instalación

![Error react al instalar](https://imgur.com/4lacw2g.png)

### Solucion
La solucion fue crear de cero el proyecto de react con la condicion de crear la carpeta `npm` en `C:\Users\{user}\AppData\Roaming` antes de ejecutar el comando 
```sh
npx create-react-app@latest
```
