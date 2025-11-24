# Contributing to Quantum Synergy

Mulțumim pentru interesul tău de a contribui la **Quantum Synergy**! 🎉

Acest document oferă ghiduri pentru contribuții la proiect.

---

## 📋 Cuprins

- [Code of Conduct](#code-of-conduct)
- [Cum Pot Contribui?](#cum-pot-contribui)
- [Raportare Bugs](#raportare-bugs)
- [Sugestii Features](#sugestii-features)
- [Pull Requests](#pull-requests)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Documentație](#documentație)

---

## 📜 Code of Conduct

### Valorile Noastre

- **Respect:** Tratează toți contributorii cu respect
- **Colaborare:** Lucrăm împreună pentru un scop comun
- **Transparență:** Comunicare deschisă și onestă
- **Calitate:** Prioritizăm calitatea peste cantitate

### Comportament Inacceptabil

- Limbaj ofensator sau discriminatoriu
- Hărțuire sau intimidare
- Spam sau publicitate nesolicită
- Publicarea informațiilor private ale altora

**Raportare:** Comportamentul inacceptabil poate fi raportat la contact@scoalasinelui.ro

---

## 🤝 Cum Pot Contribui?

### 1. Raportare Bugs

Găsit un bug? Ajută-ne să-l rezolvăm!

**Înainte de a raporta:**
- Verifică [Issues existente](https://github.com/scoala-sinelui/quantum-synergy/issues)
- Asigură-te că folosești ultima versiune

**Cum raportezi:**
1. Deschide un [New Issue](https://github.com/scoala-sinelui/quantum-synergy/issues/new)
2. Folosește template-ul "Bug Report"
3. Include:
   - Descriere clară a problemei
   - Pași pentru reproducere
   - Comportament așteptat vs. actual
   - Screenshots (dacă e relevant)
   - Browser/OS/Device

### 2. Sugestii Features

Ai o idee pentru o funcționalitate nouă?

**Înainte de a sugera:**
- Verifică [Roadmap](../todo.md)
- Caută în Issues existente

**Cum sugerezi:**
1. Deschide un [New Issue](https://github.com/scoala-sinelui/quantum-synergy/issues/new)
2. Folosește template-ul "Feature Request"
3. Include:
   - Descriere detaliată a feature-ului
   - Cazuri de utilizare
   - Beneficii pentru utilizatori
   - Mockups/wireframes (opțional)

### 3. Îmbunătățiri Documentație

Documentația poate fi întotdeauna îmbunătățită!

**Tipuri de contribuții:**
- Corectare greșeli gramaticale/typos
- Clarificare secțiuni confuze
- Adăugare exemple
- Traduceri

### 4. Code Contributions

Vrei să contribui cu cod? Excelent!

**Tipuri de contribuții acceptate:**
- Bug fixes
- Performance improvements
- UI/UX enhancements
- New features (după aprobare în Issues)
- Test coverage improvements

---

## 🐛 Raportare Bugs

### Template Bug Report

```markdown
**Descriere Bug:**
[Descriere clară și concisă]

**Pași pentru Reproducere:**
1. Mergi la '...'
2. Click pe '...'
3. Scroll down la '...'
4. Vezi eroarea

**Comportament Așteptat:**
[Ce ar trebui să se întâmple]

**Comportament Actual:**
[Ce se întâmplă de fapt]

**Screenshots:**
[Dacă e aplicabil]

**Mediu:**
- Browser: [ex. Chrome 120]
- OS: [ex. Windows 11]
- Device: [ex. Desktop, Mobile]
- Versiune App: [ex. 2.0]

**Context Adițional:**
[Orice altă informație relevantă]
```

### Prioritizare Bugs

- **Critical:** App crashes, data loss, security issues
- **High:** Major features broken, significant UX issues
- **Medium:** Minor features broken, cosmetic issues
- **Low:** Typos, minor UI inconsistencies

---

## ✨ Sugestii Features

### Template Feature Request

```markdown
**Feature Propus:**
[Nume scurt și descriptiv]

**Problema Rezolvată:**
[Ce problemă rezolvă acest feature?]

**Soluție Propusă:**
[Cum ar trebui implementat?]

**Alternative Considerate:**
[Alte abordări la care te-ai gândit]

**Cazuri de Utilizare:**
1. Ca utilizator, vreau să...
2. Pentru că...
3. Astfel încât...

**Beneficii:**
- [Beneficiu 1]
- [Beneficiu 2]

**Mockups/Wireframes:**
[Dacă e aplicabil]

**Prioritate Sugerată:**
[Low / Medium / High]
```

### Evaluare Features

Features sunt evaluate după:
- **Impact:** Câți utilizatori beneficiază?
- **Efort:** Cât timp necesită implementarea?
- **Aliniere:** Se potrivește cu viziunea produsului?
- **Validare:** Este cerut de utilizatori?

---

## 🔀 Pull Requests

### Proces

1. **Fork Repository**
   ```bash
   # Click "Fork" pe GitHub
   git clone https://github.com/YOUR-USERNAME/quantum-synergy.git
   cd quantum-synergy
   ```

2. **Create Branch**
   ```bash
   git checkout -b feature/my-amazing-feature
   # sau
   git checkout -b fix/bug-description
   ```

3. **Make Changes**
   - Scrie cod curat și documentat
   - Urmează [Coding Standards](#coding-standards)
   - Adaugă tests pentru funcționalitate nouă

4. **Test Locally**
   ```bash
   pnpm install
   pnpm test
   pnpm lint
   pnpm build
   ```

5. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add amazing feature"
   # Urmează Conventional Commits (vezi mai jos)
   ```

6. **Push to Fork**
   ```bash
   git push origin feature/my-amazing-feature
   ```

7. **Open Pull Request**
   - Mergi la repository-ul original pe GitHub
   - Click "New Pull Request"
   - Completează template-ul PR

### Template Pull Request

```markdown
**Descriere:**
[Ce face acest PR?]

**Tip Schimbare:**
- [ ] Bug fix (non-breaking change)
- [ ] New feature (non-breaking change)
- [ ] Breaking change (fix sau feature care afectează funcționalitate existentă)
- [ ] Documentation update

**Issue Legat:**
Closes #[issue_number]

**Cum a Fost Testat:**
[Descrie testele efectuate]

**Checklist:**
- [ ] Codul urmează coding standards
- [ ] Am adăugat tests pentru funcționalitatea nouă
- [ ] Toate testele trec (`pnpm test`)
- [ ] Linting trece (`pnpm lint`)
- [ ] Build-ul reușește (`pnpm build`)
- [ ] Am actualizat documentația
- [ ] Am verificat în browser (Chrome, Firefox, Safari)

**Screenshots:**
[Dacă e aplicabil]
```

### Conventional Commits

Folosim [Conventional Commits](https://www.conventionalcommits.org/) pentru mesaje de commit:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, no logic change)
- `refactor:` - Code refactoring
- `perf:` - Performance improvements
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

**Exemple:**
```bash
feat(calculator): add Chaldean alphabet support
fix(biorhythm): correct 5D formula for spiritual dimension
docs(readme): update installation instructions
test(quantum-engine): add tests for Manifestation formula
```

### Review Process

1. **Automated Checks:**
   - Tests must pass
   - Linting must pass
   - Build must succeed

2. **Code Review:**
   - Minimum 1 approval required
   - Maintainers review code quality, logic, tests

3. **Feedback:**
   - Răspunde la comentarii
   - Fă modificările solicitate
   - Push updates la branch-ul tău

4. **Merge:**
   - După aprobare, maintainer va face merge
   - Branch-ul tău va fi șters automat

---

## 💻 Coding Standards

### TypeScript

```typescript
// ✅ Good
export function calculateChaldeanNumber(name: string): number {
  if (!name || name.trim() === '') return 0;
  
  const cleanName = name.replace(/\s+/g, '').toUpperCase();
  let sum = 0;
  
  for (const char of cleanName) {
    sum += CHALDEAN_ALPHABET[char] || 0;
  }
  
  return reduceToSingleDigit(sum);
}

// ❌ Bad
function calc(n) {
  if(!n)return 0
  let s=0
  for(let i=0;i<n.length;i++){s+=CHALDEAN_ALPHABET[n[i]]||0}
  return s
}
```

**Rules:**
- Folosește **TypeScript** pentru type safety
- **Explicit return types** pentru funcții publice
- **Meaningful names** pentru variabile și funcții
- **Comments** pentru logică complexă
- **No `any` type** - folosește tipuri specifice

### React Components

```tsx
// ✅ Good
interface WizardStep1Props {
  birthDate: Date | null;
  onDateChange: (date: Date | null) => void;
  onNext: () => void;
}

export default function WizardStep1({ 
  birthDate, 
  onDateChange, 
  onNext 
}: WizardStep1Props) {
  return (
    <div className="animate-fade-in">
      {/* Component content */}
    </div>
  );
}

// ❌ Bad
export default function WizardStep1(props) {
  return <div>{/* content */}</div>
}
```

**Rules:**
- **Functional components** cu hooks
- **Props interface** pentru type safety
- **Destructure props** în parametri
- **Export default** pentru page components
- **Named exports** pentru utility components

### File Naming

```
✅ Good:
- WizardStep1.tsx (PascalCase pentru components)
- quantum-engine.ts (kebab-case pentru utilities)
- quantum-engine.test.ts (test files)

❌ Bad:
- wizardstep1.tsx
- QuantumEngine.ts
- test-quantum-engine.ts
```

### Styling

```tsx
// ✅ Good - Tailwind utilities
<div className="flex flex-col gap-4 p-6 bg-background text-foreground">
  <h1 className="text-3xl font-bold">Title</h1>
</div>

// ❌ Bad - Inline styles
<div style={{ display: 'flex', flexDirection: 'column', gap: '16px' }}>
  <h1 style={{ fontSize: '30px', fontWeight: 'bold' }}>Title</h1>
</div>
```

**Rules:**
- Folosește **Tailwind CSS** pentru styling
- **No inline styles** (excepție: dynamic values)
- **Semantic color tokens** (`bg-background`, `text-foreground`)
- **Responsive design** (`sm:`, `md:`, `lg:`)

---

## 🧪 Testing Guidelines

### Unit Tests

**Framework:** Vitest

```typescript
import { describe, it, expect } from 'vitest';
import { calculateChaldeanNumber } from './quantum-engine';

describe('calculateChaldeanNumber', () => {
  it('should calculate correct value for MARIA', () => {
    // M=4, A=1, R=2, I=1, A=1 = 9
    expect(calculateChaldeanNumber("MARIA")).toBe(9);
  });

  it('should handle Romanian diacritics', () => {
    // Ș=3, T=4, E=5, F=8, A=1, N=5 = 26 -> 2+6 = 8
    expect(calculateChaldeanNumber("ȘTEFAN")).toBe(8);
  });

  it('should return 0 for empty string', () => {
    expect(calculateChaldeanNumber("")).toBe(0);
  });
});
```

**Rules:**
- **Test file naming:** `[filename].test.ts`
- **Describe blocks:** Group related tests
- **It blocks:** One assertion per test (ideally)
- **Meaningful names:** Describe what's being tested
- **Edge cases:** Test empty, null, invalid inputs

### Test Coverage

**Minimum requirements:**
- **Core logic:** 90%+ coverage
- **UI components:** 70%+ coverage
- **Utilities:** 85%+ coverage

**Run coverage:**
```bash
pnpm test --coverage
```

### Manual Testing

**Before submitting PR:**
- [ ] Test în **Chrome** (latest)
- [ ] Test în **Firefox** (latest)
- [ ] Test în **Safari** (latest)
- [ ] Test pe **Mobile** (responsive)
- [ ] Test **Dark/Light theme**
- [ ] Test **Edge cases** (empty inputs, invalid dates)

---

## 📚 Documentație

### Code Documentation

```typescript
/**
 * Calculate Chaldean number from name using ancient Babylonian system (1-8).
 * 
 * @param name - Full name (supports Romanian diacritics: Ă, Â, Î, Ș, Ț)
 * @returns Single digit (1-9) representing name vibration
 * 
 * @example
 * calculateChaldeanNumber("Maria") // Returns 9
 * calculateChaldeanNumber("Ștefan") // Returns 8
 */
export function calculateChaldeanNumber(name: string): number {
  // Implementation
}
```

**Rules:**
- **JSDoc comments** pentru funcții publice
- **@param** pentru parametri
- **@returns** pentru valori returnate
- **@example** pentru cazuri de utilizare

### README Updates

Când adaugi feature nou:
1. Actualizează **Features** section
2. Adaugă **Usage example**
3. Update **Roadmap** (marchează ca done)

### Methodology Documentation

Când adaugi formulă nouă:
1. Documentează în `docs/methodology.md`
2. Adaugă în `docs/methodology.csv`
3. Include **justificare** și **validare**
4. Adaugă **referințe științifice** (dacă e cazul)

---

## 🎯 Prioritizare Contribuții

### High Priority

- **Bug fixes** (critical/high severity)
- **Performance improvements**
- **Accessibility improvements**
- **Test coverage** pentru cod existent

### Medium Priority

- **UI/UX enhancements**
- **New features** (din roadmap)
- **Documentation improvements**
- **Code refactoring**

### Low Priority

- **Nice-to-have features**
- **Cosmetic changes**
- **Minor optimizations**

---

## 📞 Întrebări?

Ai întrebări despre contribuții?

- **Email:** contact@scoalasinelui.ro
- **GitHub Issues:** [Ask a Question](https://github.com/scoala-sinelui/quantum-synergy/issues/new)
- **Discord:** [Join our community](https://discord.gg/scoala-sinelui) *(coming soon)*

---

## 🙏 Mulțumiri

Mulțumim tuturor contribuitorilor care ajută la îmbunătățirea Quantum Synergy! 🎉

**Top Contributors:**
- Angela Stafii - Creator & Maintainer
- [Your name here] - Contributor

---

**Ultima actualizare:** 19 noiembrie 2025
