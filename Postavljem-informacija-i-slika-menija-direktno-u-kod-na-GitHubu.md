Za ovo treba [malo iskustva](https://help.github.com/articles/fork-a-repo/) sa GitHub-om.

U json fajlu [app/data/restaurants.json](https://github.com/umpirsky/stajesti.rs/blob/master/app/data/restaurants.json) dodati novi zapis u formatu koji je već prisutan:

```json
{
    "name": "Ime restorana",
    "slug": "ime-restorana",
    "logo": "images/restaurant/ime-restorana.jpg",
    "tags": "ključne, reči, za, indeksiranje, u, pretrazi"
}
```

Kreirati novi json fajl `app/data/<ime-restorana>.json` sledeće sadržine:

```json
{
    "name": "Ime restorana",
    "logo": "images/restaurant/ime-restorana.png",
    "phone": "Broj telefona",
    "delivery": true (ukoliko je restoran otvoren za dostavu) ili false ukoliko nije,
    "address": "Adresa",
    "url": "Link do sajta, fejsbuk stranice ili tviter naloga",
    "images": [
        "images/menu/ime-restorana/1.jpg",
        "images/menu/ime-restorana/2.jpg",
        "images/menu/ime-restorana/3.jpg",
        "images/menu/ime-restorana/4.jpg"
    ]
}
```

Sliku logotipa restorana sačuvati na lokaciji `app/images/restaurant/ime-restorana.jpg`
(ona koju ste naveli u [app/data/restaurants.json](https://github.com/umpirsky/stajesti.rs/blob/master/app/data/restaurants.json)).

[Slike menija](/umpirsky/stajesti.rs/wiki/Dimenzije-slika) sačuvati na lokacijama `app/images/menu/ime-restorana/1.jpg`, `app/images/menu/ime-restorana/2.jpg`, `app/images/menu/ime-restorana/3.jpg`...(ona koju ste naveli u `app/data/<ime-restorana>.json`).

Na kraju samo trebe poslati novi [_pull request_](https://help.github.com/articles/using-pull-requests/).