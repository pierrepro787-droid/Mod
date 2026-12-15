# Script de voix — Shine Roulettinette

Chaque événement a plusieurs variantes : le mod en joue une au hasard. Tu peux n'enregistrer que la première (le fichier sans numéro) ; les autres sont facultatives.
Fichiers `.ogg` mono, moins de 5 s (le `countdown` doit durer ~3 s), à déposer dans `src/main/resources/assets/shine_roulettinette/sounds/voice/`.

| Fichier | Phrase |
|---|---|
| `start.ogg` | « C'est parti ! Que la roulette désigne ses victimes ! » |
| `start_2.ogg` | « Bienvenue dans Shine Roulettinette ! Bonne chance… vous allez en avoir besoin. » |
| `start_3.ogg` | « La partie commence ! Accrochez-vous ! » |
| `countdown.ogg` | « Trois ! Deux ! Un ! » |
| `countdown_2.ogg` | « Attention… trois, deux, un ! » |
| `select.ogg` | « La roue tourne… qui sera la prochaine victime ? » |
| `select_2.ogg` | « Roulez, roulez, roulette ! À qui le tour ? » |
| `select_3.ogg` | « Quelqu'un va passer un sale moment… » |
| `level_1.ogg` | « Oh, ça va, celle-là est gentille. » |
| `level_1_2.ogg` | « Une petite contrainte pour s'échauffer ! » |
| `level_1_3.ogg` | « Allez, c'est cadeau. » |
| `level_2.ogg` | « Ça commence à se corser… » |
| `level_2_2.ogg` | « Hum, ça devient intéressant. » |
| `level_2_3.ogg` | « Tu vas la sentir passer, celle-là. » |
| `level_3.ogg` | « Aïe, ça va piquer ! » |
| `level_3_2.ogg` | « Oh là là, bon courage ! » |
| `level_3_3.ogg` | « Ça, c'est du sérieux. » |
| `level_4.ogg` | « Oh non… pas celle-là ! » |
| `level_4_2.ogg` | « Extrême ! Je ne voudrais pas être à ta place. » |
| `level_4_3.ogg` | « Que les dieux de Minecraft te protègent ! » |
| `level_5.ogg` | « C'EST LE CHAOS TOTAL ! » |
| `level_5_2.ogg` | « Plus rien n'a de sens ! Bonne chance ! » |
| `level_5_3.ogg` | « Le chaos est lâché ! » |
| `pause.ogg` | « Partie en pause. » |
| `pause_2.ogg` | « On souffle un peu… pause ! » |
| `exhausted.ogg` | « La roulette est épuisée ! Plus rien à vous donner. » |
| `exhausted_2.ogg` | « Plus de contraintes… vous avez tout pris ! » |

## Conversion (ffmpeg)

```bash
ffmpeg -i mon_enregistrement.wav -ac 1 -ar 44100 -c:a libvorbis -q:a 5 start.ogg
```
