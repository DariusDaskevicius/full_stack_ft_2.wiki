# Duomenų bazės projektavimas, constraints

## Duomenų bazės lygmens komandos

Iki šiol daugiausiai dirbome su eilučių lygmens SQL komandomis.
Tačiau turime ir duomenų bazės lygmens komandas, keičiančias duomenų bazės struktūrą.
* **CREATE TABLE** - sukurti naują lentelę duomenų bazėje
* **DROP TABLE** - ištrinti lentelę iš duomenų bazės(ne tik eilutes, bet visą lentelę kaip db vienetą)
* **ALTER TABLE** - pakeisti lentelės struktūrą
* **DROP COLUMN** - jungiasi su ALTER TABLE - ištrinti stulpelį iš lentelės
* **RENAME COLUMN** - jungiasi su ALTER TABLE - pakeisti stulpelio pavadinimą
* **ADD COLUMN** - jungiasi su ALTER TABLE - pridėti naują stulpelį

### Lentelės sukūrimas

Sukuriame lentelę `coder`.

```sql
CREATE TABLE coder(
    f_name TEXT,
    l_name TEXT,
    email TEXT,
    age INTEGER,
    xp_years INTEGER
);
```

Padarome keletą `SELECT`, bei `INSERT`, kad įsitikintume, jog lentelė veikia.

```sql
SELECT * FROM coder;

INSERT INTO coder VALUES("Adomas", "Adamonis", "adas@gmail.com", 20, 2);
SELECT * FROM coder;
```

## CONSTRAINTS

CONSTRAINTS yra apribojimai ir taisyklės lentelės stulpeliams, surašomi lentelės kūrimo sakinyje, kuris pradedamas `CREATE TABLE` komandomis. Galimi CONSTRAINTS:

* **PRIMARY KEY** - unikalus raktas, naudojamas eilutei lentelėje identifikuoti.
* **NOT NULL** - stulpelyje negali būti `NULL` reikšmių.
* **UNIQUE** - visos reikšmės stulpelyje turi būti unikalios.
* **CHECK** - leidžia nustatyti sąlygą, kurią kiekviena eilutė turi atitikti.
* **FOREIGN KEY** - užtikrina, kad reikšmė stulpelyje egzistuoja susietoje lentelėje kaip pirminis raktas.
* **DEFAULT** - nustato numatytąją reikšmę, jei ji nepateikta.

### Lentelė su `constraints`

Panaikinkime lentelę `coder` ir sukurkime ją iš naujo su apribojimais:

```sql
DROP TABLE IF EXISTS coder;

CREATE TABLE coder(
    id INTEGER PRIMARY KEY UNIQUE,
    f_name TEXT NOT NULL,
    l_name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    age INTEGER CHECK (age > 17),
    xp_years INTEGER
);
```

### Testuojame `constraints` veikimą

```sql
INSERT INTO coder VALUES(1, "Adomas", "Adamonis", "adas@gmail.com", 20, 2);
SELECT * FROM coder;
```

```sql
INSERT INTO coder(id, f_name) VALUES(2, "Antras");
-- ERROR: NOT NULL constraint failed: coder.l_name
```

```sql
INSERT INTO coder(id, f_name, l_name, email) VALUES(3, "Trečias", "Trečiasis", "antras@gmail.com");
-- ERROR: UNIQUE constraint failed: coder.email
```

```sql
INSERT INTO coder(id, f_name, l_name, email, age) VALUES(4, "Ketvirtas", "Ketvirtasis", "ketvirtas@gmail.com", 16);
-- ERROR: CHECK constraint failed: age > 17
```

## Lentelės struktūros keitimas - ALTER TABLE

### Ištrinam stulpelį `xp_years`

```sql
ALTER TABLE coder DROP COLUMN xp_years;
SELECT * FROM coder;
```

### Pervadinam stulpelį `age` į `years`

```sql
ALTER TABLE coder RENAME COLUMN age TO years;
SELECT * FROM coder;
```

### Pridedam naują stulpelį `position`

```sql
ALTER TABLE coder ADD COLUMN position;
SELECT * FROM coder;
```

### Tikriname pakeitimus

```sql
PRAGMA table_info(coder);
SELECT * FROM coder;
```

Tokiu būdu galime keisti lentelių struktūrą ir valdyti jose esančius duomenis.

