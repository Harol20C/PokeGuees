# PokéGuess Online

Juego web fan-made de **Adivina Quién Pokémon** para dos jugadores online. Está hecho con HTML, CSS y JavaScript, usa PokéAPI para cargar Pokémon y Firebase Authentication + Realtime Database para las salas en tiempo real. Se puede publicar gratis con GitHub Pages.

> Proyecto no oficial, sin afiliación con Nintendo, Game Freak ni The Pokémon Company. Los nombres y recursos de Pokémon pertenecen a sus respectivos titulares. Las ilustraciones se solicitan a los sprites públicos de PokéAPI. La música del prototipo se genera en el navegador con Web Audio y es una melodía original sencilla; no reproduce música comercial de los videojuegos.

## Qué incluye

- Salas privadas de 5 caracteres para dos jugadores.
- Inicio de sesión anónimo con Firebase.
- Tablero de 36 Pokémon elegidos al azar del conjunto de especies disponibles en PokéAPI (hasta la generación IX).
- Datos de tipo, generación, legendario/singular y evoluciones para ayudar a formular preguntas.
- Búsqueda, filtro por tipo y descarte visual de cartas.
- Preguntas libres y preguntas rápidas con respuestas sí/no.
- Intento de adivinanza y condición de victoria.
- Melodía original de piano sintético generada con Web Audio; el navegador exige una interacción para iniciar audio.
- Diseño adaptable a móvil y escritorio.

## 1. Configurar Firebase (necesario para el modo online)

1. Entra en [Firebase Console](https://console.firebase.google.com/) y crea un proyecto.
2. En la configuración del proyecto, registra una aplicación web (`</>`).
3. Copia la configuración que Firebase muestra y reemplaza los valores de `firebase-config.js`.
4. En **Authentication → Sign-in method**, activa **Anonymous**.
5. En **Realtime Database**, crea una base de datos. Copia su URL exacta en `databaseURL` de `firebase-config.js`.
6. En Realtime Database → Rules, publica estas reglas iniciales:

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
}
```

Estas reglas permiten a usuarios autenticados anónimamente leer y escribir salas. Son adecuadas para una demo entre amigos, pero **no son reglas anti-trampas**: un usuario autenticado podría modificar datos de una sala. Para un lanzamiento público conviene añadir validaciones estrictas en reglas o trasladar las acciones sensibles a Cloud Functions, además de limpieza automática de salas antiguas.

## 2. Probar en tu computadora

No abras `index.html` directamente con doble clic porque los módulos JavaScript y Firebase necesitan servirse por HTTP/HTTPS.

Con Python instalado, abre una terminal dentro de esta carpeta y ejecuta:

```bash
python -m http.server 8000
```

Luego visita [http://localhost:8000](http://localhost:8000).

## 3. Publicar gratis con GitHub Pages

1. Crea un repositorio nuevo en [GitHub](https://github.com/new), por ejemplo `pokeguess-online`.
2. Sube todos los archivos de esta carpeta a la raíz del repositorio: `index.html`, `styles.css`, `app.js`, `firebase-config.js` y `README.md`.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages termine el despliegue. El enlace tendrá este formato:

   `https://TU-USUARIO.github.io/pokeguess-online/`

7. Comparte ese enlace con tu rival. Uno crea la sala y envía el código de 5 caracteres; el otro abre el mismo enlace y se une con ese código.

## Controles y reglas de partida

1. Un jugador crea la sala; el otro se une con el código.
2. Cada jugador elige en su propio tablero una carta como Pokémon secreto. El secreto se guarda solo en el navegador de ese jugador.
3. El jugador cuyo turno aparece en pantalla hace una pregunta; el rival responde SÍ o NO.
4. Usa las cartas para descartar candidatos. El descarte es local, por lo que cada jugador mantiene sus propias deducciones.
5. Cuando creas saberlo, selecciona un Pokémon en el desplegable y pulsa **¡Adivinar!**. Si aciertas, ganas; si fallas, el turno pasa al rival.

## Limitaciones de esta primera versión

- Cada partida usa 36 especies elegidas al azar de todas las generaciones; no muestra las más de mil cartas a la vez. El conjunto de selección sí abarca las generaciones disponibles en PokéAPI.
- El secreto se guarda localmente en el navegador para no revelarlo al rival. Si el jugador cambia de dispositivo o borra el almacenamiento del navegador, deberá volver a elegirlo.
- La versión inicial no incluye chat libre, cuentas permanentes, ranking global ni reconexión avanzada.
- Para evitar que un jugador haga trampas, las reglas finales deberían validar turnos y respuestas en un servidor seguro.

## Fuentes

- [PokéAPI](https://pokeapi.co/)
- [Firebase Web](https://firebase.google.com/docs/web/setup)
- [GitHub Pages](https://docs.github.com/pages)
