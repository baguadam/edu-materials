# PHP űrlapok, SQLite-adatbázis és munkamenet

Eddig a pontig azzal találkoztunk, hogyan tudja a PHP előállítani az adatokat, illetve kimenetet generálni azokból. A következő lépés, hogyan küldünk a böngészőből adatokat, illetve ezeket hogyan tudjuk a szerveren validálni, aztán perzisztensen elmenteni őket egy adatbázisba. Ezekre az ismeretekre épül a bejelentkezés és a jogosultságok ellenőrzése.

A PHP-szintaxis és a HTML-generálás átismétléséhez lásd a [PHP alapok](../php-basics/README.md) anyagot. A itt végigvitt anyag leginkább az órai kódokat, feladatokat követi, de igyekeztem ezen felül újakat is belevinni.

- [Űrlapok és bemenetfeldolgozás](#űrlapok-és-bemenetfeldolgozás)
- [SQLite és SQL](#sqlite-és-sql)
- [Db osztály](#a-készen-kapott-db-osztály)
- [ToDo App GET-tel és POST-tal](#todo-app-get-tel-és-post-tal)
- [Munkamenet, bejelenetkezés, kijelentkezés, auth](#munkamenet-és-a-fesztiválos-feladat)

## Űrlapok és bemenetfeldolgozás

### Mi kerül a kérésbe?

A böngésző a mező `name` attribútumából veszi a paraméter nevét. Ez nagyon fontos, hiszen enélkül nem kerül bele a kérésbe. Fontos, hogy például általános űrlapok esetén az `id` a `<label for="…">` és a mező összekötésére jó, az elküldésben nem játszik szerepet. Azt, hogy `GET` vagy `POST` formájában küldjük el az űrlapot, a `<form>` `method` attribútumában tudjuk megadni, ami alapértelmezetten `GET` lesz. Én azt gondolom, érdemes ilyenkor is kiírni, átláthatóbb és tisztább, hogy mi is történik.

Az alábbi táblázatban látjátok, hogy nagyjából mikor milyen metódust érdemes használni. Az ökölszabály nagyjából az, hogy ha nincs mellékhatása a szerveren, nem tartalmaz szenzitív információt, akkor `GET`, különben `POST`:

| Cél                           | Metódus | Hol olvassuk PHP-ban?              | Példa                       |
| ----------------------------- | ------- | ---------------------------------- | --------------------------- |
| Keresés, szűrés, részletek    | GET     | `$_GET`                            | `index.php?show=open&q=php` |
| Létrehozás, módosítás, törlés | POST    | `$_POST` hagyományos HTML-űrlapnál | Teendő felvétele            |
| Belépés, kilépés              | POST    | `$_POST` (és `$_SESSION`)          | Belépési űrlap              |

A `$_GET` az URL lekérdezési paramétereit tartalmazza akkor is, ha a kérés POST. Például a `performance.php?id=3` oldalon az azonosító az URL-ből érkezik. Ha az oldalon elküldök egy formot `POST`-tal, bár az oldal újratölt, az URL változatlan marad, így a `$_GET`-ben is megmaradnak (újra kiolvasódnak) a paraméterek. Azt, hogy egyébként milyen metódussal történt a küldés, a `$_SERVER['REQUEST_METHOD']` adja.

> ### 🧠 Gondold végig - 1.
>
> Gondold végig, majd próbáld ki, hogy az alábbi form milyen metódussal és mit küldeni. Hogyan tudnád ezt az értéket kiolvasni, használni a későbbiekben? Hogyan tudnád megmondani, hogy milyen metódust használjon? Mi történik akkor, ha kiegészíted a formot a következővel: `<input hidden name="id" value="gisgutya">`?
>
> ```html
> <form action="index.php">
>   <label for="search">Keresés</label>
>   <input id="search" name="q" />
>   <input hidden name="id" value="gisgutya" />
>   <button type="submit">Keresés</button>
> </form>
> ```

Alapvetően ez történik:

| Mező                        | Mit küld a böngésző?                                                        |
| --------------------------- | --------------------------------------------------------------------------- |
| Szövegmező                  | A szöveget, üres mezőnél üres sztringet.                                    |
| `type="number"`             | Sztringet, például `"42"`. Egész számmá a szerveren alakítjuk.              |
| `select`                    | A választott `option` értékét.                                              |
| Checkbox                    | Bejelölve a `value` értékét, alapból `"on"`. Jelöletlenül hiányzik a kulcs. |
| `name="days[]"`             | A kiválasztott értékek tömbjét.                                             |
| Hidden mező                 | Ugyanúgy név–érték párt küld, mint egy látható mező.                        |
| Névvel ellátott submit gomb | Beküldéskor az aktivált gomb értékét, például `action=delete`.              |

A `disabled` mező és a név nélküli mező kimarad a beküldésből. A szerverhez a böngészőt megkerülve is érkezhet kérés. Egy szövegnek szánt `name` mező akár tömb is lehet, például `?name[]=Anna` esetén.

Bár kevesebb szó eset erről, de dolgozhatunk checkboxokkal is, ilyenkor ezeket egy csoportban akarjuk kezelni, mivel pedig többet is bejelölhetünk közülük, azt szeretnénk, hogy ezek így, csoportokban jelenjenek meg. Ezt űgy tudjuk elérni, hogy tömbként küldjük el a választott értékeket. Például induljunk ki az alábbi formból:

```HTML
<form action="index.php" method="POST">
  <p>Mely napokon érsz rá?</p>

  <label>
    <input type="checkbox" name="days[]" value="hetfo">
    Hétfő
  </label>

  <label>
    <input type="checkbox" name="days[]" value="kedd">
    Kedd
  </label>

  <label>
    <input type="checkbox" name="days[]" value="szerda">
    Szerda
  </label>

  <button type="submit">Küldés</button>
</form>
```

Ami feltűnhet az eddigiekkel szemben, hogy itt a `name` értéke nem csupán `days`, hanem `days[]`. Ezzel jelezzük, hogy őket egy "csoportként" szeretnénk értelmezni. Ilyenkor, ha például bejelölkük a `Hétfő` és `Szerda` checkboxokat, akkor a `POST` kérés törzse a következő lesz: `days[]=hetfo&days[]=szerda`, a `$_POST` tartalma pedig:

```PHP
Array
(
    [days] => Array
        (
            [0] => hetfo
            [1] => szerda
        )
)
```

Ennek feldolgozása PHP-ban a következő lehetne:

```PHP
$days = $_POST['days'] ?? []; // tehát ez egy tömb

foreach ($days as $day) {
    echo htmlspecialchars($day) . "<br>";
}
```

> ### 🧠 Gondold végig - 2.
>
> Gondold végig, majd próbáld ki az alábbiakat:
>
> - Mi történik, ha a `name="days[]"` helyett mindenhol csak `name="days"` szerepel?
> - Mi történik, ha eltávolítjuk a checkboxok `value` attribútumát?
> - Mit kapunk a `$_POST` tömbben, ha egyetlen checkboxot sem jelölünk be?
> - Hogyan tudnád megmondani, hogy hány napot jelölt be a felhasználó?
> - Hogyan tudnád ellenőrizni, hogy a felhasználó bejelölte-e a keddet?

### A feldolgozás sorrendje

1. Készíts alapértékeket a mezőknek és egy üres `$errors` tömböt.
2. Döntsd el, hogy az adott kérés indít-e feldolgozást. Egy POST űrlap első GET megnyitásakor üresen jelenik meg.
3. Olvasd ki a mezőket, ellenőrizd a típusukat és szükség szerint normalizáld őket. A `trim()` például levágja a szélső szóközöket.
4. Ellenőrizd a mezőkre és a műveletre vonatkozó szabályokat. Használj mezőneveket a hibatömb kulcsaiként, így a hibát a mező mellett tudod megjeleníteni.
5. Érvényes kérésnél végezd el a műveletet. Hibánál rendereld újra az űrlapot a megadható korábbi értékekkel.
6. Amikor adat kerül a HTML-be, kódold a megfelelő kimenethez.

A `??` hiányzó vagy `null` értéknél ad alapértéket. Az `isset()` a kulcs meglétét és a nem `null` értéket jelzi. Az `empty('0')` igaz, ezért a szó szerint üres szöveget érdemes `$value === ''` feltétellel vizsgálni.

### Űrlapvalidálás

Attól, hogy egy űrlap HTML-ben helyesen van összerakva, még nem biztos, hogy megfelelő adatokat kapunk a szerveren. Például egy `select` esetén is küldhetünk olyan értéket, amely nem szerepelt a választható opciók között, mivel az alap HTML validációkat meg lehet kerülni viszonylag könnyen. Emiatt fontos, hogy szerveroldalon is validáljuk az adatokat.

Az órán erre azt a mintát használtuk, hogy a feldolgozást a PHP-fájl elején végezzük el, az eredményt pedig a HTML-részben jelenítjük meg. A hibákat egy `$errors` nevű asszociatív tömbben gyűjtjük, ahol viszonylag jó megközelítés, hogy a kulcs annak a mezőnek a neve, ahonnan az error jött, hiszen ilyenkor könnyen tudjuk kötni őket egymáshoz.

Nagyjából a következő lépésekre érdemes bontani egy űrlap feldolgozását:

1. Inicializáljuk a mezőkhöz tartozó változókat és a hibákat tartalmazó tömböt.
2. Megnézzük, hogy történt-e beküldés, és kiolvassuk az adatokat.
3. Mezőnként ellenőrizzük a beérkezett értékeket, és összegyűjtjük a hibákat.
4. Ha nem volt hiba (`count($errors) === 0`), feldolgozzuk az adatokat, például elmentjük őket.
5. A HTML-ben megjelenítjük a hibaüzeneteket, illetve visszaírjuk a mezőkbe a korábban beküldött értékeket.

Az alábbi példákban az órán megismert eszközökkel dolgozunk. Egyelőre azt feltételezzük, hogy a szöveges mezők sztringként, a checkboxcsoportok pedig tömbként érkeznek be.

#### Milyen ellenőrzéseket tudunk elvégezni?

| Mit szeretnénk ellenőrizni?                 | Mivel tudjuk ellenőrizni?                   |
| ------------------------------------------- | ------------------------------------------- |
| Üres-e egy szöveg?                          | `trim($name) === ""`                        |
| Megfelelő hosszúságú-e?                     | `strlen($name) < 3`                         |
| Számot adtak-e meg?                         | `is_numeric($number)`                       |
| Egész számot adtak-e meg?                   | `filter_var($number, FILTER_VALIDATE_INT)`  |
| Megfelelő alakú-e az e-mail-cím?            | `filter_var($email, FILTER_VALIDATE_EMAIL)` |
| Megfelel-e egy adott mintának?              | `preg_match('/^[0-9]{4}$/', $code)`         |
| Szerepel-e az engedélyezett értékek között? | `in_array($country, $countries, true)`      |
| Bejelöltek-e egy checkboxot?                | `isset($_POST["accept"])`                   |

A táblázatban vannak olyan kifejezések, amelyek `true` vagy `false` értéket adnak vissza, másoknál viszont külön meg kell néznünk a visszatérési értéket. Ezekre lentebb látunk példákat.

### Üdvözlés és háttérszín

#### Üres mező és szöveg hossza

A `welcome.php?name=Anna` kérésnél a `$_GET` tömbből olvassuk ki a nevet. Itt két dolgot szeretnénk ellenőrizni: adtak-e meg egyáltalán nevet, illetve megfelelő hosszúságú-e.

A `??` operátor csak akkor adja vissza az alapértelmezett értéket, ha a kulcs hiányzik vagy az értéke `null`. Az üres sztring is érték. A `trim()` segítségével a szöveg két végéről eltávolíthatjuk a szóközöket és az egyéb whitespace karaktereket. Ezzel például a csak csupa szóközökből álló nevet is üresnek tekintjük.

```php
<?php
$name = "";
$errors = [];

if (isset($_GET["name"])) {
    $name = trim($_GET["name"]); // eltávolítjuk a fölös szóközöket
    if ($name === "") {
        $errors["name"] = "Adj meg egy nevet!"; // üres
    } elseif (strlen($name) < 3) {
        $errors["name"] = "A név legalább három karakter legyen!"; // nincs legalább 3 karakter
    }
}
?>
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <title>Üdvözlés</title>
</head>
<body>
    <form method="get">
        <label for="name">Név</label>
        <input id="name" name="name" value="<?= htmlspecialchars($name) ?>">
        <button type="submit">Üdvözlés</button>
    </form>

    <?php if (isset($errors["name"])): ?>
        <p><?= $errors["name"] ?></p>
    <?php elseif (isset($_GET["name"])): ?>
        <p>Szia, <?= htmlspecialchars($name) ?>!</p>
    <?php endif; ?>
</body>
</html>
```

Az `isset($_GET["name"])` segítségével különbséget teszünk az oldal első megnyitása és az üresen elküldött űrlap között. Ha csak az `if ($name === "")` feltételt használnánk a külső feltétel nélkül, már az oldal első betöltésekor megjelenne a hiba, hiszen ekkor még nem küldtünk semmit. A két ellenőrzés között azért használunk `elseif`-et, mert ha a név üres, akkor nem szeretnénk a hosszúság miatt felülírni az üres mezőhöz tartozó hibaüzenetet. Mindig azt érdemes végiggondolni, hogy függetlenek-e a hibák. Ha igen, mehetnek külön `if`-ekbe, ha nem, akkor egymás után kezeljük őket.

Fontos apróság, hogy a `strlen()` valójában bájtokat számol, nem karaktereket. UTF-8 esetén például az `á` két bájt. Az órai mintát követve itt a `strlen()`-t használjuk, így ez a megoldás ékezetes neveknél nem pontos karakterszám-ellenőrzés. A karakterek számolására az `mb_strlen()` használható, ha az `mbstring` bővítmény rendelkezésre áll.

#### Miért használunk `htmlspecialchars()`-t?

Amikor a felhasználó által megadott szöveget HTML-ben jelenítjük meg, nem szeretnénk, hogy a böngésző HTML-kódként értelmezze azt. Ez a mezők visszatöltésére is vonatkozik, hiszen egy idézőjel lezárhatná a `value` attribútumot.

```php
<p>Szia, <?= htmlspecialchars($name) ?>!</p>
<input name="name" value="<?= htmlspecialchars($name) ?>">
```

A `htmlspecialchars()` nem validálja a nevet, csupán csak a biztonságos HTML-kiírásban van a segítségünkre.

### További validálási minták

#### Számok ellenőrzése

Attól, hogy HTML-ben `type="number"` típusú mezőt használunk, a beérkező érték még sztring. Az `is_numeric()` segítségével ellenőrizhetjük, hogy számként értelmezhető-e, a `filter_var()` és a `FILTER_VALIDATE_INT` segítségével pedig azt, hogy érvényes egész szám-e.

```php
is_numeric("2.5"); // true
is_numeric("2a");  // false

filter_var("20", FILTER_VALIDATE_INT);   // 20
filter_var("20.5", FILTER_VALIDATE_INT); // false
filter_var("0", FILTER_VALIDATE_INT);    // 0
```

Tegyük fel, hogy egy jelentkezésnél azt is meg kell adni, hány főre szeretnének foglalni. Legalább egy, legfeljebb tíz főre lehet jelentkezni.

```php
$people = $_POST["people"] ?? "";
$number = filter_var($people, FILTER_VALIDATE_INT);

if ($number === false) {
    $errors["people"] = "Egész számot adj meg!";
} elseif ($number < 1 || $number > 10) {
    $errors["people"] = "1 és 10 fő között lehet jelentkezni!";
}
```

A `=== false` összehasonlítás itt fontos, hiszen a `0` is érvényes egész szám, de egy egyszerű `if (!$number)` feltétel hibás számként kezelné. Hogy az adott feladatban megengedett-e a nulla, az egy külön ellenőrzés.

Hasonló okból szöveges mező ürességének ellenőrzésére is jobb lehet a `=== ""`, mint az `empty()`, hiszen az `empty("0")` eredménye `true`.

#### E-mail-cím ellenőrzése

A `filter_var()` második paraméterével adhatjuk meg, milyen ellenőrzést szeretnénk végezni. E-mail esetén a `FILTER_VALIDATE_EMAIL` használható. Ha az ellenőrzés sikertelen, a függvény `false` értéket ad vissza.

```php
$email = trim($_POST["email"] ?? "");

if (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
    $errors["email"] = "Adj meg egy érvényes e-mail-címet!";
}
```

#### Reguláris kifejezések (`preg_match()`)

Vannak olyan mezők, amelyeknél nem az a kérdés, hogy számot kaptunk-e, hanem az, hogy a szöveg egy meghatározott mintát követ-e. Ilyen például egy négy számjegyből álló kód.

```php
$code = $_POST["code"] ?? "";

if (strlen($code) !== 4 || preg_match('/^[0-9]{4}$/', $code) !== 1) {
    $errors["code"] = "A kód pontosan négy számjegyből álljon!";
}
```

A reguláris kifejezés elemei:

| Jelölés | Jelentés                                                                  |
| ------- | ------------------------------------------------------------------------- |
| `/.../` | A minta határolói.                                                        |
| `^`     | A sztring eleje.                                                          |
| `[0-9]` | Egy számjegy 0 és 9 között.                                               |
| `{4}`   | Az előző elem pontosan négyszer szerepeljen.                              |
| `$`     | A sztring vége (alapértelmezetten a záró sortörés előtt is illeszkedhet). |

A `preg_match()` sikeres találatnál `1`-et, sikertelen találatnál `0`-t, hibánál `false`-t ad vissza. Ezért használjuk a `!== 1` összehasonlítást. A hosszúság ellenőrzésével a záró sortörést is kizárjuk.

A kódot sztringként kezeljük, mert például a `0123` is megfelelő kód, és nem szeretnénk elveszíteni a kezdő nullát. Ha tizenhat számjegyet kér a feladat, a `{4}` helyére `{16}` kerül, a hosszúságot pedig 16-ra módosítjuk.

#### Ellenőrzés megadott értékek alapján (`in_array()`)

Ha egy mezőnél előre meg tudjuk mondani, milyen értékeket fogadunk el, akkor célszerű ezeket egy tömbben tárolni. Például egy országválasztó esetében:

```php
$countries = ["Magyarország", "Ausztria", "Németország"];
$country = $_POST["country"] ?? "";

if (!in_array($country, $countries, true)) {
    $errors["country"] = "Válassz az elérhető országok közül!";
}
```

Az `in_array()` azt ellenőrzi, hogy szerepel-e a keresett érték a tömbben. A harmadik paraméterben megadott `true` esetén a típusokat is figyelembe veszi az összehasonlításkor (a `===`-hez hasonlóan).

Ugyanazt a tömböt használhatjuk az űrlap legenerálásához és a validáláshoz. Így ha új ország kerül a listába, csak egy helyen kell módosítanunk a kódot.

```php
<select name="country">
    <option value="">Válassz országot!</option>
    <?php foreach ($countries as $option): ?>
        <option value="<?= $option ?>" <?= $country === $option ? "selected" : "" ?>>
            <?= $option ?>
        </option>
    <?php endforeach; ?>
</select>
<?= $errors["country"] ?? "" ?>
```

#### Checkboxok validálása

Egyetlen checkboxnál általában az érdekel minket, hogy elküldték-e a mezőt. Az `isset()` eredményét közvetlenül eltárolhatjuk egy logikai változóban.

```php
$accept = isset($_POST["accept"]);

if (!$accept) {
    $errors["accept"] = "Fogadd el a feltételeket!";
}
```

Ez a mező jelenlétét vizsgálja, nem a beküldött értékét. Ha konkrétan a `value="1"` értéket várjuk, ellenőrizhetjük azt is: `($_POST["accept"] ?? "") === "1"`.

A korábbi, hét napjait tartalmazó checkboxos példánál már több kiválasztott értéket kapunk. Itt két dolgot is ellenőrizhetünk: legalább egy napot kiválasztottak-e, illetve minden kiválasztott nap szerepel-e az engedélyezett értékek között.

```php
$allowedDays = ["hetfo", "kedd", "szerda"];
$days = $_POST["days"] ?? [];

if (count($days) === 0) {
    $errors["days"] = "Legalább egy napot válassz ki!";
} else {
    foreach ($days as $day) {
        if (!in_array($day, $allowedDays, true)) {
            $errors["days"] = "Érvénytelen napot választottál!";
        }
    }
}
```

Ha újra megjelenítjük az űrlapot, az `in_array()` segítségével azt is eldönthetjük, melyik checkbox legyen bejelölve.

```php
<?php foreach ($allowedDays as $day): ?>
    <label>
        <input type="checkbox" name="days[]" value="<?= $day ?>"
            <?= in_array($day, $days, true) ? "checked" : "" ?>>
        <?= $day ?>
    </label>
<?php endforeach; ?>
<?= $errors["days"] ?? "" ?>
```

#### A mezők állapotának megőrzése

Hibás beküldés után a teljes HTML-oldalt újra előállítjuk. Ahhoz, hogy ne kelljen minden adatot ismét beírni, a korábban kiolvasott változókat felhasználjuk az űrlap generálásakor.

| Mező típusa                 | Hogyan állítjuk vissza az értékét?                                |
| --------------------------- | ----------------------------------------------------------------- |
| Szövegmező                  | `value="<?= htmlspecialchars($name) ?>"`                          |
| `textarea`                  | `<textarea name="note"><?= htmlspecialchars($note) ?></textarea>` |
| Checkbox                    | `<?= $accept ? "checked" : "" ?>`                                 |
| Radio button                | `<?= $size === "large" ? "checked" : "" ?>`                       |
| `select` egy `option` eleme | `<?= $date === $option ? "selected" : "" ?>`                      |

A `checked` és a `selected` logikai HTML-attribútumok. Itt nem az attribútum értéke számít, hanem az, hogy jelen van-e. A `checked="false"` ezért szintén bejelölt checkboxot eredményez. A ternáris operátorral magát az attribútumot vagy egy üres sztringet írunk ki.

#### Hibaüzenetek megjelenítése

Ha csak az adott mező hibáját szeretnénk megjeleníteni, a tömb megfelelő kulcsát írjuk ki:

```php
<span class="error"><?= $errors["email"] ?? "" ?></span>
```

Ha a mezőt is szeretnénk kiemelni, az `isset()` segítségével feltételesen adhatunk neki CSS-osztályt, ahogyan a fenti példában is tettük. Az összes hiba egy helyen történő megjelenítéséhez pedig egy `foreach` ciklus is elég:

```php
<?php if (count($errors) > 0): ?>
    <ul class="error">
        <?php foreach ($errors as $error): ?>
            <li><?= $error ?></li>
        <?php endforeach; ?>
    </ul>
<?php endif; ?>
```

#### Böngészőoldali és szerveroldali ellenőrzés

A HTML-es `required`, `type="email"`, `maxlength` attribútumok segíthetnek a felhasználónak hamarabb észrevenni a hibákat. Ezek azonban nem helyettesítik a PHP-s ellenőrzéseket. Az összetett példában a `novalidate` attribútummal szándékosan kikapcsolhatjuk a böngésző saját validálását, hogy a hibás adatokat is elküldhessük és kipróbálhassuk a PHP-s hibaüzeneteket. Ha eltávolítjuk, a böngésző is ellenőrizni fogja a mezőket.

A sikerüzenet ebben a példában csak azt jelzi, hogy minden ellenőrzés sikerült. Az adatokat még nem tároljuk el, és az oldal frissítésekor a böngésző akár ismét elküldheti a POST-kérést. A tartós mentéssel a következő, adatbázisos részben foglalkozunk.

> ### 🚨 EXTRA
>
> Ezen felül lásd Krisztián fantasztikus anyagát: [PHP 2 – Arrays, Generating HTML and Forms](https://gkrisz.space/en/web-programming/classes/php-2), azon belül különösen a _Step 6: bad input_ és a _Solutions to the home tasks_ részeket.

## SQLite és SQL

A PHP-változók az adott kérés futása alatt élnek. A félév során megismerkedtünk azzal, hogyan tudjuk az adaokat perzisztálni, ehhez pedig egy fájl alapú adatbázist, az `SQLite`-ot használtuk. Egy fájl több táblát is tartalmazhat. A táblában a sor egy rekord, az oszlop egy tulajdonság, az elsődleges kulcs egyedileg azonosítja a sort.

### CRUD és SQL alapok

A CRUD négy alapműveletet jelent:

- C: create
- R: read
- U: update
- D: delete

A _create_ itt új rekord beszúrása. A tábla szerkezetének létrehozására a `CREATE TABLE` szolgál.

```sql
CREATE TABLE bands (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,
    formation_year INTEGER,
    is_active INTEGER DEFAULT 0
);

INSERT INTO bands (name, formation_year, is_active)
VALUES ('hiperkarma', 2000, 1);

INSERT INTO bands (name, formation_year)
VALUES ('30Y', 2000);

SELECT name, formation_year
FROM bands
WHERE formation_year >= 2000 AND is_active = 1
ORDER BY formation_year DESC, name ASC;

UPDATE bands SET is_active = 1 WHERE name = '30Y';
DELETE FROM bands WHERE name = '30Y';
```

| SQL                                             | Szerepe                                                                                                             |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `SELECT * FROM bands`                           | Minden oszlop lekérése. A `SELECT name, formation_year` csak a megnevezett oszlopokat adja vissza.                  |
| `WHERE formation_year >= 2000 OR NOT is_active` | Az egyik feltétel teljesülése elég. `AND` esetén mindkettőnek teljesülnie kell. Összetett feltételeknél zárójelezz. |
| `WHERE name LIKE '%r%'`                         | Az `r` betű körül tetszőleges hosszúságú szöveg lehet. Az `_` egyetlen karakter helye.                              |
| `ORDER BY formation_year DESC, name ASC`        | Év szerint csökkenően rendez, egyező évnél név szerint növekvően.                                                   |
| `INSERT INTO … VALUES …`                        | Új sort hoz létre. Ha van kihagyott, alapértékkel (`default`) ellátott oszlop, az megkapja az alapértékét.          |
| `UPDATE … SET … WHERE …`                        | A feltételnek megfelelő sorok mezőit módosítja.                                                                     |
| `DELETE FROM … WHERE …`                         | A feltételnek megfelelő sorokat törli.                                                                              |

A `PRIMARY KEY` egyedi azonosítót ad, a `UNIQUE` tiltja az ismétlődést, a `NOT NULL` előírja az érték jelenlétét, a `DEFAULT` alapértéket állít be. A `NOT NULL` mellett is menthető üres sztring. SQLite-ban a `VARCHAR(40)` önmagában nem korlátozza 40 karakterre a szöveget. A hosszellenőrzés alkalmazáskódban és szükség esetén adatbázisoldali `CHECK` feltétellel adható meg.

> **Fontos.** `WHERE` nélkül az `UPDATE` és a `DELETE` az egész táblára vonatkozik. Összetettebb feltételnél előbb nézd meg ugyanazzal a `WHERE`-rel, mely sorokat találja a `SELECT`.

## Db osztály

A gyakorlaton **készen kapjátok a `db.class.php` fájlt**. A feladat a példányosítás, a megfelelő publikus metódus kiválasztása, az SQL és a paraméterek átadása, valamint az eredmény feldolgozása. Az osztály implementációjához nem kell hozzányulnotok, azonban jó, ha értitek, hogy mi történik benne.

```php
<?php
require_once __DIR__ . '/db.class.php'; // beimportálás

use Webprogramming\Db; // névtér használata

$db = new Db('sqlite:' . __DIR__ . '/todos.db'); // példányosítás
```

A `require_once` betölti az osztály fájlját. A `use Webprogramming\Db` után elég a rövid `Db` név, nem kell explicit megadni a névteret is. Az `sqlite:` a PDO-kapcsolat típusát jelöli, utána a fájl útvonala következik. A `__DIR__` a PHP-fájl saját könyvtára. GY13-ban a `public/` alatt lévő oldalról a `__DIR__ . '/../db.class.php'`, illetve a `__DIR__ . '/../festival.sqlite'` útvonalat használd.

| Metódus                           | Mikor használjuk?                                                             | Visszatérési érték                                                  |
| --------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `query($sql, $parameters = [])`   | Adatok lekérdezése, például `SELECT`.                                         | Sorok tömbje. Nulla találatnál üres tömb.                           |
| `execute($sql, $parameters = [])` | `INSERT`, `UPDATE`, `DELETE`, illetve utasítások, például `CREATE TABLE`.     | Logikai eredmény. SQL-hibánál a használt kapcsolat kivételt dobhat. |
| `getLastInsertedId()`             | Közvetlenül egy sikeres beszúrás után, ugyanazon a kapcsolaton.               | Az utoljára beszúrt sor azonosítója egész számként.                 |
| `getConnection()`                 | Ha az órai setuphoz hasonlóan közvetlen PDO-művelet kell, például tranzakció. | A PDO-kapcsolat, a metódus típusa `PDO\|null`.                      |

### Paraméterek és lekérdezési eredmények

```php
$rows = $db->query(
    'SELECT id, title, done FROM todos WHERE priority = :priority ORDER BY id',
    ['priority' => 3]
);

foreach ($rows as $row) {
    echo '<p>' . h($row['title']) . '</p>';
}

// fontos, hogy itt azért indexelünk bele a végén a [0]-val, mert amit alapból visszaad a query, az ***sorok tömbje***
$todo = $db->query(
    'SELECT id, title, done FROM todos WHERE id = :id',
    ["id" => 2]
)[0] ?? null;
// tehát ebben az esetben valami ilyen:
/*
[
    0 => [
        ... a sor
    ]
]
*/
// mivel most csak egy konkrét elemet akarunk, ezért ebből a "tömbök" tömbje struktúrából ezt kicsomagoljuk az indexeléssel a végén, így ez lesz
/*
[
    ... sor
]
*/
```

A név szerinti helyőrzőhöz az órai mintában kettőspont nélküli tömbkulcs tartozik, például `:priority` és `'priority' => 3`. Az SQL-ben a helyőrző idézőjelek nélkül áll. Az osztály `prepare` utasítással adja át az értékeket, így a keresőkifejezésben vagy névben lévő aposztróf az adat része marad, vagyis védve vagyunk az `SQL Injection`-től.

Tehát ahogy azt már fent is említettem, a `query()` akkor is sorok tömbjét adja, ha egyetlen sorra számítunk. A `[0] ?? null` biztonságosan kiolvassa az első sort. Egy sor mezőit oszlopnévvel érjük el, például `$todo['title']`.

### Írás, azonosító és hibakezelés

```php
try {
    $db->execute(
        'INSERT INTO todos (title, done, priority) VALUES (:title, :done, :priority)',
        ['title' => 'PHP gyakorlás', 'done' => 0, 'priority' => 2]
    );
    $newId = $db->getLastInsertedId();
} catch (PDOException $exception) {
    error_log($exception->getMessage());
    $errors['db'] = 'A teendő mentése sikertelen.';
}
```

Az `execute()` sikere azt jelenti, hogy az SQL végrehajtható volt. Egy `WHERE id = :id` feltétel mellett ettől még lehet nulla találat. Például egy másik kérés időközben törölhette a sort (ezt csak érdekességnek írom, órai keretek között ezzel annyira nem kell foglalkoznunk!).

## Munkamenet és a fesztiválos feladat

### Mi az a munkamenet, és mire jó?

Eddig azt láttuk, hogy amikor a böngészőből egy PHP-oldalra érkezik egy kérés, a PHP előállítja a választ, például egy HTML-oldalt. A következő kérésnél viszont a PHP-kód újra lefut, az előző futás során létrehozott változók értékei nem maradnak meg automatikusan. Ez akkor is így van, ha ugyanazt az oldalt töltjük újra.

Gondoljunk bele, hogy ez milyen problémát jelent például a bejelentkezésnél. Az egyik oldalon ellenőrizzük a felhasználó nevét és jelszavát, majd átküldjük egy másik oldalra. Honnan fogja tudni a másik oldal, hogy az előző kérés során sikeresen bejelentkezett? Nem szeretnénk, hogy minden egyes oldal megnyitásakor újra meg kelljen adnia a jelszavát.

Erre tudjuk használni a munkamenetet (session). A PHP lehetőséget ad arra, hogy egy adott munkamenethez tartozó adatokat két kérés között is megőrizzünk. Ezeket a `$_SESSION` nevű szuperglobális tömbön keresztül érjük el, amellyel ugyanúgy tudunk dolgozni, mint a korábban megismert asszociatív tömbökkel.

Például munkamenetben tárolhatjuk, hogy:

- be van-e jelentkezve a felhasználó, és ha igen, melyik felhasználó
- milyen szerepkörrel rendelkezik
- hány alkalommal nyitott meg egy oldalt az adott munkamenetben
- milyen termékeket tett eddig a kosarába

A munkamenet nem az adatbázis helyettesítésére szolgál. A kettőt gyakran együtt használjuk: az adatbázisban tároljuk a felhasználókat és a hozzájuk tartozó tartós adatokat, a munkamenetben pedig azt, hogy az aktuális látogató melyik felhasználóként jelentkezett be.

#### Hogyan indítunk munkamenetet?

Minden olyan PHP-fájlban, amelyben a `$_SESSION` tömbbel szeretnénk dolgozni, először meg kell hívnunk a `session_start()` függvényt. Ez vagy egy új munkamenetet indít, vagy betölti a már meglévőt.

```php
<?php
session_start();

$_SESSION["name"] = "Anna";
```

Ha ezután ugyanabból a böngészőből megnyitunk egy másik PHP-oldalt, amely szintén elindítja a munkamenetet, ott is elérhető lesz az előbb eltárolt érték.

```php
<?php
session_start();

$name = $_SESSION["name"] ?? "Vendég";
?>
<p>Szia, <?= htmlspecialchars($name) ?>!</p>
```

A `session_start()` hívást az oldal elejére, a HTML-generálás és az `echo` utasítások elé tegyük. Ennek az az oka, hogy a PHP-nak a HTTP-válasz fejléceiben is szüksége lehet adatok küldésére. Ugyanezért kerül majd a `header()` is a kimenet elé. Akár a nyitó `<?php` előtti üres sor is okozhat problémát.

#### Honnan tudja a PHP, hogy melyik munkamenetet kell betöltenie?

A böngésző és a szerver között alapértelmezés szerint egy süti (cookie) segítségével történik a munkamenet azonosítása. A PHP-ban ennek a sütinek a neve általában `PHPSESSID`. A süti értéke egy munkamenet-azonosító, nem maga a `$_SESSION` tömb.

Nagyjából így képzeljétek el:

1. A böngésző először megnyit egy oldalt, ahol meghívjuk a `session_start()` függvényt.
2. A PHP létrehoz egy munkamenetet és visszaküldi annak azonosítóját a böngészőnek egy sütiben.
3. A következő kérésnél a böngésző visszaküldi ezt a sütit.
4. A PHP az azonosító alapján betölti a megfelelő munkamenet adatait a `$_SESSION` tömbbe.
5. A kérés végén a PHP elmenti a munkamenet módosított adatait.

Alapbeállítások mellett a PHP a munkamenet adatait fájlokban tárolja a szerveren. A böngészőben csak az azonosító található. Az azonosítóhoz tartozó adatok így nem szerepelnek minden kérés URL-jében vagy az űrlap mezőiben.

| Hol tároljuk az adatot?        | Mi történik a következő kérésnél?                                     |
| ------------------------------ | --------------------------------------------------------------------- |
| Egyszerű PHP-változó (`$name`) | Újra létre kell hoznunk.                                              |
| `$_GET`, `$_POST`              | Az aktuális kérésben kapott adatokat tartalmazzák.                    |
| `$_SESSION`                    | A meglévő munkamenet adatai ismét elérhetők a `session_start()` után. |
| Adatbázis                      | A korábban elmentett adatokat újra le tudjuk kérdezni.                |

### Példa: oldalletöltések számlálása

Elsőként nézzünk egy olyan egyszerű példát, amelyhez még nincs szükségünk adatbázisra. Azt szeretnénk megmondani, hogy az aktuális munkamenetben hányszor futott le a `counter.php` oldal.

Ha csak egy egyszerű változóval dolgoznánk, a következő történne:

```php
<?php
$counter = 0;
$counter = $counter + 1;
?>
<p>Számláló: <?= $counter ?></p>
```

Hiába frissítjük az oldalt, az érték mindig `1` lesz, hiszen minden kérésnél nulláról kezdünk. Ha viszont a számlálót a munkamenetben tároljuk, a következő kérésnél már a korábban elmentett értékhez tudunk hozzáadni egyet.

**`counter.php`**

````php
<?php
session_start();

$counter = $_SESSION["counter"] ?? 0; // ha meg nem volt értéke, akkor nulla, különben az aktuális érték
$counter = $counter + 1; // növeljük 1-gyel
$_SESSION["counter"] = $counter; // beállítjuk az új értéket
?>
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <title>Számláló</title>
</head>
<body>
    <p>Az oldal betöltéseinek száma: <?= $counter ?></p>
    <a href="counter.php">Újratöltés</a>
</body>
</html>

A fenti három sort akár egyetlen sorban is megírhatjuk, ahogy az órán is tettük:

```php
$_SESSION["counter"] = ($_SESSION["counter"] ?? 0) + 1;
````

A zárójel azért kell, mert először az alapértelmezett értéket szeretnénk meghatározni, és utána hozzáadni az `1`-et. A következő táblázatban láthatjátok, hogyan változik a számláló értéke az egymás után érkező kérésekben.

Fontos, hogy ezzel nem az oldal összes látogatóját számoljuk, hanem az adott munkamenethez tartozó kéréseket. Két, azonos sütit használó böngészőlap ugyanazzal a számlálóval dolgozik.

### A munkamenet adatainak módosítása és törlése

A `$_SESSION` egy asszociatív tömb, ezért az egyes értékeit felülírhatjuk, új kulcsokat hozhatunk létre benne, illetve az `unset()` segítségével törölhetünk is belőle.

```php
<?php
session_start();

$_SESSION["name"] = "Anna";
$_SESSION["counter"] = 5;

unset($_SESSION["counter"]);
```

A fenti példában a `name` kulcs megmarad, a `counter` kulcs viszont megszűnik. Ha utána a `$_SESSION["counter"] ?? 0` kifejezést használjuk, akkor ismét `0`-t kapunk.

Az előző számlálós példához készíthetünk egy nullázó gombot. A `counter.php` HTML-részében helyezzük el az alábbi űrlapot:

```html
<form action="reset.php" method="post">
  <button type="submit">Számláló nullázása</button>
</form>
```

**`reset.php`**

```php
<?php
session_start();

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    unset($_SESSION["counter"]);
}

header("Location: counter.php");
exit;
```

A `header("Location: counter.php")` segítségével arra kérjük a böngészőt, hogy nyissa meg újra a számlálós oldalt. Ez egy új kérés lesz. Az `exit` leállítja az aktuális PHP-kód futását, mert az átirányítás önmagában nem fejezi be a szkriptet (EZ FONTOS!).

A számláló a gomb megnyomása után `1`-et fog mutatni, nem `0`-t, hiszen a `counter.php` ismét lefut, és ez már az új számlálás első betöltése. A törlést POST-tal végezzük, hiszen módosítjuk a szerveren tárolt adatot.

| Utasítás                       | Mi történik?                                                                                                                |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| `$_SESSION["counter"] = 0;`    | A kulcs megmarad, az értéke `0` lesz.                                                                                       |
| `unset($_SESSION["counter"]);` | Csak a `counter` kulcs törlődik.                                                                                            |
| `$_SESSION = [];`              | Az aktuális `$_SESSION` tömb minden eleme törlődik.                                                                         |
| `session_destroy();`           | A megnyitott munkamenet szerveren tárolt adatai törlődnek. Az aktuális tömböt és a böngésző sütijét önmagában nem üríti ki. |

A `session_destroy()` előtt meg kell nyitnunk a munkamenetet a `session_start()` segítségével. Teljes kilépésnél ezért az üres tömb értékadását és a munkamenet megszüntetését együtt fogjuk használni.

### Bejelentkezés és kilépés

#### Mit tárolunk az adatbázisban, és mit a munkamenetben?

A fesztiválos feladatban már szükségünk van adatbázisra is, hiszen különböző felhasználók vannak, és hozzájuk fellépések tartoznak.

| Tábla          | Szerepe és mezői                                                         |
| -------------- | ------------------------------------------------------------------------ |
| `users`        | Felhasználók: `id`, `username`, `display_name`, `password_hash`, `role`. |
| `performances` | Fellépések: `id`, `user_id`, `band`, `title`, `description`, `approved`. |

A `performances.user_id` a `users.id` mezőre hivatkozik. Egy felhasználónak több fellépése is lehet, egy adott fellépéshez viszont egy felelős felhasználó tartozik. Ez egy `1–N` kapcsolat (lásd részletesebben az órai readme).

A munkamenetben nem kell a teljes adatbázist, de még a teljes felhasználói rekordot sem eltárolni. A példában a bejelentkezett felhasználó azonosítóját, felhasználónevét, megjelenítendő nevét és szerepkörét mentjük el. A felhasználói azonosítóra azért lesz szükségünk, mert ennek segítségével tudjuk megállapítani, hogy mely fellépések tartoznak az adott felhasználóhoz.

#### Hogyan tároljuk a jelszavakat?

A jelszavakat nem eredeti, olvasható formájukban tároljuk az adatbázisban. Amikor létrehozunk egy felhasználót, a `password_hash()` függvénnyel előállítjuk a jelszó hash-ét, és ezt mentjük a `password_hash` mezőbe.

```php
$password = "titok123";
$hash = password_hash($password, PASSWORD_DEFAULT);
```

A `PASSWORD_DEFAULT` használatával a PHP-ra bízzuk az alapértelmezett jelszóhash-algoritmus kiválasztását. A hash nem titkosított jelszó, amelyet később vissza kell fejtenünk: a jelszó ellenőrzésére szolgál. Egy megfelelő hash-ből közvetlenül nem tudjuk visszaállítani az eredeti jelszót, de egy gyenge jelszó találgatással továbbra is kideríthető lehet.

Érdekesség, hogy ha kétszer meghívjuk a `password_hash()` függvényt ugyanarra a jelszóra, különböző eredményeket kapunk. A függvény véletlenszerű kiegészítő értéket (salt) is használ, amelyet a létrejött hash tartalmaz.

```php
$hash1 = password_hash("titok123", PASSWORD_DEFAULT);
$hash2 = password_hash("titok123", PASSWORD_DEFAULT);

echo $hash1 . "<br>";
echo $hash2 . "<br>";
```

Emiatt nem úgy ellenőrizzük a jelszót, hogy újra hash-eljük, és a két sztringet `===` operátorral összehasonlítjuk. Erre van a `password_verify()` függvény, amelynek az első paramétere a beírt jelszó, a második pedig az adatbázisból kiolvasott hash.

```php
password_verify("titok123", $hash1); // true
password_verify("Titok123", $hash1); // false
```

A visszatérési érték egy logikai érték, így közvetlenül használhatjuk egy `if` feltételeként.

#### A bejelentkezés megvalósítása

Nagyjából a következő lépésekből áll a bejelentkezés:

1. A felhasználó elküldi az űrlapon a felhasználónevét és jelszavát POST-tal.
2. A felhasználónév alapján megkeressük az adatbázisban a hozzá tartozó rekordot.
3. Ha létezik ilyen felhasználó, ellenőrizzük a jelszavát.
4. Ha mindkét ellenőrzés sikerült, a munkamenetbe elmentjük a felhasználó szükséges adatait, majd átirányítjuk a főoldalra.
5. Ha valamelyik ellenőrzés sikertelen, megjelenítünk egy hibaüzenetet.

**`login.php`**

Az alábbi példában azt feltételezzük, hogy a korábban megismert `Db` osztályt már betöltöttük, a `$db` változóban pedig rendelkezésünkre áll az adatbázis-kapcsolat. A meglévő adatbázis-inicializálást a `session_start()` után, a jelölt helyre illesszétek. Az SQL a fesztiválos feladat fent megadott mezőneveit használja.

```php
<?php
session_start();

// Itt töltjük be a Db osztályt, és hozzuk létre a $db példányt.

$username = "";
$error = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $username = $_POST["username"] ?? "";
    $password = $_POST["password"] ?? "";

    $user = $db->query(
        "SELECT * FROM users WHERE username = :username",
        ["username" => $username]
    )[0] ?? null;

    if ($user !== null && password_verify($password, $user["password_hash"])) {
        $_SESSION["user"] = [
            "id" => $user["id"],
            "username" => $user["username"],
            "display_name" => $user["display_name"],
            "role" => $user["role"]
        ];

        header("Location: index.php");
        exit;
    }

    $error = "Hibás felhasználónév vagy jelszó!";
}
?>
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <title>Bejelentkezés</title>
</head>
<body>
    <form method="post">
        <label for="username">Felhasználónév</label>
        <input id="username" name="username"
               value="<?= htmlspecialchars($username) ?>" required>

        <label for="password">Jelszó</label>
        <input type="password" id="password" name="password" required>

        <button type="submit">Bejelentkezés</button>
    </form>

    <?php if ($error !== ""): ?>
        <p><?= $error ?></p>
    <?php endif; ?>
</body>
</html>
```

Az adatbázisos részben már találkoztunk a paraméterezett lekérdezésekkel. Itt is nagyon fontos, hogy a felhasználó által megadott nevet ne fűzzük bele közvetlenül az SQL-sztringbe, hanem paraméterként adjuk át (SQL INJECTION ELKERÜLÉSE). A lekérdezés eredménye egy tömb (ahogy azt ugye már fentebb "tárgyaltam"). A `[0] ?? null` segítségével kivesszük az első rekordot, ha létezik ilyen, egyébként `null` értéket kapunk. Feltételezzük, hogy a felhasználónév egyedi. Az `&&` operátor miatt a `password_verify()` csak akkor fut le, ha a `$user !== null` feltétel igaz. A sikeres bejelentkezés után a `$_SESSION["user"]` maga is egy asszociatív tömb lesz. Így például a `$_SESSION["user"]["id"]` kifejezéssel tudjuk elérni a bejelentkezett felhasználó azonosítóját. Sem a beírt jelszót, sem annak hash-ét nem kell elmentenünk a munkamenetbe (egyébként órán a teljes usert elmentettük, ez így "kényelmes" volt, de látjátok, hogy nem biztos, hogy ez a legjobb megoldás. Pl. megtehetnénk, hogy csak a user id-ját mentjük, ls amikor szükség van rá, ID alapján mindig lekérjük. Biztonságosabb lenne így).

#### Honnan tudjuk egy másik oldalon, hogy be van-e jelentkezve a felhasználó?

A példánkban a sikeres belépés jele, hogy létezik a `user` kulcs a munkamenetben. Ha egy oldalt csak bejelentkezett felhasználó nyithat meg, az oldal elején ellenőrizzük ezt.

**`index.php` – példa egy védett oldalra**

```php
<?php
session_start();

// van-e "user" a $_SESSIONBEN
if (!isset($_SESSION["user"])) {
    header("Location: login.php");
    exit;
}

// ezen a ponton már authenticáltunk, tehát van
$user = $_SESSION["user"];
```

Ha az `isset()` hamis értéket ad vissza, akkor nincs bejelentkezett felhasználó, és a látogatót átküldjük a bejelentkezési oldalra. Az ellenőrzés utáni kódrészhez így csak bejelentkezett felhasználó esetén jutunk el. Az `exit` itt is különösen fontos: a `header()` csupán az átirányítás fejlécét állítja be. Ha utána tovább fut a kód, a szerver akár a védett HTML-t is elküldheti a válaszban. Tehát attól, hogy a böngésző végül egy másik oldalt jelenít meg, még nem biztos, hogy megvédtük az adatainkat.

#### Kilépés

Kilépéskor azt szeretnénk elérni, hogy a következő kérés során már ne legyen bejelentkezett felhasználó a munkamenetben. A fenti `index.php` oldalon található űrlap a `logout.php` fájlra küld egy POST-kérést.

**`logout.php`**

```php
<?php
session_start();

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $_SESSION = [];
    session_destroy();
}

header("Location: login.php");
exit;
```

Ez a fájl nem generál HTML-t. Betöltjük a munkamenetet, kiürítjük a tömböt, majd töröljük a szerveren eltárolt munkamenetadatokat, és végül átirányítjuk a böngészőt a bejelentkezési oldalra. A böngésző sütijét itt nem töröljük külön, de a korábbi bejelentkezéshez tartozó adatokat már nem lehet abból visszaállítani.

Ha csak a bejelentkezett felhasználót szeretnénk elfelejteni, de például a számlálót vagy a kosár tartalmát meg szeretnénk tartani, az `unset()` segítségével is megoldható a kilépés. Ebben az esetben a POST-os ágban a két törlő utasítás helyett ezt az egy sort használnánk:

```php
unset($_SESSION["user"]);
```

A munkamenet többi kulcsa így megmarad. A védett oldalon ugyanúgy nem fog sikerülni az `isset($_SESSION["user"])` ellenőrzés.

> #### 🧠 Gondold végig
>
> - Ha a munkamenetben a `user` és a `counter` kulcs is szerepel, mi történik velük a teljes kilépésnél? Mi történik az `unset()`-es változatban?
> - Próbálj kilépés után közvetlenül megnyitni egy védett oldalt!
> - Mi történik, ha kilépés után a böngésző Vissza gombjával visszamész a korábbi oldalra?

### Jogosultságok ellenőrzése (Authorization)

Két dolgot érdemes különválasztani egymástól. A hitelesítés (`authentication`) során azt állapítjuk meg, hogy ki a felhasználó. A jogosultság ellenőrzése (`authorization`) során pedig azt, hogy ez a felhasználó milyen műveleteket végezhet el.

A fesztiválos feladatban például nem biztos, hogy minden bejelentkezett felhasználó jogosult mások fellépéseit jóváhagyni. Ehhez külön szerepkör ellenőrzés szükséges. A következő példában az adminisztrátori szerepkör értéke `admin`, ahogyan az órai példában is.

**`admin.php` – az oldal elején**

```php
<?php
session_start();

if (!isset($_SESSION["user"])) {
    header("Location: login.php");
    exit;
}

// ezt egyébknét érdemes lehet kiszervezni (ahogy órán is tettük) egy auth.php fájlba, pl egy authorize functionbe
if ($_SESSION["user"]["role"] !== "admin") {
    http_response_code(403);
    echo "Ehhez az oldalhoz nincs jogosultságod!";
    exit;
}

// Innen következhet az adminisztrátori oldal feldolgozása.
```

Két külön ellenőrzést végzünk, ebben a sorrendben. Először azt nézzük meg, hogy van-e bejelentkezett felhasználó. Csak utána olvassuk ki a szerepkörét. A `http_response_code(403)` a HTTP-válasz státuszkódját állítja be: a `403`-as (Forbidden) kód azt jelzi, hogy a szerver nem engedélyezi a hozzáférést. Fontos, hogy itt az adott oldalra érkezünk vissza ezzel a kóddal, nem navigál át! Ilyenkor az `exit` egyébként használható függvényként is, megadva neki valami hibaüzenetet, pl: `exit("Nincs jogosultságod!)`.

A HTML-ben ettől függetlenül megtehetjük, hogy csak az adminisztrátoroknak jelenítjük meg az adott oldalra vezető linket. A már bejelentkezett felhasználóknak szóló `index.php` oldalon például:

```php
<?php if ($user["role"] === "admin"): ?>
    <a href="admin.php">Adminisztráció</a>
<?php endif; ?>
```

A link elrejtése azonban nem jogosultság ellenőrzése! Bárki megpróbálhatja kézzel beírni az `admin.php` címet, vagy közvetlenül kérést küldeni egy feldolgozó fájlnak. Ezért minden védett oldalon, és minden védett művelet előtt a szerveren is el kell végezni a megfelelő ellenőrzéseket. Nyilván ezen a ponton már látjátok, hogy ez egészen hasonló ahhoz, mint amikor az űrlapot validáltuk: nem elég csak a HTML-t validálni, meg lehet kerülni!

Ugyanez igaz a fellépések módosítására is: önmagában az, hogy valaki bejelentkezett, még nem jelenti azt, hogy bármelyik fellépést módosíthatja. A fellépéshez tartozó `user_id` és a bejelentkezett felhasználó munkamenetben tárolt `id` értéke alapján tudjuk ellenőrizni a tulajdonost. Az adatbázisból lekérdezett rekordot használjuk az ellenőrzéshez, nem egy űrlapból beküldött tulajdonos-azonosítót.

### Gyakori munkamenetkezelési hibák

| Jelenség                                              | Lehetséges ok                                                                                                       |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Nem érhető el a `$_SESSION` tömb.                     | Az adott oldalon hiányzik a `session_start()`.                                                                      |
| A számláló nem növekszik.                             | Az új értéket nem írtuk vissza a munkamenetbe.                                                                      |
| `Headers already sent` jellegű hibaüzenet.            | A `session_start()` vagy a `header()` előtt már történt kimenetgenerálás.                                           |
| Helyes jelszóval sem lehet belépni.                   | A jelszót közvetlenül a hash-hez hasonlítjuk a `password_verify()` helyett/nélkül.                                  |
| Belépés után visszakerülünk a bejelentkezési oldalra. | Nem mentettük el a felhasználót a munkamenetbe, vagy nem töltöttük be a védett oldalon.                             |
| A kilépés után is bejelentkezve maradunk.             | Nem töröltük a bejelentkezést jelző `user` kulcsot, vagy egy korábban megjelenített oldalt nézünk frissítés nélkül. |
| A nem admin felhasználó elér egy védett műveletet.    | Csak a linket rejtettük el, vagy hiányzik a szerveroldali ellenőrzés, esetleg az `exit`.                            |

> #### 🧠 Gondold végig
>
> - Miért nem a `$_GET` vagy a `$_POST` tömbben tároljuk, hogy ki van bejelentkezve?
> - Miért nem kell a jelszót eltárolnunk a munkamenetben?
> - Miért nem hasonlítjuk össze az újonnan előállított jelszóhash-t az adatbázisban tárolttal?
> - Miért van szükség az `exit` utasításra az átirányítás és a jogosultsági hiba után?

Fontos, hogy az amit gyakorloton csináltunk bejelentkezés, authentication, authorization néven, csak alapok, példák, hogy nagyjából lássák, hogy ilyet is lehet. Ezek nem éles alkalmazások teljes megoldásai, és nem is teljesen biztonságosak. Arra mindenképp jók, hogy natív képet kapjatok arról, mi történik, erre tudjatok építeni, amikor megismerkedtek különböző library-kkel, keretrendszerekkel.

> ### 🚨 EXTRA
>
> Ezen felül lásd itt is Krisztián fantasztikus anyagát: [PHP 4 – Sessions and Login](https://gkrisz.space/en/web-programming/classes/php-4)
