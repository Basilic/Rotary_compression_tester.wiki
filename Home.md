# Mesure de compression pour moteur Rotatif

Propriétaire d'une RX-8 je me suis trouvé confronté a des problèmes moteurs sans que la concession local puissent faire un diagnostique faut d'appareil de mesure.

Après quelque recherche la mesure des compressions est quelque chose de plutôt trivial au niveau électronique/informatique.

Bien que potentiellement très couteux avec du matériel professionnel et de qualité, cette mesure peux etre effectué pour moins de 30€ pour peux qu'on soit un peu bricoleur, mais bien sure sans la précision (relatif).

La première phase du projet est donc la réalisation d'un cordon d’acquisition de donnée venant d'une sonde de pression électrique.

J'ai choisi de faire simple niveau matériel un clone d'Arduino Nano (7€ environ) et une sonde de pression 200PSI en 5V à 2% (20€ environ) câblé simplement directement sur l'Arduino le montage est alimenté par le PC.

L'acquisition se fait via le logiciel qui enregistre les valeurs et après l'acquisition calcul les pics et le régime moteur permettant de faire un diagnostique.

