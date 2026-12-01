# The Last Life

> Un roguelike de acción donde un gato fantasma desciende por los nueve círculos del infierno para recuperar las vidas que perdió.

## Historia

Entre la vida y la muerte existe un inframundo dividido en nueve círculos, donde cada círculo es un reino con su propio color, sus propios castigos y sus propias criaturas, y todos están gobernados por el Diablo. Allí aparece Asahi, un gato fantasma que alguna vez tuvo nueve vidas y las perdió todas, y que, atrapado entre el mundo de los vivos y el de los muertos, está dispuesto a lo que sea por volver a la vida. Un día se encuentra con el Diablo y cierra un trato con él: recuperará sus nueve vidas si logra superar las pruebas de cada círculo del infierno. Pero el Diablo no piensa ponérselo fácil, porque cada círculo está custodiado por enemigos y jefes que castigan el pecado que representa, hasta llegar al último círculo, donde espera el Demonio Limón. Si Asahi logra vencerlo, recupera sus nueve vidas y se abre un portal que le permite escapar del infierno y volver a la vida. En el camino, Asahi consigue mejoras en los altares y compra objetos con las monedas que suelta cada enemigo, y cada vez que cae debe empezar de nuevo, al estilo de un roguelike.

## Cómo jugar

1. Clonar o descargar el repositorio completo (por ejemplo, con **Code > Download ZIP** y extrayendo la carpeta), manteniendo `TheLastLife.nlogo.nlogox` en la misma carpeta que la carpeta `img/` (el juego carga sus sprites y fondos desde ahí)[cite: 21].
2. Abrir `TheLastLife.nlogo.nlogox` en NetLogo (versión 6.x o superior)[cite: 3, 21].
3. Presionar el botón **setup** y luego el botón **go**[cite: 3].
4. Mantener el cursor del mouse dentro de la ventana del juego, porque Asahi se mueve hacia él.

### Controles

| Control | Acción |
| --- | --- |
| **Mouse** (mover el cursor) | Asahi camina hacia donde apunta el cursor |
| **Clic izquierdo** | Brinco Gatuno: un salto rápido hacia el cursor que esquiva ataques (0,5 s de invulnerabilidad, recarga de 1 s) |
| **W / A / S / D** | Atacar con zarpazo hacia arriba / izquierda / abajo / derecha |
| **E** | Usar el objeto equipado (Pistola Láser o Brújula), recarga de 30 s |
| **Q** | Usar la habilidad especial (Implosión o Píldora), recarga de 30 s |

Asahi se mueve con el mouse y ataca con el teclado, por lo que W, A, S y D no sirven para caminar.

### Reglas

- Asahi empieza con **5 vidas**. Cada golpe enemigo le quita una y le da un breve instante de invulnerabilidad. Los enemigos pueden soltar corazones que devuelven vida y monedas.
- Las **monedas** se usan en las tiendas del inframundo para comprar objetos, habilidades y mejoras de estadísticas.
- Los **altares** ofrecen una mejora permanente que se elige tocándola (daño, velocidad, vida, rango, cadencia, zarpazo amplio, escopeta o lanza).
- Para pasar al siguiente nivel hay que **eliminar a todos los enemigos** del círculo, lo que abre el portal, y entrar en él. Los altares y las tiendas tienen el portal abierto desde el inicio o se abre al elegir una mejora.
- La dificultad (enemigos con más vida, más velocidad y ataques más frecuentes) sube a medida que se avanza.
- Los jarrones del escenario se pueden romper con los zarpazos y a veces sueltan monedas.

### Cómo se gana y cómo se pierde

- **Se gana** al derrotar al Demonio Limón en el último círculo (tres fases). Al caer suelta *Las 9 Vidas*; al recogerlas se abre el portal final en el centro del mapa, y al entrar en él aparece el mensaje de victoria.
- **Se pierde** cuando Asahi se queda sin vidas. Aparece el mensaje "Asahi ha perdido su última vida" y hay que presionar **setup** para reintentar desde el principio.

## Niveles

El juego tiene 18 niveles: el pacto inicial, los 9 círculos del infierno, 3 altares de mejoras y 5 tiendas entre los círculos. Las capturas de pantalla están en `capturas/`[cite: 21].

### Nivel 1: El Pacto (tutorial)
Asahi llega al infierno y cierra el trato con el Diablo. Es un nivel de controles, sin enemigos, con el portal abierto.

![Nivel 1](capturas/nivel-1.png)

### Nivel 2: Círculo I, El Limbo
Un río atraviesa el mapa. Fantasmas persiguen a Asahi cuerpo a cuerpo y un llorón dispara lágrimas desde el río.

![Nivel 2](capturas/nivel-2.png)

### Nivel 3: Altar del Pacto I
Altar con tres mejoras para elegir una: daño, velocidad o vida.

![Nivel 3](capturas/nivel-3.png)

### Nivel 4: Círculo II, La Lujuria
Cuatro tornados fijos en las esquinas lanzan proyectiles de viento, mientras un embestidor carga y se lanza contra Asahi.

![Nivel 4](capturas/nivel-4.png)

### Nivel 5: Altar del Pacto II
Altar con tres mejoras para elegir una: rango, cadencia o zarpazo amplio.

![Nivel 5](capturas/nivel-5.png)

### Nivel 6: Círculo III, La Gula (jefe)
Una bola de carne gigante persigue a Asahi y salta sobre su posición, marcando primero el lugar con un objetivo rojo y creando una onda expansiva al caer. Al ser derrotada se divide en dos más pequeñas y rápidas.

![Nivel 6](capturas/nivel-6.png)

### Nivel 7: Tienda del Inframundo
Se pueden comprar con monedas la Pistola Láser o la Brújula (objetos que se usan con E).

![Nivel 7](capturas/nivel-7.png)

### Nivel 8: Círculo IV, La Avaricia
Dos bolsas de oro huyen de Asahi y sueltan monedas al ser golpeadas, mientras monedas gigantes ruedan de un lado al otro del mapa.

![Nivel 8](capturas/nivel-8.png)

### Nivel 9: Tienda de Estadísticas I
Se pueden comprar mejoras permanentes de daño, velocidad o cadencia.

![Nivel 9](capturas/nivel-9.png)

### Nivel 10: Círculo V, La Ira
Un enjambre de fantasmas ataca a Asahi. Cuando golpea a uno de ellos, todos se enojan.

![Nivel 10](capturas/nivel-10.png)

### Nivel 11: Tienda de Estadísticas II
Se pueden comprar mejoras permanentes de vida, rango o daño.

![Nivel 11](capturas/nivel-11.png)

### Nivel 12: Círculo VI, La Herejía (jefe)
Un padre que reza invoca una lluvia de crucifijos que explotan sobre Asahi y sobre zonas del mapa, y mientras lo hace es invulnerable. Cuando se cansa queda vulnerable, y cada vez que recibe un tercio de su vida en daño vuelve a empezar el bombardeo.

![Nivel 12](capturas/nivel-12.png)

### Nivel 13: Altar de Evolución
Asahi evoluciona su forma de atacar: la Escopeta (tres zarpazos de menor alcance) o la Lanza (zarpazo delgado de mucho alcance).

![Nivel 13](capturas/nivel-13.png)

### Nivel 14: Círculo VII, La Violencia
Fantasmas pasivos vagan sin atacar y fantasmas de ira los cazan. Cada vez que uno elimina a un pasivo, se pone furioso y se lanza a gran velocidad contra Asahi.

![Nivel 14](capturas/nivel-14.png)

### Nivel 15: Tienda de Estadísticas III
Se pueden comprar de nuevo mejoras de daño, velocidad o cadencia.

![Nivel 15](capturas/nivel-15.png)

### Nivel 16: Círculo VIII, El Fraude
Fantasmas engañosos se acercan sosteniendo una mejora falsa; al llegar a Asahi lo golpean, se revelan y salen corriendo.

![Nivel 16](capturas/nivel-16.png)

### Nivel 17: Tienda Especial
Se pueden comprar las habilidades que se usan con Q: Implosión (daño en área) o Píldora (recupera una vida y aumenta el daño por un momento).

![Nivel 17](capturas/nivel-17.png)

### Nivel 18: Círculo IX, Los Traidores (jefe final)
El Demonio Limón tiene tres fases. En la primera recorre las esquinas disparando proyectiles; en la segunda huye de Asahi, invoca fantasmas y lanza ráfagas; en la tercera persigue a Asahi, salta sobre él y dispara un cono de fuego. Al vencerlo, Asahi recupera sus nueve vidas y escapa por el portal final.

![Nivel 18](capturas/nivel-18.png)

## Creadores

| Nombre | Código | Correo UTP | Usuario GitHub |
| ------------ | ------ | ----------- | -------------- |
| Bill Savant Cardona Mesa | 1089600515 | savant.cardona@utp.edu.co | Savant-Utp |
| Marie Angelina Castañeda Crespo | 1140415152 | marie.castaneda@utp.edu.co | mariiic12 |
