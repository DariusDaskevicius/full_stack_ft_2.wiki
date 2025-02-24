# Darbas su keliomis SQL lentelėmis

## Įvadas

Dažniausiai duomenų bazėje yra ne viena, o kelios tarpusavyje susijusios lentelės. Norint gauti reikalingus duomenis, reikia jungti lenteles naudojant skirtingus metodus, tokius kaip `JOIN` arba `WHERE` sąlygas.

### Lentelių peržiūra

Norint peržiūrėti, kokios lentelės yra duomenų bazėje, galima naudoti šią SQL komandą:

```sql
%%sql
SELECT name, sql FROM sqlite_master WHERE name NOT LIKE "sqlite%";
```

Pvz., radome tris lenteles: `car`, `company`, `person`.

### Duomenų peržiūra iš atskirų lentelių

```sql
%%sql
SELECT * FROM person LIMIT 8;
```

```sql
%%sql
SELECT * FROM car LIMIT 8;
```

```sql
%%sql
SELECT * FROM company;
```

---

## Lentelių jungimas naudojant `WHERE`

Vienas iš būdų sujungti lenteles yra naudojant `WHERE`, tačiau tai yra senesnis metodas.

```sql
%%sql
SELECT * FROM person, car WHERE person.car_id=car.id;
```

Patikriname, kurie žmonės neturi priskirtų automobilių:

```sql
%%sql
SELECT * FROM person WHERE car_id IS NULL;
```

Sujungiame visas tris lenteles:

```sql
%%sql
SELECT * FROM person, car, company
WHERE person.car_id=car.id AND person.company_id=company.id;
```

Norint gauti tik reikalingus stulpelius, naudojama tokia sintaksė:

```sql
%%sql
SELECT person.first_name, person.last_name, person.email, car.make, car.model, car.plate, company.name
FROM person, car, company
WHERE person.car_id=car.id AND person.company_id=company.id;
```

Jei lentelėse yra tokie patys stulpelių pavadinimai, būtina nurodyti lentelės pavadinimą.

---

## Lentelių jungimas naudojant `JOIN`

`JOIN` komanda leidžia aiškiau ir efektyviau jungti lenteles. Pirmiausia sujungiame `person` ir `car` lenteles:

```sql
%%sql
SELECT first_name, last_name, email, make, model, plate
FROM person
JOIN car ON person.car_id=car.id;
```

Galima rikiuoti pagal gamintoją:

```sql
%%sql
SELECT first_name, last_name, email, make, model, plate
FROM person
JOIN car ON person.car_id=car.id
ORDER BY make;
```

Sujungiame visas tris lenteles ir rikiuojame pagal kompanijos pavadinimą:

```sql
%%sql
SELECT first_name, last_name, email, make, model, plate, name
FROM person
JOIN car ON person.car_id=car.id
JOIN company ON person.company_id=company.id
ORDER BY name;
```

Filtruojame tik „Ford“ automobilius:

```sql
%%sql
SELECT first_name, last_name, email, make, model, plate, name
FROM person
JOIN car ON person.car_id=car.id
JOIN company ON person.company_id=company.id
WHERE make="Ford"
ORDER BY name;
```

---

## Grupavimas ir skaičiavimai

Suskaičiuojame, kiek žmonių dirba kiekvienoje kompanijoje:

```sql
%%sql
SELECT name, COUNT() AS "people"
FROM person
JOIN company ON person.company_id=company.id
GROUP BY name
ORDER BY people DESC;
```

Filtruojame kompanijas, kuriose dirba daugiau nei 3 žmonės:

```sql
%%sql
SELECT name, COUNT() AS "people"
FROM person
JOIN company ON person.company_id=company.id
GROUP BY name
HAVING people > 3;
```

Suskaičiuojame, kiek automobilių priklauso kiekvienai kompanijai:

```sql
%%sql
SELECT name, COUNT(person.car_id)
FROM person
JOIN company ON person.company_id=company.id
GROUP BY name;
```

Filtruojame tik tas kompanijas, kurios turi daugiau nei 2 automobilius:

```sql
%%sql
SELECT name, COUNT() AS "autos"
FROM person
JOIN company ON person.company_id=company.id
JOIN car ON person.car_id=car.id
GROUP BY name
HAVING autos > 2
ORDER BY COUNT() DESC;
```

---

## `JOIN` variantai

### `INNER JOIN`

Standartinis jungimas, kai jungiamos tik atitinkančios eilutės iš abiejų lentelių:

```sql
%%sql
SELECT * FROM person JOIN car ON person.car_id=car.id;
```

### `LEFT JOIN`

Iš kairės (`person`) lentelės pateikiamos visos eilutės, o iš dešinės (`car`) – tik tos, kurios turi atitikmenį:

```sql
%%sql
SELECT first_name, last_name, email, make, model, plate
FROM person
LEFT JOIN car ON person.car_id=car.id
ORDER BY make;
```

Sujungiame `LEFT JOIN` su `INNER JOIN`:

```sql
%%sql
SELECT first_name, last_name, email, make, model, plate, name
FROM person
LEFT JOIN car ON person.car_id=car.id
INNER JOIN company ON person.company_id=company.id
ORDER BY last_name;
```

### `JOIN` vizualizacija



---

## Išvados

- ``** leidžia jungti kelias lenteles ir lengviau analizuoti duomenis nei naudojant **``**.**
- ``** jungia tik tas eilutes, kurios turi atitinkamas reikšmes abiejose lentelėse.**
- ``** išlaiko visas eilutes iš pirmosios (**``**) lentelės, net jei antrojoje (**``**) lentelėje nėra atitikmenų.**
- ``** ir agregavimo funkcijos (**``**, **``**) leidžia analizuoti duomenų pasiskirstymą.**
- **Norint išgauti daugiau informacijos, galima naudoti papildomus filtrus **``**, **``** ir **``**.**

![image](https://github.com/user-attachments/assets/bd37a853-a307-433e-aaa3-4c41cb080787)
