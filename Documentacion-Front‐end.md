# Apartado de la dcumentacion front end del proyecto ArtRider  
El proyecto se divide en secciones princiaples
tanto en src(source), que dentro estan los diferentes componentes como el main el routes, html el css general y el config  
estos creados automaticamente por el comando:  
``` java
ng new artrider-front  
```   
<img width="360" height="446" alt="image" src="https://github.com/user-attachments/assets/6eb3aabc-c7f8-4b7e-91b4-81e507d5e3b0" />   
  
## En las siguientes carpetas que son pages y services  
En resumen, pages estaria destinado a los html y componentes que se van a mostrat y que el usuario va a ver, dentro de services es donde manejo los imports sobre el authetication de firebase, para hacer la correcta inyeccion de usuarios con su correo y contraseña al authentication de firebase   
[Pages](https://github.com/emilioone05/ARTRIDER-INGXWEB/wiki/Pages)  
[Services]()
<img width="347" height="229" alt="image" src="https://github.com/user-attachments/assets/70a94367-71f1-4c49-9b3b-6bd9b9b96124" />  
Antes de continuar hay una carpeta llamada "enviromentes"  
<img width="315" height="29" alt="image" src="https://github.com/user-attachments/assets/b1d969db-bc80-4cb1-af8b-65ac243d4062" />    
esta carpeta no es nada mas que la configuracion de firebase 
``` java
export const environment = {
  production: false,

  firebase: {
    apiKey: "AIzaSyDTiHLnXNjEzTUbLTWSWg8kG-zrDf6yWKI",
    authDomain: "artrider-41636.firebaseapp.com",
    projectId: "artrider-41636",
    storageBucket: "artrider-41636.appspot.com",
    messagingSenderId: "777187792527",
    appId: "1:777187792527:web:aa74aaaf7f0666164e82fa",
    measurementId: "G-PNW1QB7EZQ"
  }
};
```
 