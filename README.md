# PRIVATE CHAT — cómo publicarlo (sin saber programar)

Necesitas: una cuenta gratuita en GitHub (github.com), otra en Vercel (vercel.com, entra con GitHub) y una clave de API de Anthropic (console.anthropic.com > API Keys).

1. **Subir el proyecto**: en GitHub pulsa "New repository", ponle nombre (p. ej. private-chat) y créalo. Pulsa "uploading an existing file", arrastra TODO el contenido de esta carpeta (incluida la carpeta `api`) y pulsa "Commit changes".
2. **Importar en Vercel**: "Add New… > Project", elige tu repositorio y pulsa "Import". No cambies ningún ajuste.
3. **Variable de entorno**: antes de pulsar Deploy, abre "Environment Variables", escribe como nombre `ANTHROPIC_API_KEY` y pega tu clave como valor. Pulsa "Add".
4. **Desplegar**: pulsa "Deploy". Tarda un minuto.
5. **URL pública**: al terminar, Vercel muestra la dirección (algo como private-chat-xxxx.vercel.app). Esa es la que compartes.
6. **Comprobar**: abre la URL, pulsa CONNECT, escribe un mensaje y pulsa ENTER. Si responde, funciona. Si aparece un aviso de clave, revisa el paso 3 y usa Deployments > Redeploy.

## Cambiar al personaje
Edita `character.js` en GitHub (icono del lápiz) y pulsa "Commit changes": Vercel se actualiza solo.

## Coste y control
Usa un modelo económico (claude-haiku-5-5). Como la URL es pública, fija un límite mensual de gasto en console.anthropic.com para evitar sorpresas.
