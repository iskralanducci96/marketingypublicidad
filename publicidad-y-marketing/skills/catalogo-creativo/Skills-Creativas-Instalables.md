# Skills creativas instalables (comunidad GitHub y catálogo de la organización)

Preparado el 10 de diciembre de 2026. Son candidatas para cubrir los huecos del paquete actual: video, cómics, letras y música, 3D y motion. No están instaladas todavía.

Aviso: las skills de la comunidad ejecutan código. Antes de instalar, revisar el repositorio, su licencia y los permisos que pide. Las cifras de estrellas y las calificaciones de seguridad cambian, así que conviene verificarlas el día de instalar.

---

## A. Catálogo de plugins de tu organización (la vía más segura)

Se instalan desde Claude con un clic. Varias requieren iniciar sesión en un servicio externo o consumen créditos de ese servicio.

| Plugin | Para qué sirve | Cubre |
|---|---|---|
| **AI Video Editor & Timeline by ManyMotions** | Generar tomas e imágenes, cortarlas en timeline multipista con transiciones y subtítulos, exportar MP4 | Edición de video |
| **VideoDB** | Editar, cortar, subtitular y buscar videos | Edición de video |
| **Video Cleanup** | Limpiar audio y calidad de imagen, marca de agua, tarjeta final (corre en Claude Code, requiere Python y ffmpeg) | Postproducción |
| **video-shotcraft** | Videos de producto cinematográficos con Remotion, recetas de tomas, SFX | Video de producto |
| **Creative Claw** | Fotos de producto a video-anuncios, UGC, personajes consistentes, voz y música | Anuncios y reels |
| **AI Video & Image Generator by Clipwave** | Texto a imagen y a video | Generación |
| **Abracadabrax Song & Music Maker** | Claude escribe la letra y se canta y produce la canción | Letras y música |
| **Abracadabrax Background Music Generator** | Música instrumental de fondo para video, podcast, anuncio | Música |
| **watch-video** | Claude "mira" un video: fotogramas y transcripción | Análisis de video de referencia |
| **Ad Copy & Creative Preflight** | Revisa textos de anuncios contra reglas de plataformas | Anuncios |

## B. Comunidad en GitHub

### Video
- **artemnovitckii/claude-editing-skills**: 11 skills; seis flujos que editan clips de una persona hablando según sus palabras y cinco estilos fotográficos con plantillas. Se instala con su script o como plugin. Requiere ffmpeg, Node y una clave de Groq para la transcripción.
- **digitalsamba/claude-code-video-toolkit** (licencia MIT): producción de video completa con Remotion, ElevenLabs, FFmpeg y Playwright. Incluye música con ACE-Step (letras y escenas) y video con LTX-2.
- **Viprasol-Tech/claude-video-editing-skills**: estilos de edición; incluye **comic-panel** (edición tipo cómic con globos de diálogo, puntos de semitono y sellos POW/BAM). Instalación: `npx -y skills add Viprasol-Tech/claude-video-editing-skills --skill comic-panel --agent claude-code`.
- **Vincentwei1021/video-shotcraft**: `npx skills add Vincentwei1021/video-shotcraft`.
- **wshuyi/remotion-video-skill**: video programático en React.
- **louisedesadeleer/cut-video, clipify, b-roll-finder**: cortar silencios, sacar clips destacados, buscar b-roll.
- **agricidaniel/claude-shorts**, **kurbaitaev/ghost-editor** y **ychoi-kr/claude-ffmpeg-skill**: cortos verticales, edición y uso de ffmpeg.
- **maystudios/claude-skills**: análisis de video, audio a MIDI, sintetizador MIDI.

### Creativo general, imagen, música
- **frankxai/creator-skills**: producción creativa (ruteo de video, música, generación de imágenes, voz de marca) y una revisión de planes de video.
- **eachlabs/skills**: videos, imágenes, música, locuciones y letras con IA, desde la terminal.
- **SamurAIGPT/generative-media-skills**: dirección de cine e imagen razonada.
- **saren-ai/claude-skills**: prompts creativos para guiones de video, composición musical y arte visual.
- Una skill de la comunidad (heygen-com) cubre cualquier tipo de video, incluyendo cómic y 3D; vale la pena revisarla en el directorio de vibehackers.io.

### Renders y 3D
- **impertio-studio/Three.js-Claude-Skill-Package**: escenas 3D en Three.js.
- Repositorios de skills de Three.js (`threejs-skills`).

### Colecciones oficiales y listas para seguir explorando
- **anthropics/skills**: repositorio oficial (arte algorítmico, diseño de interfaces, documentos).
- **travisvn/awesome-claude-skills**, **BehiSecc/awesome-claude-skills**, **VoltAgent/awesome-agent-skills**, **ComposioHQ/awesome-claude-skills**.
- Directorios: vibehackers.io (sección Media y Video), skillsdirectory.com (con calificación de seguridad), tella.com/skills.

---

## Recomendación para empezar

1. **Cómics**: Viprasol comic-panel (cómic en video) y, para páginas de cómic en imagen, combinar con Higgsfield y canvas-design que ya están instalados. No encontré una skill de comunidad dedicada a páginas de cómic.
2. **Letras y música**: plugin Abracadabrax Song & Music Maker (de la organización) y ACE-Step del toolkit de digitalsamba.
3. **Edición de video**: ManyMotions o VideoDB (organización) y claude-editing-skills (comunidad).
4. **Renders 3D**: ya cuentas con Scene Builder 3D en Higgsfield; Three.js solo si se necesitan escenas web interactivas.

Pendiente de definir: cuáles instalar. Los de la organización se activan con un clic; los de GitHub se instalan en Claude Code o se suben como skill propia en Configuración, Capacidades.
