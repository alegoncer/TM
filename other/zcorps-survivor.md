# Z-Corps Survivor — Roll20

Ficha de personaje no oficial para jugar a Z-Corps en Roll20 mediante Tampermonkey. Versión inicial publicada: **0.3.5**.

## Instalación

1. Instala [Tampermonkey](https://www.tampermonkey.net/) en tu navegador.
2. Abre [el instalador de Z-Corps Survivor](https://raw.githubusercontent.com/alegoncer/TM/main/other/zcorps-survivor.user.js) y confirma la instalación.
3. Entra en tu partida de Roll20 y abre un personaje en una ventana independiente (popout).
4. Crea una ficha nueva o importa tu copia JSON. Si el asistente de verificación lo solicita, cierra la ventana y vuelve a abrirla desde la partida.

Si ya tienes una copia instalada manualmente, acepta su sustitución para conservar una sola instancia del script. Comprueba que las actualizaciones automáticas estén habilitadas en Tampermonkey.

**No uses F5 para recargar el popout**: ciérralo y vuelve a abrirlo desde la partida.

## Uso

- Resumen y favoritos: clic izquierdo para tirar; clic derecho para configurar la tirada.
- Combate: iniciativa automática, contador de acciones, armamento y munición.
- Salud: asistentes de heridas, estrés y curación; revisa el resultado antes de aplicarlo.
- Inventario: objetos y contenedores personalizables.
- Diario: notas e historial.
- Configuración: progresión, apariencia, 14 temas, niveles de animación, importación y exportación JSON/PDF.

La ficha guarda sus datos en atributos ZC_ del personaje de Roll20. Se recomienda exportar copias JSON periódicas. No requiere Roll20 Pro ni bibliotecas externas. Los cambios de Roll20 pueden afectar a su funcionamiento.

## Actualizaciones

El userscript incluye @updateURL y @downloadURL apuntando a su dirección permanente en este repositorio. Tampermonkey podrá comprobar nuevas versiones cuando se publique un número de versión superior.

## Estado y soporte

La versión 0.3.5 es la candidata a versión estable tras las pruebas de desarrollo y persistencia. Queda pendiente su validación prolongada con varios jugadores. Comunica incidencias en [Issues](https://github.com/alegoncer/TM/issues), indicando la versión, navegador y pasos para reproducirlas; no adjuntes información privada de tu partida.

Proyecto independiente, no afiliado a Roll20 ni a los titulares de Z-Corps.
