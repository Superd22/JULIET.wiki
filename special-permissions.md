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
- `USER_CAN_ADMIN_TAG(tag)` peux modifier / affecter / désaffecter le tag en question

## Rangs

## Vaisseaux

## Administration
- `USER_IS_ADMIN(user)` user est un admin 
- `USER_CAN_SEE_ADMIN_LOGS` peut accèder aux LOGS juliet