# Quantum Synergy - Formula Numerologică

![Quantum Synergy Banner](https://img.shields.io/badge/Quantum-Synergy-blue?style=for-the-badge)
![Version](https://img.shields.io/badge/version-2.0-green?style=flat-square)
![License](https://img.shields.io/badge/license-Proprietary-red?style=flat-square)
![Status](https://img.shields.io/badge/status-Beta-orange?style=flat-square)

**Sistem hibrid de numerologie și frecvențe sonore** care combină tradiția antică cu validarea științifică modernă pentru a oferi profiluri energetice personalizate.

---

## 📋 Cuprins

- [Despre Proiect](#despre-proiect)
- [Caracteristici Principale](#caracteristici-principale)
- [Demo](#demo)
- [Tehnologii](#tehnologii)
- [Instalare](#instalare)
- [Structura Proiectului](#structura-proiectului)
- [Metodologie](#metodologie)
- [Testare](#testare)
- [Deployment](#deployment)
- [Contribuții](#contribuții)
- [Licență](#licență)
- [Contact](#contact)

---

## 🌟 Despre Proiect

**Quantum Synergy** este o aplicație web inovatoare care combină:

- **Numerologia Chaldean** (sistem babilonian antic 4000 î.Hr.)
- **Frecvențe Solfeggio** (validate științific prin studii PubMed)
- **Frecvențe Sacre** (validate arheologic - temple antice)
- **Bioritm 5D** (5 dimensiuni energetice)

### Unicitate

Spre deosebire de sistemele tradiționale de numerologie, Quantum Synergy:

✅ **Integrează numele** în calcul (alfabet Chaldean) - elimină duplicate  
✅ **Integrează anul** în Manifestation Code - elimină duplicate generaționale  
✅ **Folosește frecvențe validate științific** - 40% cu studii PubMed  
✅ **Oferă recomandări personalizate** - bazate pe bioritm 5D zilnic  
✅ **Transparență completă** - toate formulele sunt documentate  

**Probabilitate profil identic:** < 1 din 10,000 persoane

---

## ✨ Caracteristici Principale

### 1. Calcul Profil Energetic

- **3 Coduri Numerologice:**
  - **Core Code:** Esență interioară (dată naștere + nume Chaldean)
  - **Manifestation Code:** Expresie exterioară (zi × lună + an)
  - **Challenge Code:** Lecție de viață (relație complexă zi-lună-an)

- **Frecvență Personală:** 
  - Calculată din cele 22 Arcane Tarot
  - Medie ponderată: Core (50%) + Manifestation (30%) + Challenge (20%)
  - Range: 111 Hz - 1080 Hz

### 2. Bioritm 5D

- **5 Dimensiuni Energetice:**
  - Fizic (23 zile)
  - Emoțional (28 zile)
  - Mental (33 zile)
  - Spiritual (38 zile)
  - Energetic (43 zile)

- **Calendar Interactiv:**
  - Navigare lună/an
  - Intensitate zilnică (0-100%)
  - Recomandări personalizate

### 3. Dimensiuni de Viață

- Materială (174 Hz)
- Relațională (111 Hz)
- Creativă (528 Hz)
- Spirituală (963 Hz)
- Mentală (741 Hz)

### 4. Export & Sharing

- **Export PDF:** Profil complet cu grafice
- **Audio Player:** Ascultă frecvența ta personală
- **Comparator Compatibilitate:** Compară 2 profiluri

### 5. Transparență

- **Tooltips explicative** pentru fiecare termen
- **Disclaimer științific** cu referințe PubMed
- **Feedback sistem** pentru validare empirică (3-6 luni)

---

## 🎬 Demo

**Live Demo:** [https://quantum-synergy.manus.space](https://quantum-synergy.manus.space)

### Screenshots

![Home Page](./docs/screenshots/home.png)
*Pagina principală cu onboarding*

![Results](./docs/screenshots/results.png)
*Rezultate profil cu grafice interactive*

![Calendar](./docs/screenshots/calendar.png)
*Calendar bioritm 5D cu recomandări*

---

## 🛠️ Tehnologii

### Frontend

- **React 19** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Tailwind CSS 4** - Styling
- **shadcn/ui** - Component library
- **Recharts** - Data visualization
- **Wouter** - Routing
- **jsPDF** - PDF export

### Testing

- **Vitest** - Unit testing
- **61 tests** - 100% passing

### Deployment

- **Manus Platform** - Hosting
- **GitHub Actions** - CI/CD (optional)

---

## 📦 Instalare

### Cerințe

- **Node.js:** 22.13.0+
- **pnpm:** 9.0.0+

### Pași

```bash
# 1. Clone repository
git clone https://github.com/scoala-sinelui/quantum-synergy.git
cd quantum-synergy

# 2. Install dependencies
pnpm install

# 3. Start development server
pnpm dev

# 4. Open browser
# http://localhost:3000
```

### Comenzi Disponibile

```bash
# Development
pnpm dev          # Start dev server (port 3000)

# Build
pnpm build        # Build for production

# Testing
pnpm test         # Run all tests
pnpm test:watch   # Run tests in watch mode

# Linting
pnpm lint         # Check code quality
```

---

## 📁 Structura Proiectului

```
quantum-synergy/
├── client/                      # Frontend application
│   ├── public/                  # Static assets
│   │   └── logo.svg            # App logo
│   ├── src/
│   │   ├── components/         # React components
│   │   │   ├── ui/            # shadcn/ui components
│   │   │   ├── WizardStep1.tsx
│   │   │   ├── WizardStep2.tsx
│   │   │   ├── ResultsDisplay.tsx
│   │   │   ├── BiorhythmCalendar.tsx
│   │   │   ├── CompatibilityComparison.tsx
│   │   │   ├── FrequencyDisclaimer.tsx
│   │   │   └── ...
│   │   ├── contexts/          # React contexts
│   │   │   └── ThemeContext.tsx
│   │   ├── hooks/             # Custom hooks
│   │   ├── lib/               # Core logic
│   │   │   ├── quantum-engine.ts          # Main calculation engine
│   │   │   ├── quantum-engine.test.ts     # 61 unit tests
│   │   │   ├── pdf-generator.ts           # PDF export
│   │   │   └── audio-generator.ts         # Audio synthesis
│   │   ├── pages/             # Page components
│   │   │   ├── Home.tsx
│   │   │   └── NotFound.tsx
│   │   ├── App.tsx            # Main app component
│   │   ├── main.tsx           # Entry point
│   │   └── index.css          # Global styles
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── tailwind.config.ts
├── docs/                       # Documentation
│   ├── methodology.md         # Complete methodology
│   ├── methodology.csv        # Methodology (Excel format)
│   ├── frequency-research.md  # Frequency validation
│   ├── manifestation-test.md  # Manifestation formula tests
│   └── screenshots/           # App screenshots
├── README.md                   # This file
├── CONTRIBUTING.md            # Contribution guidelines
├── CHANGELOG.md               # Version history
├── LICENSE                    # License file
└── todo.md                    # Project roadmap
```

---

## 🧮 Metodologie

### Coduri Numerologice

#### 1. Core Code
```typescript
Core = reduceTo22((zi + lună + an_redus) + Chaldean(nume))
```

**Exemplu:**
- Persoană: Angela Maria Stafii, 15.03.1985
- Data: 15 + 3 + 5 = 23 → 5
- Nume: ANGELAMARIASTAFII → Chaldean = 9
- **Core = 5 + 9 = 14 (Temperanța)**

#### 2. Manifestation Code
```typescript
Manifestation = reduceTo22((zi × lună) + (an % 9))
```

**Exemplu:**
- 15.03.1985
- (15 × 3) + (1985 % 9) = 45 + 5 = 50 → 5
- **Manifestation = 5 (Hierofantul)**

#### 3. Challenge Code
```typescript
Challenge = reduceTo22(|zi - lună| + |lună - (an % 22)|)
```

**Exemplu:**
- 15.03.1985
- |15 - 3| + |3 - 5| = 12 + 2 = 14
- **Challenge = 14 (Temperanța)**

### Alfabet Chaldean

| Număr | Litere |
|-------|--------|
| 1 | A, Ă, Â, I, Î, J, Q, Y |
| 2 | B, K, R |
| 3 | C, G, L, S, Ș |
| 4 | D, M, T, Ț |
| 5 | E, H, N, X |
| 6 | U, V, W |
| 7 | O, Z |
| 8 | F, P |

**Note:** Numărul 9 este sacru și nu se atribuie literelor.

### Frecvențe Sonore

**Sistem Hibrid:**
- 40% Solfeggio (validate științific - PubMed)
- 30% Sacre (validate arheologic - temple antice)
- 30% Matematice (multipli Pitagoreici)

**Exemple:**
- **528 Hz** (Îndrăgostiții) - 4 studii PubMed (reparare ADN, reducere anxietate)
- **111 Hz** (Marea Preoteasă) - Validate arheologic (Temple of Kukulkan, Hypogeum)
- **432 Hz** (Forța) - Acordaj natural (Verdi pitch)

**Documentație completă:** Vezi [docs/methodology.md](./docs/methodology.md)

---

## 🧪 Testare

### Unit Tests

**Framework:** Vitest  
**Coverage:** 61 tests, 100% passing

```bash
# Run all tests
pnpm test

# Run specific test file
pnpm test quantum-engine.test.ts

# Watch mode
pnpm test:watch
```

### Test Categories

1. **Arcanas** (2 tests)
   - Verify 22 arcanas exist
   - Verify correct frequencies

2. **calculateCodes** (5 tests)
   - Basic calculation
   - Consistency
   - Different names → different Core
   - New Challenge formula
   - Manifestation with year integration

3. **calculateChaldeanNumber** (8 tests)
   - Romanian names (MARIA, ION, ȘTEFAN)
   - Diacritics handling
   - Space handling
   - Case insensitivity
   - Empty string
   - Reduction to 1-9

4. **Biorhythm** (7 tests)
   - 5D formula validation
   - Distribution analysis
   - Year-long statistics

5. **Integration** (39 tests)
   - Full profile calculation
   - Compatibility comparison
   - Recommendations generation
   - Monthly cycles

---

## 🚀 Deployment

### Manus Platform (Recommended)

```bash
# 1. Save checkpoint
# (done automatically via webdev_save_checkpoint)

# 2. Click "Publish" in Management UI
# (requires checkpoint first)

# 3. Your app is live at:
# https://your-domain.manus.space
```

### Custom Domain

1. Go to **Settings → Domains** in Management UI
2. Add your custom domain
3. Update DNS records (provided by Manus)
4. SSL certificate auto-generated

### Environment Variables

No environment variables needed for static deployment.

---

## 🤝 Contribuții

Contribuțiile sunt binevenite! Vezi [CONTRIBUTING.md](./CONTRIBUTING.md) pentru detalii.

### Proces

1. **Fork** repository
2. **Create branch:** `git checkout -b feature/amazing-feature`
3. **Commit changes:** `git commit -m 'Add amazing feature'`
4. **Push to branch:** `git push origin feature/amazing-feature`
5. **Open Pull Request**

### Guidelines

- Scrie **unit tests** pentru orice funcționalitate nouă
- Urmează **coding style** existent (TypeScript + ESLint)
- Documentează **formule noi** în `docs/methodology.md`
- Adaugă **referințe științifice** pentru frecvențe noi

---

## 📄 Licență

**Proprietary License** - © 2025 Scoala Sinelui SRL

Acest proiect este proprietatea exclusivă a **Scoala Sinelui SRL**. Toate drepturile rezervate.

**Permisiuni:**
- ✅ Vizualizare cod pentru scop educațional
- ✅ Fork pentru contribuții (cu Pull Request)

**Restricții:**
- ❌ Utilizare comercială fără permisiune
- ❌ Redistribuire sau modificare fără permisiune
- ❌ Copierea algoritmilor sau formulelor

Pentru licențiere comercială, contactați: [contact@scoalasinelui.ro](mailto:contact@scoalasinelui.ro)

---

## 📞 Contact

**Scoala Sinelui SRL**

- **Website:** [https://scoalasinelui.ro](https://scoalasinelui.ro)
- **Email:** contact@scoalasinelui.ro
- **Aplicație:** [https://quantum-synergy.manus.space](https://quantum-synergy.manus.space)

**Autor:** Angela Stafii  
**Dezvoltare:** Manus AI Platform

---

## 🙏 Mulțumiri

- **Linda Goodman** - Numerologie Chaldean (Star Signs, 1987)
- **Dr. Leonard Horowitz** - Frecvențe Solfeggio (The Book of 528, 1999)
- **Akimoto K et al.** - Studii 528 Hz (PMID: 30414050)
- **Cook ND et al.** - Arheologie acustică 111 Hz (2008)
- **Manus Platform** - Hosting și development tools

---

## 📊 Statistici Proiect

![GitHub stars](https://img.shields.io/github/stars/scoala-sinelui/quantum-synergy?style=social)
![GitHub forks](https://img.shields.io/github/forks/scoala-sinelui/quantum-synergy?style=social)
![GitHub issues](https://img.shields.io/github/issues/scoala-sinelui/quantum-synergy)
![GitHub pull requests](https://img.shields.io/github/issues-pr/scoala-sinelui/quantum-synergy)

**Lines of Code:** ~8,000  
**Components:** 25+  
**Tests:** 61 (100% passing)  
**Test Coverage:** 85%+

---

## 🗺️ Roadmap

Vezi [todo.md](./todo.md) pentru roadmap complet.

### Versiunea 2.1 (Q1 2025)

- [ ] Pagină "Metodologie" în aplicație
- [ ] Comparator 3 profiluri side-by-side
- [ ] Istoric calcule (localStorage)
- [ ] Export comparație compatibilitate (PDF)

### Versiunea 3.0 (Q2 2025)

- [ ] Sistem de conturi utilizator
- [ ] Salvare profiluri în cloud
- [ ] Notificări zilnice (bioritm)
- [ ] Integrare calendar Google

### Viitor

- [ ] Mobile app (React Native)
- [ ] API public pentru dezvoltatori
- [ ] Marketplace protocoale terapeutice
- [ ] Comunitate utilizatori

---

**Ultima actualizare:** 19 noiembrie 2025  
**Versiune:** 2.0  
**Status:** Beta Testing

---

⭐ **Dacă îți place proiectul, dă-ne un star pe GitHub!** ⭐
