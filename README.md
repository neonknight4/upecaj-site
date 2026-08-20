# upecaj-site

Statične stranice aplikacije **Upecaj!** — landing + politika privatnosti.
Hostuje ih GitHub Pages (besplatno), deploy je automatski na svaki push na `main`.

**Jednokratno uključivanje (već urađeno ili uradi ovako):**
Settings → Pages → Build and deployment → Source: **Deploy from a branch** →
Branch: `main`, folder `/ (root)` → Save. Posle toga svaki push sam objavljuje.

- Landing: https://neonknight4.github.io/upecaj-site/
- Politika privatnosti: https://neonknight4.github.io/upecaj-site/privacy.html
  (ovaj URL ide u Play Console → App content → Privacy policy)

## Kad app izađe na Play

U `index.html` zameni blok označen sa `<!-- CTA -->`: umesto „Uskoro na Google Play"
stavi link na `https://play.google.com/store/apps/details?id=rs.upecaj.app`.

## Screenshot-ovi

Ubaci 4–6 slika u `img/` i dodaj ih u `index.html` u sekciju „Screenshot-ovi".
Preporuka: iste slike koje ideš na Play listing.

## Ako kupiš domen (npr. upecaj.rs)

1. Settings → Pages → Custom domain → `upecaj.rs`
2. Kod registrara u DNS-u: `A` na 185.199.108.153, 185.199.109.153,
   185.199.110.153, 185.199.111.153 i `CNAME www` → `neonknight4.github.io`
3. Označi **Enforce HTTPS**

Stari `github.io` link nastavlja da radi.
