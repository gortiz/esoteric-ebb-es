# Esoteric Ebb — Traducción al Español (Beta v1.3+)

> [!NOTE]
> **Compatibilidad:** Diciembre de 2026 — Basado en la **versión 1.0 de la traducción de Jordison** (16 de octubre de 2026). Comprobado con la rama beta oficial de localización (**v1.3+**) de *Esoteric Ebb* en la build del 16 de diciembre de 2026: todas las claves coinciden con la carpeta `Template` del juego.

Traducción comunitaria al castellano para el RPG de investigación y fantasía noir **Esoteric Ebb**, adaptada a la arquitectura nativa de localización introducida por el desarrollador en Steam.

---

## Agradecimientos y Origen del Proyecto

* **Traducción:** Todo el texto de esta localización es obra de **Jordison**, que lo adaptó al sistema oficial de idiomas de la v1.3 y lo revisó varias veces (género de los personajes, términos del glosario, erratas y frases con el sentido cambiado). Si te gusta la traducción, pásate por su guía comunitaria y dale apoyo:  
  👉 [Guía de traducción de Jordison en Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3682011521).
* **Este repositorio:** Publica la traducción de Jordison en GitHub para que sea fácil de descargar, seguir y corregir. La primera versión del repositorio (13 de octubre de 2026) completaba con IA el texto nuevo de la v1.3. La sustituye la versión 1.0 de Jordison, más completa y revisada.

---

## Nota Personal del Autor

* **Mejoras progresivas:** A medida que vaya jugando la aventura, iré corrigiendo y puliendo a mano cualquier diálogo, errata o incoherencia que me vaya encontrando.
* **Sin compromiso de mantenimiento futuro:** Mi intención **no es mantener activamente este repositorio a largo plazo** ni actuar como equipo de soporte. He preparado esta traducción principalmente para mí mismo, para poder disfrutar del juego más relajadamente en mi idioma, y la comparto abiertamente con la comunidad para que cualquiera pueda aprovecharla, bifurcarla (*fork*), corregirla o redistribuirla como mejor le parezca.

---

## Instrucciones de Instalación

La beta 1.3 de *Esoteric Ebb* incluye soporte nativo para idiomas, por lo que **no necesitas ningún modloader (ni BepInEx, ni MelonLoader)** ni instalar DLLs externas.

### Paso 1: Descargar
Descarga la carpeta [`Spanish/`](./Spanish) de este repositorio (o descarga el archivo `.zip` desde el botón verde **Code > Download ZIP** de GitHub).

### Paso 2: Copiar al directorio del juego
1. En tu biblioteca de Steam, haz clic derecho sobre **Esoteric Ebb** > **Administrar** > **Ver archivos locales**.
2. Navega a la siguiente ruta dentro de la carpeta del juego:
   ```text
   Esoteric Ebb_Data/StreamingAssets/Localization/
   ```
3. Pega la carpeta `Spanish` dentro de `Localization/`. Debe quedar así:
   ```text
   Esoteric Ebb_Data/StreamingAssets/Localization/Spanish/
   ├── Dialogs.csv
   ├── EntityInfo.csv
   ├── Feats.csv
   ├── Glossary.csv
   ├── ItemTexts.csv
   ├── MiscTexts.csv
   ├── NPCInfo.csv
   ├── Popups.csv
   ├── QuestPoints.csv
   ├── SheetInfo.csv
   ├── SpellTexts.csv
   └── UIElements.csv
   ```

> [!IMPORTANT]
> Instala **solo una** carpeta de traducción al español. La carpeta `Spanish` de este repositorio y la carpeta `Espanol` del zip de Jordison usan el mismo código de idioma (`ES`). Si tienes las dos, borra una.

### Paso 3: Activar en el juego
1. Inicia el juego desde Steam.
2. Ve a **Opciones > Idioma** y selecciona **Español**.
3. **Atajos útiles dentro del juego:**
   * Pulsa <kbd>V</kbd> o <kbd>B</kbd> para alternar rápidamente entre idiomas.
   * Pulsa <kbd>Ctrl</kbd> + <kbd>R</kbd> en cualquier momento para **recargar los textos en tiempo real** sin reiniciar la partida si editas algún archivo CSV.

---

## Cobertura de la Traducción

* **Total:** el 99,9 % del juego (más de 81.000 textos).
* **Diálogos:** más de 76.000 líneas. Las 26 líneas vacías son exclamaciones (`...!`) que salen en inglés, sin cambios.
* **Interfaz, menús, glosario, objetos, dotes, hechizos, misiones y fichas:** traducidos.
* **Control de Calidad (QA):** las etiquetas TextMeshPro (`<i>`, `<b>`, `<shake>`, `<wiggle>`, `<color>`) y los tokens de sustitución (`{0}`, `{1}`) están balanceados en todas las líneas.
* **Actualizaciones del juego:** los textos nuevos salen en inglés (`FallbackLanguage` es `EN`) hasta que se traduzcan.

---

## Licencia y Propiedad Intelectual

* El texto de esta traducción se publica bajo licencia libre **[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](./LICENSE)**. Eres libre de compartir, modificar y redistribuir el material siempre que atribuyas la autoría y mantengas la misma licencia libre.
* **Propiedad intelectual:** *Esoteric Ebb* es propiedad exclusiva de **Christoffer Bodegård**. Esta localización es un proyecto no oficial sin fines de lucro creado de acuerdo con la [publicación del desarrollador en Steam animando a la comunidad a crear sus propias traducciones](https://store.steampowered.com/news/app/2057760/view/667250959956574521?l=spanish).
