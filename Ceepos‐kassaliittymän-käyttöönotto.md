Kassaintegraation avulla sekä myöhästymismaksut että muut Kohassa näkyvät maksut siirretään Kohan virkailijanäkymästä suoraan kassajärjestelmän kautta kassaan.

## Kassojen määrittäminen Ceepos-liitännäiseen

Kaikki käytössä olevat kassat pitää määrittää Ceepos-liitännäiseen. Mene Ylläpito -> Liitännäiset -> Ceepos-kassaintegraatio -> Määrittele

![kuva](https://github.com/user-attachments/assets/3132d6ef-25e2-492d-be14-4d7c905cc2b6)

* Ensin kirjaston tunnus ja kaksoispiste esim. OUPE:
* sen alle kaikki maksutyypit hipsuissa ja niiden vastine Ceepos-kassajärjestelmässä. Muista lisätä näille riveille välilyönti rivin alkuun.

Esim.

```
OUPE:
 "LOST": 1400
 "MANUAL": 1300
 "Muovi": 1200
 "NEW_CARD": 1004
 "ODUE": 1001
 "Oheis": 1202
 "OVERDUE": 1000
 "Pay": 1003
 "RESERVE_EXPIRED": 1002
OUUL:
 "LOST": 1400
 "MANUAL": 1300
 "Muovi": 1200
 "NEW_CARD": 1004
 "ODUE": 1001
 "Oheis": 1202
 "OVERDUE": 1000
 "Pay": 1003
 "RESERVE_EXPIRED": 1002
```

Liitännäinen näyttää maksuja maksettaessa Ceepos-maksunappulan vain niille kirjastoille, jotka on määritetty liitännäiseen.

![kuva](https://github.com/user-attachments/assets/b86ddb84-c8a3-436e-9207-7af8d49c5a3b)

## Maksutyyppi jokaiselle käytettävälle kassalle

![kuva](https://github.com/user-attachments/assets/20cf6e25-2c89-40e9-8b67-8b276aa69bc5)

Määritä jokaiselle kassalle oma maksutyyppi menemällä Ylläpito -> Auktorisoidut arvot -> PAYMENT_TYPE
* Auktorisoiduksi arvoksi CPU:lta saatu kassatunniste
* Kuvaukseen sellainen tieto, että kassan tunnistaa
* Rajaa auktorisoitu arvo vain sille kirjastolle / niille kirjastoille, jossa sitä käytetään.


