# Warhammer 40k MBTI Test - Technical Architecture Document

## 1. Architecture Design

```mermaid
graph LR
    A[User Browser] --> B[React SPA]
    B --> C[State Management<br/>Zustand]
    B --> D[Components]
    D --> E[Landing Page]
    D --> F[Test Questions]
    D --> G[Results Display]
    C --> H[MBTI Data<br/>Questions & Characters]
```

Single-page React application with no backend dependencies. All data (questions, character mappings, descriptions) stored client-side.

## 2. Technology Stack

- **Frontend Framework**: React@18 with TypeScript
- **Build Tool**: Vite
- **Styling**: TailwindCSS@3
- **State Management**: Zustand
- **Icons**: Lucide React
- **Fonts**: Google Fonts (Cinzel, Raleway, Orbitron)
- **Animation**: CSS transitions + Tailwind animate utilities

### Project Initialization

Using vite-init with react-ts template:
```bash
npm init vite-init@latest . -- --template react-ts --force
```

## 3. Component Structure

```
src/
├── components/
│   ├── Landing/
│   │   ├── Hero.tsx
│   │   ├── Introduction.tsx
│   │   └── StartButton.tsx
│   ├── Test/
│   │   ├── QuestionCard.tsx
│   │   ├── AnswerOption.tsx
│   │   ├── ProgressBar.tsx
│   │   └── Navigation.tsx
│   ├── Results/
│   │   ├── CharacterCard.tsx
│   │   ├── TypeBreakdown.tsx
│   │   ├── ShareSection.tsx
│   │   └── RetakeButton.tsx
│   └── shared/
│       ├── BackgroundEffects.tsx
│       ├── SectionContainer.tsx
│       └── MetallicButton.tsx
├── data/
│   ├── questions.ts
│   └── characters.ts
├── store/
│   └── testStore.ts
├── types/
│   └── index.ts
├── utils/
│   └── mbtiCalculator.ts
├── App.tsx
└── main.tsx
```

## 4. Data Models

### 4.1 MBTI Question

```typescript
interface Question {
  id: number;
  dimension: 'IE' | 'NS' | 'TF' | 'JP'; // MBTI dimension
  text: string;
  optionA: {
    text: string;
   倾向: 'I' | 'E' | 'N' | 'S' | 'T' | 'F' | 'J' | 'P';
  };
  optionB: {
    text: string;
   倾向: 'I' | 'E' | 'N' | 'S' | 'T' | 'F' | 'J' | 'P';
  };
}
```

### 4.2 Character

```typescript
interface Character {
  mbtiType: string;
  name: string;
  title: string;
  faction: string;
  source: string;
  description: string;
  traits: string[];
  imageUrl: string;
}
```

### 4.3 Test State

```typescript
interface TestState {
  currentPhase: 'landing' | 'test' | 'results';
  currentQuestionIndex: number;
  answers: Record<number, 'A' | 'B'>;
  mbtiResult: string | null;
  startTest: () => void;
  answerQuestion: (questionId: number, answer: 'A' | 'B') => void;
  nextQuestion: () => void;
  prevQuestion: () => void;
  calculateResults: () => void;
  resetTest: () => void;
}
```

## 5. Route Definitions

No routing required - single page with state-based phase switching:

| Phase | Component | Purpose |
|-------|-----------|---------|
| landing | Landing | Introduction and start |
| test | Test | Questions and answers |
| results | Results | Character reveal |

## 6. MBTI Calculation Logic

The test uses 4 dimensions with 4 questions each:

1. **IE (Introvert/Extravert)**: 4 questions
2. **NS (Intuition/Sensing)**: 4 questions  
3. **TF (Thinking/Feeling)**: 4 questions
4. **JP (Judging/Perceiving)**: 4 questions

Each answer contributes to one side of the dimension. Final MBTI type is the combination of the dominant preference for each dimension.

## 7. Character Data

Include 16 unique Warhammer 40k characters matching all MBTI types:

### Primarchs (16 characters)

| Type | Character | Faction | Key Traits |
|------|-----------|---------|------------|
| INTJ | Roboute Guilliman | Ultramarines | Strategic, logical, determined |
| INTP | Corvus Corax | Raven Guard | Analytical, secretive, freedom-seeking |
| ENTJ | Rogal Dorn | Imperial Fists | Commanding, resolute, duty-bound |
| ENTP | Fulgrim | Emperor's Children | Innovative, ambitious, perfectionist |
| INFJ | Leman Russ | Space Wolves | Protective, instinctive, loyal |
| INFP | Magnus the Red | Thousand Sons | Philosophical, powerful, prideful |
| ENFJ | Sanguinius | Blood Angels | Charismatic, noble, prophetic |
| ENFP | Lion El'Jonson | Dark Angels | Bold, conflicted, honorable |
| ISTJ | Vulkan | Salamanders | Steadfast, craftsman, protective |
| ISFJ | Ferrus Manus | Iron Hands | Determined, strong, resolute |
| ESTJ | Perturabo | Iron Warriors | Organized, tactical, bitter |
| ESFJ | Roboute Guilliman | Ultramarines | Nurturing, organized, practical |
| ISTP | Jaghatai Khan | White Scars | Independent, swift, thoughtful |
| ISFP | Sanguinius | Blood Angels | Artistic, graceful, peace-loving |
| ESTP | Leman Russ | Space Wolves | Bold, action-oriented, instinctive |
| ESFP | Fulgrim | Emperor's Children | Creative, passionate, aesthetic |

## 8. Performance Requirements

- Initial load: < 2 seconds
- Smooth 60fps animations
- Mobile-friendly (iOS Safari, Android Chrome)
- No external API dependencies
- Total bundle size: < 500KB gzipped

## 9. Accessibility

- Semantic HTML structure
- ARIA labels for interactive elements
- Keyboard navigation support
- Sufficient color contrast (WCAG AA)
- Focus visible states
- Screen reader friendly content
