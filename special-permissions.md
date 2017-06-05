Bien qu'il n'existe pas encore de "Q.G Permission" permettant de voir les permissions/droits de chacun sur JULIET, la V3 propose dors et déjà une approche plus granulaire des permissions que la v2, qui se limitait à du "tout ou rien".
Vous trouverez ci-dessous la liste complètes des permissions existante.

#Listes des permissions

## Global
- `USER_IS_SIBYLLA(user)` user est dans sibylla
- `USER_IS_LOGGED_IN(user)` user est connecté sur le forum
- `USER_CAN_SEE_JULIET(user)` user à accès à juliet. (= `USER_IS_LOGGED_IN(user)` + `USER_IS_SIBYLLA(user)`)

## UTILISATEUR
- `USER_CAN_ADMIN_TAGS(user)` peut changer les T.A.G.S de user
- `USER_CAN_ADMIN_RANKS(user)` peut changer le RANG de user
- `USER_CAN_ADMIN_SHIPS(user)` peut changer les vaisseaux de user

## Calendrier
- `USER_CAN_ADMIN_EVENT(event)` peut modifier/gérer l'event en question

## Tags
- `USER_CAN_ADMIN_TAG(user, tag)` peux modifier / affecter / désaffecter le tag en question
- `USER_CAN_GIVE_TAG_TO_USER(user, tag, target_user)` user peux donner le tag à target_user
- `USER_CAN_GIVE_TAG_TO_SHIP(user, tag, target_ship)` user peux donner le tag à target_ship
- `USER_CAN_GIVE_TAG_TO_SHIP_MODEL(user, tag, target_ship_model)` user peux donner le tag à target_ship_model
- `USER_CAN_GIVE_TAG_TO_SHIP_TEMPLATE(user, tag, target_ship_template)` user peux donner le tag à target_ship_template

## Rangs

## Vaisseaux
- `USER_CAN_EDIT_SHIP(user, ship)` peut modifier (pas supprimer) un vaisseau donné 
- `USER_CAN_ADMIN_SHIP_TYPES(user)` peut modifier/ajouter/supprimer les types de vaisseaux
- `USER_CAN_ADMIN_SHIP_TYPES_VARIANTS(user)` peut modifier/ajouter/supprimer des variantes aux types de vaisseaux
- `USER_CAN_ADMIN_VARIANTS_OF_SHIP(user, shipModel)` peut modifier/ajouter/supprimer des variantes à ce type de vaisseau 

## Administration
- `USER_IS_ADMIN(user)` user est un admin 
- `USER_CAN_SEE_ADMIN_LOGS` peut accèder aux LOGS juliet