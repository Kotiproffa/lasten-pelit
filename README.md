# Lasten pelit

Yksinkertaisia selainpelejä lapsille. Toimii tietokoneella (nuolinäppäimet) ja tabletilla (kosketusnapit ja pyyhkäisy).

## ▶ Pelaa heti

**https://kotiproffa.github.io/lasten-pelit/**

| Peli | Suora linkki |
|---|---|
| Matopeli | https://kotiproffa.github.io/lasten-pelit/matopeli/ |
| Lumityöt | https://kotiproffa.github.io/lasten-pelit/lumityot/ |

Pelit ovat tavallisia HTML-tiedostoja, joten niitä pelataan selaimella. Mitään ei tarvitse asentaa.

---

## Linux (esim. Linux Mint)

### Netistä
Avaa Firefoxissa https://kotiproffa.github.io/lasten-pelit/

### Ilman nettiä (paikallinen kopio)
```bash
sudo apt install git
sudo git clone https://github.com/Kotiproffa/lasten-pelit /opt/pelit
```
Päivitys uusimpaan versioon:
```bash
sudo git -C /opt/pelit pull
```
Ilman nettiyhteyttä peleissä näkyy koneen oma fontti, muuten kaikki toimii samoin.

### Kuvake valikkoon
Luo tiedosto:
```bash
sudo nano /usr/share/applications/lasten-pelit.desktop
```
Sisällöksi:
```ini
[Desktop Entry]
Name=Lasten pelit
Exec=firefox --kiosk https://kotiproffa.github.io/lasten-pelit/
Icon=applications-games
Type=Application
Categories=Game;
```
Paikallista kopiota käytettäessä `Exec`-rivi on:
```ini
Exec=firefox --kiosk /opt/pelit/index.html
```
Kuvake löytyy valikosta kohdasta **Pelit**. Hiiren oikealla napilla voi valita *Lisää työpöydälle*.

`--kiosk` avaa pelin koko näytölle ilman osoiteriviä. Pois pääsee näppäimillä **Alt+F4**.

---

## Windows

### Netistä
Avaa Edgessä tai Chromessa https://kotiproffa.github.io/lasten-pelit/

### Ilman nettiä (paikallinen kopio)
1. Avaa https://github.com/Kotiproffa/lasten-pelit
2. Paina vihreää **Code**-nappia ja valitse **Download ZIP**.
3. Pura ZIP esimerkiksi kansioon `C:\Pelit\lasten-pelit`.
4. Tuplaklikkaa tiedostoa `index.html`. Se aukeaa selaimessa.

Gitin kanssa (jos asennettu):
```powershell
git clone https://github.com/Kotiproffa/lasten-pelit C:\Pelit\lasten-pelit
git -C C:\Pelit\lasten-pelit pull   # päivitys
```

### Pikakuvake työpöydälle (koko näyttö)
1. Napsauta työpöytää hiiren oikealla ja valitse **Uusi → Pikakuvake**.
2. Kohteeksi:
   ```
   "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --kiosk https://kotiproffa.github.io/lasten-pelit/ --edge-kiosk-type=fullscreen --no-first-run
   ```
3. Nimeksi **Lasten pelit**.

Pois pääsee näppäimillä **Alt+F4**.

---

## iPad / iPhone

1. Avaa Safarissa https://kotiproffa.github.io/lasten-pelit/
2. Valitse **Jaa → Lisää Koti-valikkoon**.

Kotinäytölle tulee kuvake, ja pelit aukeavat koko näytölle kuin sovellus.
Vinkki: **Ohjattu käyttö** (Asetukset → Käyttöapu) lukitsee iPadin peliin.

---

## Rakenne

```
lasten-pelit/
  index.html        etusivu, josta pelin voi valita
  matopeli/
    index.html      peli
  lumityot/
    index.html      lumenauraus (naapurin auton väli: lumityot/?naapuri=60 sekunteina)
  seuraava-peli/
    index.html
```

## Uuden pelin lisääminen

1. Tee uusi kansio, esimerkiksi `muistipeli/`, ja sinne `index.html`.
2. Lisää peli etusivun `index.html`-tiedostossa olevaan `pelit`-listaan.
3. Lisää peli tämän README:n *Pelaa heti* -taulukkoon.

## Lisenssi

MIT – saa käyttää, muokata ja jakaa vapaasti. Katso [LICENSE](LICENSE).
