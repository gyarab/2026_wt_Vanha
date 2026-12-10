# Pexeso Daniel Vaňha

## 1. Herní logika

- **Na začátku:** na ploše je 16 karet lícem dolů, zamíchaných v náhodném pořadí. Počet tahů je 0 a nalezené dvojice jsou 0/8.
- **Co dělá hráč:** klikne na kartu a ta se otočí. Pak klikne na druhou kartu. Tím je hotový jeden tah.
- **Po otočení dvou karet:**
  - Pokud jsou obě stejné, zůstanou otočené a počet nalezených dvojic se zvýší o 1.
  - Pokud se liší, zůstanou chvíli vidět a pak se otočí zpět. Během té chvíle nejde klikat na další karty.
- **Konec hry:** hra končí, když jsou nalezeny všechny dvojice. Na stránce se zobrazí zpráva konec hry, vyhrál jsi.
- **Nová hra:** tlačítko vynuluje tahy i dvojice, skryje zprávu o konci a karty znovu zamíchá.

## 2. Uživatelské rozhraní

Stránka má tyto sekce:

1. **Navbar** – název hry a odkazy.
2. **Hero** – nadpis, krátký popis a tlačítko „Hrát“.
3. **Hra** – stav hry, tlačítko Nová hra, zpráva o konci a mřížka karet.
4. **Pravidla / jak hrát** – číslovaný seznam pravidel.
5. **Patička** Autor

**Co se mění na mobilu:**
- Navbar je na mobilu hamburger a menu se otevře v drawer panelu. Od MD je menu v řadě.
- Pexeso má na mobilu 4 sloupce (4 × 4 karty), od MD 6 sloupců.
- Stránka má modré pozadí a nemá vodorovný posuvník na 375, 768 ani 1280 px.

## 3. Wireframy

![Wireframe desktop](wireframe-desktop.jpg)
![Wireframe mobil](wireframe-mobil.jpg)

## 4. Assets

Obrázky zvířat

## Zdroje

- Zadání a šablona: https://github.com/gyarab/2026_wt_chalupnicek/tree/main/hra
- Bootstrap 6: https://getbootstrap.com/docs/6.0/
- Postup pro pexeso: `boxes/domaci_ukol.md` a `boxes/cheatsheet.md`