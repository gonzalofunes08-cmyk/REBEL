# Rebel Indumentaria - App de stock

Sitio estatico de un solo archivo (index.html). Subir index.html y vercel.json a la raiz del repositorio.
Vercel: Framework Preset "Other", sin Build Command ni Output Directory.

## Sincronizar con Firebase (opcional)
1. console.firebase.google.com > crear proyecto > Realtime Database > Crear base de datos.
2. En Reglas pegar y publicar:
   {"rules":{".read":false,".write":false,"rebelStock":{"$codigo":{".read":true,".write":true}}}}
3. En la app: pestana Nube (o tocar el boton "Conectar nube" de arriba) > pegar la URL y el codigo > Conectar. En otro dispositivo usar la misma URL y el mismo codigo.
El codigo funciona como llave: quien lo conozca puede leer y escribir esos datos. No lo compartas.
