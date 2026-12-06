# PaySim — Frontend de prueba

Sitio HTML/CSS/JavaScript estático para probar una API PaySim (pasarela simulada estilo PSE). No procesa dinero real.

## Funciones actuales

1. Configura la URL de cualquier API PaySim y una APIKey de comercio.
2. Crea pagos con monto, moneda, datos del pagador y comercio.
3. Abre el flujo bancario en una pestaña nueva.
4. Permite simular/verificar callbacks.
5. Consulta el estado de una transacción.
6. `retorno.html` muestra el resultado y tiene un botón para volver al inicio.

La URL de la API y la última APIKey del formulario se guardan en `localStorage` del navegador. No se guarda ningún `ADMIN_TOKEN` y este sitio no reemplaza el backend del comercio.

## Usarlo con la API PaySim

1. Publica o abre `index.html`.
2. Escribe la URL, por ejemplo `https://paysim-rbem.onrender.com`.
3. Escribe una APIKey creada en la consola: `https://jzgapps.github.io/PaySim`.
4. Completa la sección **Datos del pago** y pulsa **Crear pago**.
5. Pulsa **Abrir flujo de pago en nueva pestaña**.
6. En el portal bancario elige uno de los cinco bancos, usa el documento como usuario y clave y completa el OTP. Con SMTP vacío, el OTP aparece en pantalla en modo demo.

Para el callback, configura la APIKey en la consola con:

```text
https://jzgapps.github.io/paysim-frontend/retorno.html
```

La API debe tener `CONSOLE_URL` apuntando a la consola de administración y permitir CORS para el origen donde publiques este frontend.

## Publicar una copia

El proyecto no necesita build ni dependencias:

```bash
git clone https://github.com/jzgapps/paysim-frontend.git
cd paysim-frontend
git remote set-url origin https://github.com/TU_ORG/TU_REPO.git
git add .
git commit -m "publicar frontend de prueba"
git push -u origin main
```

En GitHub activa **Settings > Pages > Deploy from a branch > main > /(root)**. También puedes publicar la carpeta en Cloudflare Pages, Netlify, Vercel u otro hosting estático.

## Integrar desde cualquier cliente

El backend del comercio debe crear el pago; no expongas secretos del servidor en el navegador:

```javascript
const response = await fetch(`${API}/v1/payments`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-API-Key': API_KEY
  },
  body: JSON.stringify({
    amount: 100000,
    currency: 'COP',
    customer: {
      doc_number: '1010101010',
      name: 'Persona Demo',
      email: 'demo@example.com'
    }
  })
});

const { payment_url } = await response.json();
window.location.href = payment_url;
```

Después del retorno, el backend debe verificar la firma HMAC con `CALLBACK_SECRET` y consultar `GET /v1/payments/{reference}` desde servidor antes de entregar el pedido.

## Endpoints usados

- `POST /v1/payments`
- `GET /v1/payments/{reference}`
- `GET /pago/{reference}` — flujo visual
- Callback configurado en la APIKey

Consulta la documentación completa en el repositorio PaySim: `docs/FRONTEND-PRUEBA.md`.

## Seguridad

- Usa APIKeys de prueba en este sitio.
- No pongas `ADMIN_TOKEN`, `CALLBACK_SECRET` ni credenciales SMTP en JavaScript público.
- Usa HTTPS para la API y el callback.
- No confíes solamente en parámetros enviados por el navegador.
