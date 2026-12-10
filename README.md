# Voda v domě

Offline aplikace (PWA) k přepínání zdrojů vody: řad, studna a dešťovka.
Vybereš situaci a aplikace ukáže schéma a očíslované kroky.

## Kam to patří

Celá složka `voda/` jde do repozitáře tak, jak je, například vedle tréninkového deníku:

    Treninkovy-denik/
      voda/
        index.html, sw.js, manifest.webmanifest, icon-*.png

Se zapnutými GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root) bude aplikace na
`https://tomlo79.github.io/Treninkovy-denik/voda/`.

## Do mobilu

- **Android (Chrome):** otevři adresu → menu ⋮ → *Instalovat aplikaci* / *Přidat na plochu*.
- **iPhone (Safari):** Sdílet → *Přidat na plochu*.

Po prvním otevření funguje i bez signálu.

## Tisk

Tlačítko „Vytisknout listy A4“ dole v aplikaci (na počítači) vytiskne tři listy: není dešťovka, není studna, jen řad.

## Úpravy

Po každé změně zvyš v `sw.js` verzi (`voda-v1` → `voda-v2`), ať si telefon stáhne novou verzi.
