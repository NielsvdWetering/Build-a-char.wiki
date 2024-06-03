# Endpoints

## CHARACTER
POST "characters" create: submit new character data

## RACE
GET "races" getAll: return array of race names<br>
GET "races/{id}" getById: return single race (if exists) with stats

## CLASS
GET "classes" getAll: return array of class names<br>
GET "classes/{id}" getById: return single class (if exists) with allowed equipment (array of tool/armor/weapon ids)

## WEAPON
GET "weapons" getAll: return array of weapons (id + name)

## ARMOR
GET "armors" getAll query params: [type]: return array of armors (id + name)

## TOOL
GET "tools" getAll: return array of tools (id + name)
