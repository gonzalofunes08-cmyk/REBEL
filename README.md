# Rebel Indumentaria · App de stock

App de stock y caja para tienda de indumentaria (HTML + CSS + JS puro, sin build).

## Funciones
- Cuentas: crear cuenta e ingresar con usuario y contraseña (contraseña cifrada con PBKDF2 + sal)
- Inventario con stock por talle, fotos, stock mínimo y alertas
- Ventas (descuentan stock), anulaciones (devuelven stock)
- Caja: ingresos y salidas manuales
- Resumen del mes con gráfico, más vendidos y stock bajo
- Vendedores y cierre de caja por turno
- Copia de seguridad: exportar / importar JSON

## Estructura
```
index.html
css/styles.css
js/app.js
assets/ (logos y fotos de ejemplo)
vercel.json
```

## Subir a GitHub
```bash
cd rebel-stock
git init
git add .
git commit -m "App de stock Rebel"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/rebel-stock.git
git push -u origin main
```
(O en github.com: New repository → "uploading an existing file" y arrastrá el contenido de la carpeta.)

## Desplegar en Vercel
1. vercel.com → Add New → Project → importá el repo de GitHub.
2. Framework Preset: **Other**. Build Command y Output Directory: vacíos.
3. Deploy. Cada `git push` actualiza el sitio solo.

## Cuentas para clientes
- Cada persona puede crear su cuenta desde "Crear cuenta" (usuario o correo + contraseña).
- Para darle un acceso ya armado a un cliente: abrí `crear-cuenta.html` (en el sitio publicado), generá la línea, pegala en `js/accounts.js` y subí el cambio. Ese usuario podrá ingresar desde cualquier dispositivo.

## Importante
Los datos se guardan en el navegador de cada dispositivo (localStorage), por cuenta. No se comparten entre dispositivos y no hay recuperación de contraseña: usá **Caja → Exportar datos** para hacer copias seguras. Para sincronizar entre dispositivos hace falta una base en la nube (por ejemplo Firebase Realtime Database).
