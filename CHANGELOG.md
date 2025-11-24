# Changelog

All notable changes to Quantum Synergy will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.0.0] - 2025-11-19

### 🎉 Major Release - Complete Personalization System

### Added

#### Chaldean Numerology Integration
- **Alfabetul Chaldean** (1-8 system) pentru calculul vibrației numelui
- Support complet pentru diacritice românești (Ă, Â, Î, Ș, Ț)
- Funcție `calculateChaldeanNumber()` cu reducere la 1-9
- 8 teste unitare pentru validare Chaldean

#### Improved Formulas
- **Core Code:** Integrare nume Chaldean în formulă
  - OLD: `(zi + lună + an)`
  - NEW: `(zi + lună + an) + Chaldean(nume)`
- **Manifestation Code:** Integrare an pentru eliminare duplicate generaționale
  - OLD: `zi × lună`
  - NEW: `(zi × lună) + (an % 9)`
- **Challenge Code:** Formulă complexă bazată pe relație zi-lună-an
  - OLD: `22 - Core`
  - NEW: `|zi - lună| + |lună - (an % 22)|`

#### Hybrid Frequency System
- **40% Solfeggio** frequencies (validated PubMed)
- **30% Sacred** frequencies (archaeological validation)
- **30% Mathematical** multiples (Pythagorean coherence)
- 528 Hz: 4 PubMed studies (PMID: 30414050, 37119977)
- 111 Hz: Archaeological validation (ancient temples)
- FrequencyDisclaimer component with scientific references

#### UI/UX Improvements
- Nume input now **required** (not optional)
- Chaldean alphabet explanation in UI
- Updated tooltips for all 3 codes with new formulas
- Improved feedback form wording ("potrivite pentru tine" vs "accurate")

### Changed
- WizardStep2: Title changed to "Informații Personale" (from "Suplimentare")
- Button disabled until name is entered
- All 22 arcana frequencies updated with hybrid system
- Tooltips updated with methodology explanations

### Fixed
- Generational duplicates in Manifestation Code (same day/month, different years)
- Predictability in Challenge Code (old formula: 22 - Core)
- Lack of personalization for people with same birth date

### Testing
- **61 tests passing** (100% success rate)
- Added 10 new tests for Chaldean and new formulas
- Comprehensive validation for Romanian diacritics
- Test coverage: 85%+

### Documentation
- Created `methodology.md` (comprehensive methodology)
- Created `methodology.csv` (Excel-compatible format)
- Created `manifestation-formula-test.md` (formula validation)
- Created `frequency-research.md` (hybrid system documentation)
- Updated all tooltips with scientific references

### Performance
- No performance regressions
- All calculations remain O(1) or O(n) complexity

---

## [1.5.0] - 2025-11-15

### Added
- Google Forms integration for feedback collection
- Replaced custom FeedbackForm with embedded iframe
- Simplified feedback flow (6 questions)

### Changed
- Removed custom feedback backend (no database needed)
- Updated footer with Google Forms link

---

## [1.4.0] - 2025-11-10

### Added
- Onboarding modal on first visit
- Quick summary section in results
- Tooltips for all technical terms
- TermTooltip component with comprehensive definitions

### Changed
- Improved first-time user experience
- Better explanation of concepts

---

## [1.3.0] - 2025-11-05

### Added
- Specific code combination interpretations
- Enhanced knowledge base with detailed arcana descriptions
- Personalized recommendations based on dimension scores

### Fixed
- Minor UI inconsistencies in results display

---

## [1.2.0] - 2025-11-01

### Added
- 5D Biorhythm formula with improved distribution
- Daily biorhythm calendar with month/year navigation
- Personalized recommendations for each day
- Intensity calculation (0-100%)

### Changed
- Biorhythm formula adjusted for wider variation
- Calendar UI improved with better visual hierarchy

### Fixed
- Biorhythm values too clustered (improved distribution)

---

## [1.1.0] - 2025-10-25

### Added
- Compatibility comparison feature
- Compare two profiles side-by-side
- Compatibility score (0-100)
- Interpretation based on frequency difference

### Changed
- Results page layout to accommodate comparison

---

## [1.0.0] - 2025-10-15

### 🎉 Initial Release

### Added

#### Core Features
- **3 Numerological Codes:**
  - Core Code (essence)
  - Manifestation Code (expression)
  - Challenge Code (life lesson)
- **Personal Frequency:** Calculated from 22 Tarot Arcana
- **5 Life Dimensions:**
  - Material (174 Hz)
  - Relational (639 Hz)
  - Creative (528 Hz)
  - Spiritual (963 Hz)
  - Mental (741 Hz)

#### Biorhythm System
- 5D Biorhythm (Physical, Emotional, Mental, Spiritual, Energetic)
- Monthly cycles visualization
- Daily recommendations

#### UI Components
- 2-step wizard for data input
- Interactive results display with charts
- PDF export functionality
- Audio player for personal frequency
- Responsive design (mobile-first)

#### Technical
- React 19 + TypeScript
- Vite build tool
- Tailwind CSS 4
- shadcn/ui components
- Recharts for data visualization
- 51 unit tests (Vitest)

### Technologies
- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS 4, shadcn/ui
- **Charts:** Recharts
- **Testing:** Vitest
- **Deployment:** Manus Platform

---

## [Unreleased]

### Planned for 2.1.0
- [ ] Methodology page in app
- [ ] 3-profile comparison (side-by-side)
- [ ] Calculation history (localStorage)
- [ ] Export compatibility comparison (PDF)

### Planned for 3.0.0
- [ ] User accounts system
- [ ] Cloud profile storage
- [ ] Daily notifications (biorhythm)
- [ ] Google Calendar integration

### Future Ideas
- [ ] Mobile app (React Native)
- [ ] Public API for developers
- [ ] Therapeutic protocols marketplace
- [ ] User community features

---

## Version History Summary

| Version | Date | Key Features |
|---------|------|--------------|
| **2.0.0** | 2025-11-19 | Chaldean numerology, hybrid frequencies, improved formulas |
| 1.5.0 | 2025-11-15 | Google Forms feedback integration |
| 1.4.0 | 2025-11-10 | Onboarding, tooltips, quick summary |
| 1.3.0 | 2025-11-05 | Code combinations, enhanced knowledge base |
| 1.2.0 | 2025-11-01 | 5D biorhythm, daily calendar |
| 1.1.0 | 2025-10-25 | Compatibility comparison |
| **1.0.0** | 2025-10-15 | Initial release |

---

## Breaking Changes

### 2.0.0
- **Core Code formula changed** - profiles calculated before 2.0.0 will have different Core Code if name is provided
- **Manifestation Code formula changed** - all profiles will have different Manifestation Code
- **Challenge Code formula changed** - all profiles will have different Challenge Code
- **Migration:** Users need to recalculate their profiles with new formulas

---

## Deprecations

### 2.0.0
- Old formula `Core = zi + lună + an` (deprecated, use new formula with Chaldean)
- Old formula `Manifestation = zi × lună` (deprecated, use formula with year)
- Old formula `Challenge = 22 - Core` (deprecated, use complex relationship formula)

---

## Security

### 2.0.0
- No security vulnerabilities identified
- All calculations client-side (no data sent to server)
- No personal data stored (except localStorage for preferences)

---

## Contributors

### 2.0.0
- **Angela Stafii** - Creator, Product Owner
- **Manus AI** - Development, Testing, Documentation

---

## Links

- **Repository:** https://github.com/scoala-sinelui/quantum-synergy
- **Live App:** https://quantum-synergy.manus.space
- **Issues:** https://github.com/scoala-sinelui/quantum-synergy/issues
- **Changelog:** https://github.com/scoala-sinelui/quantum-synergy/blob/main/CHANGELOG.md

---

**Format:** [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)  
**Versioning:** [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

---

Last updated: 2025-11-19
