# Flores para ti ♥

Un ramo de flores ASCII que se dibuja solo en una terminal, con música y un mensaje.

Es un **único archivo** (`index.html`): la canción va incrustada en base64, así que no hay que subir ningún MP3 aparte.

## Cómo publicarlo para mandarle el link

1. Entrá a https://github.com/new y creá un repositorio **público** con el nombre `flores-para-ti`.
2. En "Add files", subí el archivo `index.html` de esta carpeta y hacé commit.
3. En el repo, andá a **Settings → Pages**.
4. En *Build and deployment*, poné **Source: Deploy from a branch** → rama `main` → carpeta `/ (root)` → **Save**.
5. Esperá 1-2 minutos. Tu link será:

   `https://TU-USUARIO-DE-GITHUB.github.io/flores-para-ti/`

Mandale ese link. Al abrirlo, ella toca "▶ toca aquí, mi amor" y arranca la animación con la canción.

> Alternativa más rápida, sin GitHub: entrá a https://app.netlify.com/drop y arrastrá esta carpeta. Te dan un link público en segundos.

## Personalizar

Abrí `index.html` con un editor de texto y buscá estas líneas al principio del `<script>`:

```js
const USUARIO   = "vale";
const SU_NOMBRE = "mi amor";
const MENSAJE   = "Te programé este ramo porque floreces en mi vida. ♥";
```

Cambiá el nombre y el mensaje, guardá, y volvé a subir el archivo a GitHub (o arrastralo de nuevo a Netlify).
