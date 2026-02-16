# 🔧 Pataisymai v3.1

## ✅ Kas pataisyta?

### 1. 🏢 Langai nebemirksėja
**Problema:** Langai mirksėjo/dingdavo, nes `Math.random()` buvo kviečiamas kiekvieną frame.

**Sprendimas:**
- Pridėtas `isLit` parametras į kiekvieną langą
- Reikšmė nustatoma sukuriant pastatą (70% šviečia)
- Dabar langai VISADA vienodai šviečia/tamsūs

**Kodas:**
```javascript
// Sukuriant langą:
isLit: Math.random() > 0.3, // FIKSUOTA reikšmė

// Piešiant:
if (window.hasCouple || window.isLit) {
    ctx.fillStyle = '#FFE4B5'; // Šviečia
} else {
    ctx.fillStyle = '#4A4A4A'; // Tamsus
}
```

### 2. 👾 Priešai paskirstyti per visą lygį
**Problema:** Priešai buvo paskirstyti netolygiai arba tik dalyje lygio.

**Sprendimas:**
- Apskaičiuojamas tikslus atstumas: `totalDistance = worldWidth - 1000px`
- Kiekvienas priešas dedamas: `baseX + (totalDistance * i / enemyCount)`
- Pridedamas nedidelis atsitiktinumas (±50px)

**Kodas:**
```javascript
const startX = 500;
const endX = game.worldWidth - 500;
const totalDistance = endX - startX;

for (let i = 0; i < enemyCount; i++) {
    const baseX = startX + (totalDistance * i / enemyCount);
    const x = baseX + (Math.random() - 0.5) * 100;
    // ...
}
```

**Rezultatas:**
- Lygis 1 (120 priešų): Paskirstyti per 7,000px
- Vidutinis tarpas: ~58px tarp priešų
- Nėra tuščių zonų!

### 3. 🎯 Šūvio ribojimas
**Problema:** Šūvis galėjo skristi per visą lygį (8000px).

**Sprendimas:**
- Pridėtas `maxDistance = 500px`
- Saugoma `startX` pozicija
- Projektilis išnyksta kai nuskrieja 500px

**Kodas:**
```javascript
constructor(x, y, ...) {
    this.startX = x; // Pradinė pozicija
    this.maxDistance = 500; // Max 500px
}

update() {
    const distanceTraveled = Math.abs(this.x - this.startX);
    return distanceTraveled < this.maxDistance && ...;
}
```

**Rezultatas:**
- Šūvis nukrenta po 500px
- Tiesus šūvis: lygiai 500px
- Parabolinis: mažiau dėl kritimo

### 4. ❤️ Širdutės stabilios
**Problema:** Širdutės virš įsimylėjelių mirksėjo atsitiktinai.

**Sprendimas:**
- Naudojamas `animOffset` vietoj `Math.random()`
- Širdutė pasirodo kai `sin(animOffset * 0.5) > 0.95`
- Stabiliai ir gražiai animuojama

## 📊 Paveikti failai

- ✅ `game.html` - pagrindinis žaidimas
- ✅ `index.html` - senasis vertikalus žaidimas
- ✅ Konsole log'as atnaujintas

## 🎮 Prieš ir Po

### Langai:
**Prieš:** Mirksėjo, nes kiekvieną frame `Math.random()`  
**Po:** Stabilūs, fiksuoti sukūrimo metu ✅

### Priešai:
**Prieš:** Galimai netolygi distribucija  
**Po:** Tolygiai paskirstyti per visą lygį ✅

### Šūviai:
**Prieš:** Galėjo skristi 8000px  
**Po:** Maksimaliai 500px ✅

### Širdutės:
**Prieš:** Atsitiktinai mirksėjo  
**Po:** Sklandžiai animuojamos ✅

## 🧪 Testavimas

### Langai:
1. Paleisk žaidimą
2. Žiūrėk į pastatus
3. Langai neturi mirksėti ✓

### Priešai:
1. Paleisk žaidimą
2. Atsidaryk Console (F12)
3. Žiūrėk log: `Paskirstyti nuo 500px iki 7500px` ✓
4. Bėk per lygį - priešai visur ✓

### Šūviai:
1. Šauk ant žemės
2. Stebėk - turėtų dingti po ~500px ✓
3. Ne per visą lygį ✓

## 📝 Techninis Aprašymas

### Langų Sistema:
```javascript
// Kiekvienas langas turi:
{
    x, y,              // Pozicija
    hasCouple: bool,   // Ar yra pora
    isLit: bool,       // Ar šviečia (FIKSUOTA)
    coupleEmoji: str,  // Emoji
    animOffset: float  // Animacijos offset
}
```

### Priešų Paskirstymas:
```
startX: 500px
endX: 7500px (worldWidth - 500)
totalDistance: 7000px

Priešas #0:   500px
Priešas #1:   558px  (+58px)
Priešas #2:   616px  (+58px)
...
Priešas #119: 7500px
```

### Šūvio Gyvavimo Ciklas:
```
Frame 0:   x=100,  startX=100,  distance=0
Frame 10:  x=220,  startX=100,  distance=120
Frame 41:  x=592,  startX=100,  distance=492
Frame 42:  x=604,  startX=100,  distance=504 → IŠNYKSTA
```

## 🎯 Nauja Mechanika

### Šūvio Efektyvumas:
- **Tiesus šūvis:** 500px tiesiai → maksimalus range
- **Parabolinis:** ~350-400px → mažesnis dėl kritimo
- **Strategija:** Šauk ant žemės maksimaliam range!

### Priešų Tankis:
- **Lygis 1:** 120 priešų / 7000px = 1 priešas per 58px
- **Lygis 2:** 160 priešų / 7000px = 1 priešas per 44px
- **Lygis 3:** 200 priešų / 7000px = 1 priešas per 35px

Kuo aukštesnis lygis → tankesni priešai!

---

**Versija:** 3.1  
**Data:** 2026-02-15  
**Būsena:** ✅ Visos problemos išspręstos!
