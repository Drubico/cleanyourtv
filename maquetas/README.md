# Maquetas de la pantalla de inicio

Ideas para reemplazar la pantalla "de canales" (`channel_home`) del tema `canales`. Son dibujos a tamaño de tele (1280×720) con las apps del DrubiCast y YouTube seleccionado. **Todavía no están en el launcher.**

Cada maqueta es una página HTML que se abre en el navegador. El `.jpg` es su captura a 2×.

## Idea 2: estante de cassettes (la elegida)

![Estante de cassettes](idea2-estante-cassettes.jpg)

Cada app es un cassette VHS. El seleccionado sale al frente y enseña su portada, y OK lo "mete" en la casetera. La hora sale en la pantallita verde de la casetera.

- **De tienda**: Disney+, Max, YouTube, Kick y Twitch, cada uno con su portada.
- **Grabados en casa**: Jellyfin y Liss TV, con etiqueta escrita a mano.
- **Adorno**: los cassettes acostados, el cactus y la foto no abren nada.

Se eligió esta idea porque aguanta muchas apps. Caben unas 12 o 13 por estante, y con más apps se puede hacer esto:

- **Un estante por categoría** (películas y series, en vivo, juegos, herramientas). ◀ ▶ recorre el estante y ▲ ▼ sube o baja al estante de al lado.
- **Lomos automáticos.** Cada lomo se dibuja solo con el color del ícono y el nombre de la app, más un estilo retro elegido a partir del nombre del paquete, así que siempre sale igual. Una app nueva aparece sin hacer nada.
- **Portadas opcionales.** Las apps favoritas pueden llevar una portada propia que viaja en la carpeta del tema, no dentro del APK.

## Idea 1: cuarto acogedor

![Cuarto acogedor](idea1-cuarto-acogedor.jpg)

Un cuarto de noche visto en diagonal. Cada objeto es una app y el seleccionado brilla con su color. La ventana mostraría el cielo según la hora.

| Objeto | App |
|---|---|
| Tele grande | YouTube |
| Estante de películas | Jellyfin |
| Tele vieja | Liss TV |
| Maquinita | Kick |
| Póster de estrellas | Disney+ |
| Palomitas | Max |
| Control | Twitch |

Se descartó porque en un cuarto solo caben 7 u 8 objetos.

## Cómo regenerar las capturas

Las páginas usan fuentes de Google Fonts, así que necesitan internet. Desde esta carpeta, con un Chromium sin ventana:

```bash
headless_shell --no-sandbox --hide-scrollbars --window-size=1280,720 \
  --force-device-scale-factor=2 --virtual-time-budget=6000 \
  --screenshot="$PWD/idea2-estante-cassettes.png" "file://$PWD/idea2-estante-cassettes.html"
```

En drubicorp sirve el `headless_shell` de `~/.cache/ms-playwright`. Si se queja de librerías que faltan (`libatk`, `libgbm`, `libXi`…), se bajan con `apt-get download` y `dpkg -x` a una carpeta y se apunta `LD_LIBRARY_PATH` a ella, sin usar sudo.
