# 🚀 Jetpack Platformer - Pilnas Žaidimas

## 🎮 Žaidimo aprašymas

Tai platformer žaidimas, kur tu valdi žmogeliuką su jetpack'u! Bėk per lygį, šokinėk ant platformų, vengk kliūčių ir kovok su priešais!

## ✨ Funkcijos

### Žaidėjas
- ✅ Emoji veidas su emocijomis
- ✅ Vaikščiojimas (← → arba A/D)
- ✅ Šuoliai (↑ arba W)
- ✅ Jetpack su dūmais (SPACE)
- ✅ Šaudymas (F klavišas)
- ✅ 3 gyvybės (atkuriama +1 už lygį)
- ✅ Neperšaunamumas po smūgio

### Lygių sistema 🎮
- ✅ **Begaliniai lygiai!** Kiekvienas sunkesnis
- ✅ **Lygis 1:** 60 priešų - daugiausia šunų ir senučių
- ✅ **Lygis 2:** 100 priešų - daugiau vagių
- ✅ **Lygis 3+:** 140+ priešų - daug ypatingų vagių!
- ✅ Priešų skaičius: 60 + (lygis × 40)
- ✅ Platformų skaičius: 50 + (lygis × 10)
- ✅ Kliūčių skaičius: 30 + (lygis × 8)
- ✅ Bonus už lygį: +500 taškai × lygis
- ✅ Bonus pinigai: +50 × lygis

### Priešai 👾
- **🐕 Šuo** - Greitas, šokinėja, 1 gyvybė
  - 🦴 **Su kaulu:** Tampa tavo draugu! Šoka ant kitų priešų!
- **👵 Senutė** - Lėta, bet atkaklus, 2 gyvybės
- **🥷 Paprastas vagis** - Vidutinis greitis, 2 gyvybės
- **🦹 Ypatingas vagis** - Labai greitas, šokinėja, 3 gyvybės

Visi priešai turi AI - jie seka tave ir bando pagauti!

### 🦴 KAULO POWER-UP
Kai paimi kaulą:
- ✅ Visi šunys tampa draugiškais 30 sekundžių
- ✅ Draugiški šunys žali su ❤️ virš galvos
- ✅ Jie atakuoja kitus priešus už tave!
- ✅ Seka tave ir gina
- ✅ Kiekvienam lygyje yra 2-3 kaulai
- ✅ Šviečia auksiniu šviesumu 🦴✨

### Kliūtys 🚧
- **Dygliai** ⚠️ - Prarasite gyvybę jei paliesite
- **Akmenys** 🪨 - Reikia peršokti

### Lygio elementai
- **Platformos** 📦 - Galima ant jų šokti
- **Kolekcionuojami daiktai:**
  - 🪙 **Monetos** - +5 pinigai, +10 taškų (labai daug per lygį!)
  - ⭐ **Žvaigždutės** - +10 pinigų, +25 taškai (vidutiniškai)
  - 💎 **Deimantai** - +25 pinigai, +50 taškų (retai)
  - ❤️ **Širdys** - +1 gyvybė (labai retai)
- **Kaulai** 🦴 - POWER-UP! Šunys tampa tavo sąjungininkais 30 sekundžių!
- **Pastatai fone** 🏢 - Daugiaukščiai su langais
  - Kartais langeliuose matosi įsimylėjeliai 💑👫💏🥰
  - Su širdutėmis ❤️

## 🎯 Valdymas

### Žaidime:
```
← → arba A/D    - Judėjimas kairėn/dešinėn
↑ arba W        - Šuolis
SPACE (laikyk)  - Jetpack (skraidymas)
F               - Šaudymas
```

### Meniu:
```
SPACE arba F    - Pradėti kitą lygį (po lygio užbaigimo)
SPACE arba F    - Žaisti iš naujo (po Game Over)
```

### 🎯 Šaudymo sistema
- **Ant žemės:** 🍎 Obuoliai skrieja TIESIAI! (be gravitacijos) ✨
  - Šviečia auksiniu šviesos efektu
  - Tobulas tikslumas!
  - **Maksimalus atstumas: 500px**
- **Ore/Jetpack:** 🍎 Obuoliai krinta paraboliškai (su gravitacija)
  - Reikia atsižvelgti į kritimą
  - **Atstumas: ~350-400px** (mažesnis dėl kritimo)

## 😊 Emoji emocijos

Žaidėjo veidas keičiasi:
- 😊 - Normalus/laimingas
- 🙂 - Vaikšto
- 😃 - Skraido
- 😲 - Šuolis
- 🚀 - Jetpack aktyvus
- 😠 - Šaudo
- 😎 - Pataikė į priešą
- 🤑 - Surinko pinigų
- 😱 - Gavo smūgį

## 📊 Statistika

Žaidimo metu matysite:
- 🎮 Lygis (rodo dabartinį lygį)
- ❤️ Gyvybės (3 iš viso, +1 už lygį)
- 💰 Pinigai (bonus už lygius)
- 🎯 Taškai (bonus už lygius)
- 📏 Atstumas metrais
- Ekrano viršuje: Dabartinis lygis ir likusių priešų skaičius

## 🎮 Kaip žaisti

1. Atidaryk `game.html` naršyklėje
2. Bėk į dešinę link 🏁 FINIŠO linijos
3. Šauk priešus su F klavišu
4. Šok ant platformų
5. Venk kliūčių (dygliai ir akmenys)
6. Rink monetas
7. **Pasiekus finišą - automatiškai pereini į kitą lygį!**
8. **Kiekvienas lygis turi DAUGIAU PRIEŠŲ!**
9. Stenkis įveikti kuo daugiau lygių!

## 💡 Patarimai

- **🎯 ŠAUK ANT ŽEMĖS** - obuoliai skrieja TIESIAI! Ore - krinta žemyn
- **🦴 IEŠKOKITE KAULŲ** - šunys tampa jūsų armija!
- **💎 RINKITE VISKĄ** - monetos, žvaigždutės, deimantai, širdys!
  - Daug 🪙 monetų - rinkite kiek galite!
  - ⭐ Žvaigždutės vertos daugiau taškų
  - 💎 Deimantai - labai vertingi!
  - ❤️ Širdys - labai retai, bet duoda gyvybę!
- **Šuo ir ypatingas vagis šokinėja** - būk atsargus!
- **Naudok jetpack** vengimui pavojų ore
- **Šauk iš tolo** - nereikia priartėti prie priešų
- **Po smūgio mirksėsi** - esi neperšaunamas 2 sekundes
- **Šok ant platformų** aukščiau esančių priešų
- **Žiūrėk į finišo atstumą** - rodomas virš finišo linijos
- **Užbaigus lygį gauni +1 gyvybę** - taupyk jas!
- **Aukštesniuose lygiuose daugiau ypatingų vagių** - jie greičiausi ir stipriausi!
- **Draugiški šunys atakuoja priešus** - naudokis jais maksimaliai!
- **Kaulo efektas 30 sek** - naudok išmintingai!
- **Žiūrėk į langus** - kartais pamatysi įsimylėjelius! 💑

## 🎯 Tikslas

- **Pasiekti finišo liniją** (🏁 šachmatų vėliava)
- **Įveikti kuo daugiau lygių** - kiekvienas sunkesnis!
- Surinki kuo daugiau taškų
- Sunaikink kuo daugiau priešų
- Išvenk visų kliūčių
- **Iššūkis:** Ar gali įveikti lygį 5? Lygį 10? 😈

## 🔄 Žaisti iš naujo

Kai prarandate visas gyvybes, paspauskite "🔄 Žaisti iš naujo" mygtuką.

## 🐛 Problemos?

Jei žaidimas neveikia:
1. Patikrink konsolę (F12)
2. Įsitikink, kad naudoji naują naršyklę
3. Perkrauk puslapį (Ctrl+R arba Cmd+R)

---

**Sėkmės žaidime!** 🎮🚀
