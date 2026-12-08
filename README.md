# Web digi-deti.pedf.cuni.cz – placeholder na GitHub Pages

Struktura repozitáře:

```
site/index.html                  ← stránka (vše ve složce site/ se publikuje)
site/CNAME                       ← vlastní doména digi-deti.pedf.cuni.cz
.github/workflows/deploy.yml     ← při každém pushi do main publikuje site/ na GitHub Pages
```

## Jak to funguje
1. Push do větve `main` spustí workflow, které nahraje složku `site/` na GitHub Pages.
2. Stránka běží na `https://silv3rhare.github.io/digi-deti/` a po nastavení DNS na `https://digi-deti.pedf.cuni.cz/`.

## Co musí udělat fakulta (DNS)
Ve formuláři UK do pole „IP / URL adresa, na kterou má doména vést“ uvést:

```
silv3rhare.github.io
```

a do popisu připsat: *Prosíme o CNAME záznam digi-deti.pedf.cuni.cz → silv3rhare.github.io (web hostovaný na GitHub Pages).*

## Po nastavení DNS
- V repozitáři **Settings → Pages** se u Custom domain objeví zelená kontrola DNS.
- Pak zaškrtnout **Enforce HTTPS** (certifikát vystaví GitHub sám, může to trvat až hodinu).

## Úpravy stránky
Uprav `site/index.html`, commitni a pushni do `main`. Za minutu je změna online.
Nadpis nahoře je u komentáře `ZMĚŇ`. Řádek `<meta name="robots" content="noindex">` smaž, až bude hotový skutečný web.
