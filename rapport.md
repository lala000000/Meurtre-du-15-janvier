# Résolution du meurtre du 15 Janvier 2018

### Il a fallu en premier lieu rechercher les crimes s'étant déroulé le 15 jenvier :

```sql
Select * FROM crime_scene_report WHERE city = 'SQL City' AND date LIKE 20180115;
```

- SELECT *  → sélectionne toutes les colonnes.
- FROM crime_scene_report  → recherche dans la table des rapports de crime.
- WHERE  → filtre selon la ville et la date.


### On tombe sur un seul meurtre en particulier : 
``````
| date     | type   | description                                                           | city      |
|----------|--------|------------------------------------------------------------------------|----------|
| 20180115 | murder | Security footage shows that there were 2 witnesses. The firt witness lives at the last house on "Northwestern Dr".The second witness, named Annabel, lives somewhere on "Franklin Ave".                | SQL City | v
``````


### On commence donc les recherche sur les temoins pour plus tard collecter leurs témoignages. À commencer pas Annabel :

```sql
Select id, name FROM person WHERE name LIKE '%Annabel%';
```
- LIKE → permet une recherche partielle.
- % signifie n’importe quels caractères avant ou après.

``````
| id    | name               |
|-------|--------------------|
| 16371 | Annabel Miller     |
| 78354 | Annabell Siona     |
| 78799 | Annabell Droneburg |
| 86541 | Annabell Zwilling  |
``````


### Nous avons retrouvé Annabel Miller. Il faut maintenant consulter son interview :

```sql
Select transcript FROM interview WHERE person_id = 16371;
```
``````
| transcript |
|------------|
| I saw the murder happen, and I recognized the killer from my gym when I was working out last week on January the 9th. |
``````

### Nous avons donc une première information sur le tueur : il était à la salle de sport du témoin le 9 janvier 2018.

### Il faut maintenant rechercher le second témoin. Nous savons qu'il habite la derniere résidence de Northwerstern Dr. 


```sql
Select name,id FROM person WHERE address_street_name LIKE '%Northwestern%' AND address_number = (Select MAX(address_number) FROM person);
```
- MAX(address_number) → récupère le numéro de maison le plus élevé.
- Cela permet d’identifier la dernière maison de la rue.

``````
| name             | id    |
|------------------|-------|
| Morty Schapiro   | 14887 |
``````

### Comme pour Annabel, il faut voir le transcript de Morty pour relayer le plus d'information sur le tueur.

```sql
Select transcript FROM interview WHERE person_id = 14887;
```
``````
| transcript |
|------------|
| I heard a gunshot and then saw a man run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with "48Z". Only gold members have those bags. The man got into a car with a plate that included "H42W". |
``````

### Avec toutes ces informations (gold member, présent à la salle de sport le 9 janvier et une plaque incluant 'H42W'), nous allons tout rassembler en une seule requete : 


```sql
SELECT 
    person.name,
    get_fit_now_member.id,
    get_fit_now_member.membership_status,
    drivers_license.plate_number,
    get_fit_now_check_in.check_in_date
FROM get_fit_now_member
JOIN get_fit_now_check_in 
    ON get_fit_now_check_in.membership_id = get_fit_now_member.id
JOIN person 
    ON person.id = get_fit_now_member.person_id
JOIN drivers_license 
    ON drivers_license.id = person.license_id
WHERE get_fit_now_member.membership_status = 'gold'
AND drivers_license.plate_number LIKE '%H42W%'
AND get_fit_now_check_in.check_in_date = 20180109;
```

```
| name          | id    | membership_status | plate_number | check_in_date |
| ------------- | ----- | ----------------- | ------------ | ------------- |
| Jeremy Bowers | 48Z55 | gold              | 0H42W2       | 20180109      |
``` 

### L'enquete n'est cependant pas terminée. Maintenant que l'on connait l'identité du meurtrier, on l'identifie afin de connaitre son motif.

```sql
SELECT id 
FROM person 
WHERE name = 'Jeremy Bowers';
```
``````
| id    |
| ----- |
| 67318 |
``````

### Ci-dessous la'interview de Jeremy : 

```sql
Select transcript FROM interview WHERE person_id = 67318;
```

``````
| transcript |
|------------|
| I was hired by a woman with a lot of money. I don't know her name but I know she's around 5'5" (65") or 5'7" (67"). She has red hair and she drives a Tesla Model S. I know that she attended the SQL Symphony Concert 3 times in December 2017. |
`````` 
### Jeremy Bowers dit qu’il a été engagé par :

- Une femme très riche
- Cheveux roux
- 5’5" à 5’7"
- Conduit une Tesla Model S
- A assisté au SQL Symphony Concert 3 fois en décembre 2017

### Il faut maintenant identifier cette femme.

- Personne riche → table income
- Voiture Tesla Model S → table drivers_license
- Présence au concert → table facebook_event_checkin
- Sexe féminin + cheveux roux + taille → table drivers_license

```sql
SELECT 
    person.name,
    income.annual_income,
    COUNT(*) AS concert_visits_dec_2017
FROM person
JOIN drivers_license
    ON drivers_license.id = person.license_id
JOIN income
    ON income.ssn = person.ssn
JOIN facebook_event_checkin
    ON facebook_event_checkin.person_id = person.id
WHERE drivers_license.gender = 'female'
AND drivers_license.hair_color = 'red'
AND drivers_license.height BETWEEN 65 AND 67
AND drivers_license.car_make = 'Tesla'
AND drivers_license.car_model = 'Model S'
AND facebook_event_checkin.event_name = 'SQL Symphony Concert'
AND facebook_event_checkin.date LIKE '201712%'
GROUP BY person.id, person.name, income.annual_income
HAVING COUNT(*) >= 3
ORDER BY income.annual_income DESC;
```
* La clause JOIN permet de relier plusieurs tableaux en utilisant une clé primaire et une clé étrangère.
 
 Une clé primaire est un identifiant unique dans un tableau (par exemple person.id).


Une clé étrangère est une colonne qui fait référence à cette clé primaire dans un autre tableau (par exemple facebook_event_checkin.person_id).





* La clause GROUP BY regroupe les lignes ayant les mêmes valeurs dans certaines colonnes, souvent avec une fonction comme COUNT() pour obtenir un résultat résumé.


Dans notre fragment de requête :
```sql
GROUP BY person.id, person.name, income.annual_income
```

On regroupe les données par personne, car une même personne peut apparaître plusieurs fois dans facebook_event_checkin (une ligne par participation).

COUNT() permet ensuite de compter combien de fois chaque personne a assisté au SQL Symphony Concert en décembre 2017.

### La commanditaire est : 

| name             | annual_income | concert_visits_dec_2017 |
| ---------------- | ------------- | ----------------------- |
| Miranda Priestly | 310000        | 3                       |

