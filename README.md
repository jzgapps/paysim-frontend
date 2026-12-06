# paysim-frontend

Sitio de prueba estático para ejercitar el flujo de **PaySim** (pasarela de pagos simulada estilo PSE).

## Qué hace

1. **Crea un pago**: rellena el formulario con monto, moneda, datos del pagador y comercio. Llama a `POST /v1/payments` de tu API PaySim.
2. **Configura callback**: desde la sección 3, configura la URL de callback de tu APIKey (usa `https://jzgapps.github.io/paysim-frontend/retorno.html` como URL de retorno).
3. **Abre el flujo de pago**: te lleva al portal bancario simulado donde el pagador elige banco, entra con su cédula, valida el OTP por correo y descarga el recibo PDF.
4. **Retorno de pago**: PaySim redirige a `retorno.html` con los datos del pago firmados (HMAC-SHA256).
5. **Verifica el callback**: pega la URL de retorno que recibe tu comercio y comprueba la firma HMAC-SHA256 con tu `CALLBACK_SECRET`.
6. **Consulta estado**: consulta una transacción por referencia con tu APIKey.

## Cómo usarlo

1. Abre `index.html` directamente en el navegador, o publícalo en GitHub Pages.
2. Configura la **URL de la API** y tu **X-API-Key** (consíguela en la consola de PaySim: `https://jzgapps.github.io/PaySim`).
3. En la sección 3, configura el callback de tu APIKey con la URL: `https://jzgapps.github.io/paysim-frontend/retorno.html`
4. Crea el pago y abre la URL de pago.
5. Cuando el pagador termine, PaySim redirigirá a `retorno.html` mostrando toda la información del pago.

## Despliegue en GitHub Pages

```bash
git init
git add .
git commit -m "init paysim-frontend"
git branch -M main
git remote add origin https://github.com/jzgapps/paysim-frontend.git
git push -u origin main
```

Luego activa Pages en la configuración del repositorio (rama `main`, carpeta `/`).

## Requeridos de la API

La API PaySim debe estar corriendo y accesible desde este sitio (CORS ya configurado como `very_permissive` en el backend).

- `POST /v1/payments`
- `GET /v1/payments/{reference}`
- `CONSOLE_URL` apuntando a tu consola para el login de Google

## Seguridad

Este sitio no almacena claves. Todo vive en memoria del navegador. No uses APIKeys reales de producción en este entorno de prueba.
