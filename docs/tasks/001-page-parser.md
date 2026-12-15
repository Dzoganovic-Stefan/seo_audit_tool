# 001: PageParser, iz HTML-a u činjenice o stranici

**Dodijeljeno:** Stefan · **Grana:** `feat/page-parser` · **Preduslov:** PR sa kosturom je spojen u `main`

## Zašto

Sve ostalo u alatu (provjere, ocjena, izvještaj) radi nad *činjenicama o stranici*. `PageParser` je jedino mjesto gdje se sirov HTML pretvara u činjenice. Zato ne smije da dira mrežu: prima tekst, vraća podatke, pa se cijeli testira bez interneta.

Paralelno ja pišem modul koji skida stranicu sa mreže. Dogovoreni ugovor ispod je ono na šta se oba dijela oslanjaju, zato se ne mijenja bez dogovora.

## Ugovor

Fajl: `seoaudit/parser.py`

```python
class PageParser:
    def __init__(self, html: str, url: str) -> None: ...
    def title(self) -> str | None: ...
    def meta_description(self) -> str | None: ...
    def h1_list(self) -> list[str]: ...
    def images_without_alt(self) -> list[str]: ...
    def to_dict(self) -> dict: ...
```

Pomoćne (privatne) metode su tvoj dizajn, ali dvije moraju postojati: `_clean(text)` i `_meta_content(name)`.

`to_dict()` vraća tačno ove ključeve i mora biti serijalizovan u JSON bez greške:

```
{
  "url": str,
  "title": str | None,
  "meta_description": str | None,
  "h1": list[str],
  "images_without_alt": list[str],
}
```

## Pravila ponašanja

| Metoda | Pravilo |
|---|---|
| `__init__` | Parsira HTML **jednom**; sve ostale metode koriste isti parsirani dokument. |
| `_clean(text)` | Više razmaka i novih redova svodi na jedan razmak, uklanja razmake sa krajeva. Za prazan rezultat vraća `None`. |
| `_meta_content(name)` | Vraća `content` meta oznake sa datim imenom (ime se poredi bez obzira na velika/mala slova), ili `None`. |
| `title()` | Tekst `<title>` iz `<head>`, očišćen. `None` ako oznake nema ili je prazna. |
| `meta_description()` | Mora biti izgrađena na `_meta_content`. |
| `h1_list()` | Tekstovi svih `<h1>` po redoslijedu u dokumentu. Prazni se preskaču. Nema ih: prazna lista. |
| `images_without_alt()` | `src` svake `<img>` koja **nema atribut `alt`**. Prazan `alt=""` je ispravan (dekorativna slika) i ne računa se kao greška. Slike bez `src` se ignorišu. |

## Kriterijumi prihvatanja

- [ ] Testovi su napisani **prije** koda: u historiji commitova test commit prethodi implementaciji.
- [ ] `pytest` je zelen lokalno, a CI zelen na PR-u.
- [ ] Svaka javna metoda ima najmanje 3 testa: normalan slučaj, element nedostaje, rubni slučaj (prazno, samo razmaci, više njih).
- [ ] Testovi rade nad kratkim HTML stringovima. Nema `requests` i nema interneta.
- [ ] Svaka javna metoda ima docstring **unutar** metode (jedna rečenica).
- [ ] Najmanje 5 commitova, poruke u imperativu.
- [ ] Bonus test: stranica bez `<title>` u `<head>`, ali sa SVG-om koji u tijelu ima svoj `<title>`. `title()` mora vratiti `None`.

## Van opsega

Skidanje stranice, crawl, linkovi, ispis JSON-a u `main.py`, ocjena. Ništa od toga ne dodaj "usput".

## Hint nivo 1 (smjer)

- U BeautifulSoup-u razlikuj `find` (prvi element) i `find_all` (svi), i pogledaj šta radi `.get_text()`.
- `tag.get("alt")` vraća `None` kad atributa nema, a `""` kad je prazan. To su dvije različite stvari i test treba da ih razlikuje.
- Za SVG zamku: traži `<title>` samo unutar `<head>`.

Za nivo 2 (pseudokod) ili nivo 3 (kod) javi se sa brojem nivoa.

## Predaja

1. `git switch main && git pull`, pa `git switch -c feat/page-parser`
2. Radiš u malim commitovima: test, implementacija, test, implementacija.
3. `git push -u origin feat/page-parser`, i javi mi ime grane. Ja je povučem i napravim code review.
4. Otvoriš Pull Request prema `main`. CI mora biti zelen.
