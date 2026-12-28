# RutaPro

Panel web (se instala desde Chrome en Android) para que un conductor configure tarifas por
kilómetro, zonas bloqueadas y bots que negocian viajes **simulados**. Los pagos por el
tiempo de uso los revisa el administrador manualmente.

## Entrar

Con **número de celular + código SMS** (sin contraseña). La primera cuenta que se registre
es la del administrador. El administrador puede crear/eliminar conductores desde `/admin`.

## Variables de entorno

Copia `.env.example` a `.env` y complétalo. Para enviar SMS reales se usa **Twilio**
(`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` o `TWILIO_MESSAGING_SERVICE_SID`).
Sin ellas, con `SMS_DEV_MODE=true`, el código se muestra en pantalla solo para pruebas.
Cada SMS cuesta dinero según el país del número.

## Publicar

1. Sube el código a un repositorio privado de GitHub (sin `node_modules` ni `.next`).
2. En [render.com](https://render.com): **New > Blueprint** y conecta el repo (`render.yaml`).
3. Pon las variables `TWILIO_*` en el panel de Render (Environment), nunca en el código.
4. La primera persona que entre con su celular será la administradora.

El plan gratis de Render sirve para probar: la base de datos vence a los 30 días y la app se
duerme tras 15 min sin uso. Antes de cobrar, pasa a plan de pago (~$13 USD/mes en total).

## Desarrollar

```bash
npm install
npx drizzle-kit push   # crea las tablas
npm run dev
```

Rutas útiles: `/` portada · `/login` entrar con celular · `/descargar` instalar en el celular ·
`/api/health` estado del servidor.
