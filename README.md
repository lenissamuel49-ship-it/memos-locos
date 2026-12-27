# Memes Locos (Fabric 1.20.1, Java 17, Yarn)

El Java pasa una comprobación de sintaxis, pero **no se ha compilado ni probado en juego**.

## Árbol
```
build.gradle · settings.gradle · gradle.properties · .github/workflows/build.yml
src/main/java/com/ejemplo/memeslocos/
  MemesLocos · Config · ModContent · Net · Scheduler
  Effects (muertes, vaca, pollo, golpes, comida, domar) · Mining (minerales y tala) · SheepDrama · Laser · Jealousy · AuraBattles
  mixin/  LivingEntity · ServerPlayerEntity · TameableEntity · AbstractHorseEntity
  client/ MemesLocosClient (overlays, HUD, animaciones)
src/main/resources/
  fabric.mod.json · memes_locos.mixins.json
  assets/memes_locos/ sounds.json · sounds/ · textures/ · lang/ · models/
tools/ generar_recursos.py · comprobar.py
```

## Sonidos
En `src/main/resources/assets/memes_locos/sounds/`, con estos nombres (los actuales son pitidos de relleno):
`que_bendicion`, `comer_jajaja`, `ding_dong`, `talando`, `aura_battle`, `laser_shot`, `jealousy_alert`,
`sheep_one_heart`, `chicken_bucket`, `meme_death`, `tame` (todos `.ogg`).
Formato OGG Vorbis, **mono** (en estéreo no se atenúan con la distancia). Después hay que recompilar,
o ponerlos en un resource pack con la ruta `assets/memes_locos/sounds/`.

## Pantallas
`textures/screens/esqueleto.png`, `jugador.png`, `aura.png`, `generico.png` (256x144).
Para una nueva: añade el PNG y una entrada en `muertes` con el id del mob, por ejemplo `"minecraft:creeper"`.

## Configuración
`config/memes_locos.json` se crea al abrir el juego. Recarga con `/memeslocos recargar` (requiere trucos/op).
Manda la config del anfitrión o del servidor.
| Clave | Por defecto |
|---|---|
| probLaser / probLaserDevastador | 0.10 / 0.02 |
| probBatallaAura / probCelos | 0.30 / 0.10 |
| bloquesLaser | 10 |
| laserRompeCofres / laserDaniaJugadores | true / false |
| mobsInmunes (al láser) | vacío |
| bloquesProtegidos | bedrock (los irrompibles siempre) |
| minerales | nombre y `aura` de cada bloque (5000) |
| enfriamientoTalaTicks | 40 |
| castigoAura | debilidad, muerte o nada |
| nombresAura | ["Will"] |

## Cómo funciona cada cosa
- Pantallas de muerte: cuando muere un **jugador**, según quién lo mató. Los cercanos ven una tarjeta.
- Aura: dos mobs iguales a 4 bloques de distancia, cerca de un jugador.
- Láser: sale de tus ojos hacia donde miras al matar un mob. Las muertes del láser no lanzan otro.
- Celos: hostil sin ninguno de su especie, que ve a 2+ mobs de otras, a 24 bloques de un jugador.
- Oveja: avisa al quedar a 1 corazón, o en el momento del golpe letal. No la salva.
- Minería: ding dong, calavera y aura visual. El contador se reinicia al cerrar el mundo.
- Tala: al empezar a picar madera con hacha y al romperla, un sonido por zona.
- Aura: también puede saltar cuando dos mobs iguales se pegan.

## Probar
Pon las probabilidades en 1.0 y recarga. Usa supervivencia para celos y muertes.
`/summon skeleton`, `/summon cow`, `/summon sheep`, `/give @s memes_locos:cubeta_pollo`.

## Multijugador
Todos (anfitrión y amigos) necesitan el mismo jar y Fabric API.
LAN: abre el mundo y pulsa "Abrir en LAN". Servidor Fabric: copia ambos jar en `mods/` del servidor.
El mensaje de muerte vanilla también sale; para ocultarlo: `/gamerule showDeathMessages false`.
