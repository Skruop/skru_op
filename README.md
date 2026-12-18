# Teknisk dokumentation – Eksamens case for Skru-Op

## Om projektet

Dette projekt er lavet som en del af 2. semester eksamen
Vi har lavet et dynamisk website med HTML, CSS og JavaScript, hvor indholdet bliver hentet fra et Rest API.

Sitet består af flere sider, hvor brugeren kan:

- se en liste med indhold
- klikke sig videre til en detaljeside
- udfylde en formular
- afspille musik

## Links

- GitHub repository: https://github.com/Skruop/skru_op.git
- Netlify: https://skruop.netlify.app/
- Figma: https://www.figma.com/design/SWwmEQKQ3joKQ8JHl81AR1/Udvikling?node-id=362-102&t=qlLCLLxw6CKo8yZj-1
- Projektstyring: https://www.figma.com/design/SWwmEQKQ3joKQ8JHl81AR1/Udvikling?node-id=362-102

---

## Projektstruktur

Projektet er opdelt i Astro filer

```
skru_op/
├── .astro
├── .vscode
├── node_modules
├── public/
│   ├── images/
│   │   ├── banner_index.webp
│   │   ├── banner.webp
│   │   ├── blue_blop.svg
│   │   ├── eventsingle.webp
│   │   ├── green_cyan_blob.svg
│   │   ├── green_yellow_beige_blob.svg
│   │   ├── green_yellow_blob.svg
│   │   ├── jellybean_blobsvg.svg
│   │   ├── jeppe.webp
│   │   ├── om-os-billed-1.webp
│   │   ├── pink_yellow_blob.svg
│   │   ├── playlist_cover.webp
│   │   ├── red_blob.svg
│   │   ├── sofie.webp
│   │   ├── star.svg
│   │   ├── still7done.webp
│   │   ├── stine.webp
│   │   └── test2.webp
│   ├── img/
│   │   ├── arrow.svg
│   │   ├── arrowblack.svg
│   │   ├── arrowright.svg
│   │   ├── backarrowblack.svg
│   │   ├── blob_logo.svg
│   │   ├── blueeventblob.svg
│   │   ├── buhu.svg
│   │   ├── greeneventblob.svg
│   │   ├── gunst.svg
│   │   ├── ig.svg
│   │   ├── ionos.svg
│   │   ├── logo.svg
│   │   ├── mail.svg
│   │   ├── redeventblob.svg
│   │   ├── synagi.svg
│   │   ├── tiktok.svg
│   │   ├── tuborg.svg
│   │   └── ungo.svg
│   ├── video/
│   │   ├── concertvid.webm
│   │   └── greenloop.mp4
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Arkiv.astro
│   │   ├── Artistcard.astro
│   │   ├── Backbtn.astro
│   │   ├── Buttton.astro
│   │   ├── Footer.astro
│   │   └── Header.astro
│   ├── layouts/
│   │   └── PageLayout.astro
│   ├── pages/
│   │   ├── artists/
│   │   │   └── [artistsingle].astro
│   │   ├── eventarkiv/
│   │   │   └── [arkivevent].astro
│   │   ├── arkiv.astro
│   │   ├── eventsingle.astro
│   │   ├── index.astro
│   │   ├── kontakt.astro
│   │   ├── omos.astro
│   │   └── opencall.astro
│   └── styles/
│       └── style.css
└── readme.md
```

### Filbeskrivelser

- **index.astro** – forsiden
- **[artistsingle].astro** – viser dynamisk side for hver artist på forsiden
- **events.astro** – viser en liste over events
- **eventsingle.astro** – viser detaljer om event
- **arkiv.astro** – viser en liste over gamle events
- **[arkivevent].astro** – viser dynamisk side for hvert gammel event
- **kontakt.astro** – viser kontakt information
- **omos.astro** – viser information om skru-op (kunden)
- **opencall.astro** – side med form
- **style.css** – styrer designet

---

## Hvordan koden fungerer

Kodet med astro, der er derfor brugt layouts og components. Derudover har vi også et API på SUPABASE som vi henter data fra

**Flow:**

1. Astro bygger site på serveren ved launch
2. Astro tilføjer js på brugerens side når et specifikt component kommer i brug

## Navngivning

Vi har navngivet vores filer, components, layouts så de så tydeligt som muligt er selvforklarende.

## Kommentarer i koden

Vi har kommenteret de steder i koden hvor der er brug for forklaring så alle har kunne følge med

**Eksempel:**

```css
.artist_image {
  margin: auto;
  margin-block: 8% 7%;
  width: 85%;
  /* Her er hjemmesiden brugt til borderen om billedet
     https://codyhouse.co/nuggets/css-gradient-borders 
     den laver to gradients, den ene oven på den anden så den fungerer som en mask*/
  background:
    linear-gradient(white, white) padding-box,
    linear-gradient(to bottom, #fffee9, #fffdb9, #6ed8a3) border-box;
  border-radius: 40px 100px;
  border: 8px solid transparent;
}
```

Vi har prøvet ikke at skrive kommentarer til selvfolkarende og meget åbenløs kode

---

## Data og JSON-struktur

Vi henter data fra et API på SUPABASE

### Felter vi bruger

- **id** – bruges til at sende brugeren videre til detaljesiden
- **name** – kunstner navn
- **image** – image link
- **about** – information om musikkeren
- **genre** – musikkerens genre
- **spotify** – link til spotify
- **instagram** – link til instagram
- **shorttext** – kort tekst om kunstneren
- **date** – dato for event
- **year** – år for event
- **lineup** – musiker lineup for event
- **slug** – bruges til at sende brugeren videre til detaljesiden

---

## Formular og validering

Vi har lavet en formular, hvor brugeren kan indtaste oplysninger.

**HTML-validering:**

på grund af tidsmangel har vi ikke prioriteret at få formularen til at kunne sende information et sted hen

---

## Git og branches

Vi har brugt GitHub til at samarbejde på projektet.

Vi har arbejdet med branches, så vores arbejde ikke forstyrrer hinanden og vi nemt kan gå tilbage til tidligere versioner hvis der sker en fejl

Vi navngav branches efter hvad der blev arbejdet på så vi kunne holde overblikket

### Eksempler på branches

- `index`
- `arkiv-single`
- `navret`
- `undersideopstart`

### Workflow

1. Lave en branch med feature-navn eller underside-navn
2. Kode en feature eller hel underside
3. Committe ændringer
4. Pushe til GitHub
5. Merge til main når det virkede

---

## Bæredygtighed

Vi har tænkt bæredygtighed ind i projektet ved at have data på et API samt sørge for at vores statiske assets er i filformater som webp eller svg

**Tiltag:**

- Components
- Optimerede billeder

---

## Udfordringer undervejs

En af vores udfordringer var at få vores SUPABASE API til at virke med astro

**Løsninger:**

- Console.logge data undervejs
- Kigge og tale om problemet i fællesskab
- Kigge på hvad astro sagde var galt på live serveren

---

## Mulige forbedringer

Hvis vi skulle arbejde videre med projektet, kunne vi forbedre det ved at tilføje:

- Billetsalg
- Optimeret video elementer som bliver hostet et andet sted
- Fungerende form hvor kunstnere kan skrive sig op til at spille til events

---

## Gruppemedlemmer

- Caroline K. Sparkov Haynes
- Erik Fjord Lyngstadaas
- Freya Borch-Carnevale
- Laurits-Emil Larsen
