# SpaceOne

Juego de naves 2D para uno o dos jugadores locales. Cada nave tiene un conjunto distinto de habilidades para enfrentar oleadas de enemigos y un jefe final.

![Portada del juego](SpaceOne/SpaceOne/Assets/FrontPage/SpaceOneFrontPage.png)

## Abrir el proyecto

1. Instalar Unity **6000.2.15f1**, versión registrada en [ProjectVersion.txt](SpaceOne/SpaceOne/ProjectSettings/ProjectVersion.txt).
2. En Unity Hub agregar la carpeta **SpaceOne/SpaceOne**. Contiene Assets, Packages y ProjectSettings.
3. Abrir `Assets/Scenes/InitialScreenScene.unity` y entrar en Play. En el menú, elegir la nave o el modo de dos jugadores.

## Controles

| Jugador | Movimiento | Disparo | Habilidad contextual |
| --- | --- | --- | --- |
| 1 | W A S D | J | K · Láser |
| 2 | Flechas | 2 del teclado numérico | 3 del teclado numérico · Escudo o ataque Fénix |

[Controles de ambos jugadores](SpaceOne/SpaceOne/Assets/ControlsAssets/Controls%202%20players.png)

## Dónde leer el código

- [Habilidades del primer jugador](SpaceOne/SpaceOne/Assets/Skills/MainSpaceShipSkills.cs) y [segundo jugador](SpaceOne/SpaceOne/Assets/Ships/MainSpaceshipP2/MainSpaceShipP2Script.cs).
- [Selección de ataques del jefe](SpaceOne/SpaceOne/Assets/BossAttackController.cs) mediante probabilidades acumuladas.
- [Orden de las escenas](SpaceOne/SpaceOne/ProjectSettings/EditorBuildSettings.asset) para los modos individual y cooperativo.

Para generar una distribución de escritorio, usar Build Profiles y elegir una carpeta Build fuera de Assets. Los binarios de Windows y el estado local del editor se excluyen del control de versiones. Los archivos .meta permanecen junto a sus recursos para conservar referencias.
