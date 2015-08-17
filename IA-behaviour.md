## Première mission

la première mission, un groupe d'ennemis vient détruire 3 containers dans une zone.
Le groupe apparaît à un certain timer. Une fois, les cibles détruites repartent à un point, et disparaissent.

### implémentation

Dans les choses à faire, il faut une première étape qui est quand est ce que l'événement a lieu (timer simple éventuellement).

Ensuite, créer des templates de vaisseau npc.

Ensuite, créer des templates d'objet pour les cibles (container). Avoir des points de hull, et gérer la destruction.

Ensuite, donner un comportement d'attaque envers un template d'objet (container).

S'il n'y a plus de cible, les vaisseaux repartent vers un point de saut, et disparaissent. (que veux dire disparaître?, changer de zone, vers une zone fantôme? id -1 donc ensuite, un process détruisant les objets en zone -1?)

### addendum

