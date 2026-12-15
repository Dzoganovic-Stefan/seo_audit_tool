# seo_audit_tool

Python alat za SEO audit sajtova: skine stranice sajta, provjeri uobičajene SEO probleme i napiše izvještaj koji razumije i vlasnik firme koji nije tehnički potkovan.

**Status:** u izradi. Postavljen je kostur projekta; prva funkcionalnost (parser stranice) je zadatak [001](docs/tasks/001-page-parser.md).

## Pokretanje

Potreban je Python 3.11 ili noviji.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux/macOS
pip install -r requirements-dev.txt
pytest
```

Zeleni testovi znače da je okruženje ispravno podešeno.

## Struktura

```
seoaudit/               kod alata (paket)
tests/                  testovi, jedan fajl po modulu
docs/tasks/             zadaci: zašto, ugovor, kriterijumi prihvatanja
requirements.txt        zavisnosti potrebne za pokretanje
requirements-dev.txt    isto + alati za razvoj (pytest)
```

## Način rada

- `main` je uvijek zelen: CI pokreće testove na Pythonu 3.11, 3.12 i 3.13.
- Svaka promjena ide na posebnu granu i u `main` ulazi kroz Pull Request.
- Jedan commit je jedna logična promjena; poruka je u imperativu ("Add title extraction").
- Test se piše prije koda koji ga zadovoljava.
