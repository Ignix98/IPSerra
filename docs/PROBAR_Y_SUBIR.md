# Cómo probar la web, hacer un commit y subir los cambios

Ejecuta estos comandos en PowerShell desde la raíz de IPSerra, la carpeta que contiene `package.json`.

## 1. Ver los cambios mientras editas

Si es la primera vez que trabajas en esta copia o han cambiado las dependencias, ejecuta `pnpm install`. El proyecto declara pnpm 8.15.5 en [package.json](../package.json).

Arranca el servidor de desarrollo con `pnpm run dev` y abre la dirección local que aparece en la terminal. Al guardar un archivo, Astro actualiza la página. Cuando termines, pulsa `Ctrl+C` en la terminal.

## 2. Probar la versión que se va a publicar

Ejecuta `pnpm run build`. Astro generará el sitio estático en `dist/`. Si la compilación falla, corrige el error que indica la terminal y repite el comando.

Cuando termine correctamente, ejecuta `pnpm run preview` y abre la dirección que indique. Esta vista sirve la última compilación. Si vuelves a editar, detén la vista con `Ctrl+C`, compila de nuevo y vuelve a abrirla.

Comprueba el cambio en el navegador antes de guardarlo en Git.

- Abre la página que has modificado y comprueba que muestra el resultado esperado. Si tiene versión inglesa, revísala también.
- Llega a esa página siguiendo un enlace desde otra sección. Prueba los enlaces o controles que hayas cambiado y vuelve atrás.
- Si has tocado el diseño, revisa la página tanto con una ventana estrecha como con una ancha.

Al terminar, detén la vista con `Ctrl+C`.

## 3. Revisar y guardar un commit local

Ejecuta estos comandos para ver la rama actual, los archivos nuevos o modificados y las diferencias en archivos que Git ya seguía.

```powershell
git status --short --branch
git diff
```

Selecciona por ruta los archivos que quieres incluir. Por ejemplo, si solo quieres guardar esta guía, ejecuta lo siguiente. Para otro cambio, sustituye la ruta por los archivos correspondientes.

```powershell
git add -- docs/PROBAR_Y_SUBIR.md
git diff --cached
```

Revisa el contenido que muestra el segundo comando, incluidos los archivos nuevos. Si has seleccionado un archivo por error, usa `git restore --staged -- ruta/del/archivo` para retirarlo del commit conservando tus cambios en el disco.

Guarda el commit con un mensaje que describa el cambio. Para esta guía, por ejemplo, usarías estos comandos.

```powershell
git commit -m "Documenta cómo probar la web y subir cambios"
git show --stat -1
```

## 4. Subir el commit al repositorio remoto

Comprueba el destino con `git remote -v` y la rama con `git status --short --branch`. Si ves `main...origin/main`, estás en la rama `main` y su rama remota asociada es `origin/main`. Si ese es el destino que quieres, ejecuta `git push`.

Si estás en una rama nueva que todavía no tiene una rama remota asociada, consulta su nombre con `git branch --show-current`. Para una rama llamada `mejora-portada`, el primer envío sería `git push -u origin mejora-portada`. En los siguientes bastará con `git push`.

Tras el envío, ejecuta `git status --short --branch` y comprueba que la rama ya no figure como adelantada (`ahead`). Si el alojamiento publica automáticamente desde esa rama, revisa el resultado del despliegue y abre la página publicada para comprobar el cambio.
