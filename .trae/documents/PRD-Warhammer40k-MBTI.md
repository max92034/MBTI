# Warhammer 40k MBTI Character Test - Product Requirements Document

## 1. Product Overview

An immersive MBTI personality test webpage themed around Warhammer 40,000 characters from novels and games. Users answer personality-based questions and discover which iconic Warhammer 40k character matches their personality type. The experience should feel like entering a grimdark science-fiction universe, with dark aesthetics, dramatic visuals, and lore-rich content.

- **Main Purpose**: Provide an engaging personality quiz that matches users with Warhammer 40k characters
- **Target Users**: Warhammer fans, sci-fi enthusiasts, personality quiz lovers, gaming community
- **Market Value**: Combines the popularity of MBTI tests with the passionate Warhammer 40k fanbase

## 2. Core Features

### 2.1 User Roles

| Role | Access Method | Core Permissions |
|------|--------------|------------------|
| Anonymous User | Direct page access | Take test, view results, share results |

### 2.2 Feature Module

Single-page application with three main sections:

1. **Landing/Introduction Page**: Atmospheric hero section, test introduction, start button
2. **Test Questions Page**: Interactive MBTI questions with progress indicator
3. **Results Page**: Character reveal with detailed personality match, share functionality

### 2.3 Page Details

| Page Name | Module Name | Feature Description |
|-----------|-------------|---------------------|
| Landing | Hero Section | Full-screen atmospheric design with Warhammer 40k visual elements |
| Landing | Introduction | Brief lore-inspired description of the test |
| Landing | Start Button | Dramatic CTA to begin the test |
| Test | Question Cards | 16 MBTI questions with 2 answer options each |
| Test | Progress Bar | Visual indicator of test completion |
| Test | Navigation | Previous/Next question controls |
| Results | Character Card | Reveal of matched character with image |
| Results | Type Breakdown | MBTI type explanation and trait matching |
| Results | Share Section | Copy/share results functionality |
| Results | Retake Button | Option to restart the test |

## 3. Core Process

User journey through the application:

```mermaid
graph TD
    A[Landing Page] --> B{Click Start Test}
    B --> C[Question 1]
    C --> D{Answer Question}
    D --> E{More Questions?}
    E -->|Yes| F[Next Question]
    F --> D
    E -->|No| G[Calculate Results]
    G --> H[Display Character Result]
    H --> I{Share or Retake?}
    I -->|Share| J[Copy Results]
    I -->|Retake| C
```

## 4. Warhammer 40k Character Mapping

### 4.1 MBTI to Character Mapping

| MBTI Type | Character Name | Source |
|-----------|----------------|--------|
| INTJ | Roboute Guilliman | Primarch, Ultramarines |
| INTP | Corvus Corax | Primarch, Raven Guard |
| ENTJ | Rogal Dorn | Primarch, Imperial Fists |
| ENTP | Fulgrim | Primarch, Emperor's Children |
| INFJ | Leman Russ | Primarch, Space Wolves |
| INFP | Magnus the Red | Primarch, Thousand Sons |
| ENFJ | Sanguinius | Primarch, Blood Angels |
| ENFP | Lion El'Jonson | Primarch, Dark Angels |
| ISTJ | Vulkan | Primarch, Salamanders |
| ISFJ | Ferrus Manus | Primarch, Iron Hands |
| ESTJ | Rogal Dorn | Primarch, Imperial Fists |
| ESFJ | Roboute Guilliman | Primarch, Ultramarines |
| ISTP | Corvus Corax | Primarch, Raven Guard |
| ISFP | Sanguinius | Primarch, Blood Angels |
| ESTP | Leman Russ | Primarch, Space Wolves |
| ESFP | Fulgrim | Primarch, Emperor's Children |

## 5. User Interface Design

### 5.1 Design Style

- **Theme**: Dark gothic sci-fi, grimdark atmosphere
- **Primary Colors**: 
  - Background: Deep black (#0a0a0a) to charcoal (#1a1a1a)
  - Accent: Blood red (#8b0000), Imperial gold (#c9a227)
  - Text: Bone white (#e8e4d9), Ash grey (#9a9590)
- **Secondary Colors**:
  - Chaos purple (#4a0080)
  - Mechanicus orange (#ff6600)
  - Adeptus blue (#1a3a5c)
- **Button Style**: Sharp edges with subtle glow effects, metallic textures
- **Typography**:
  - Headlines: Cinzel (serif, imperial feel) or Cinzel Decorative
  - Body: Raleway or similar clean sans-serif
  - Accent: Orbitron for sci-fi elements
- **Layout Style**: Centered card-based design with dramatic spacing, full-screen sections
- **Visual Effects**: Subtle particle effects, scanline overlays, vignette effects

### 5.2 Page Design Overview

| Page Name | Module Name | UI Elements |
|-----------|-------------|-------------|
| Landing | Hero | Full-viewport with subtle animated background, centered title with glow effect |
| Landing | Intro | Card container with parchment texture, centered text |
| Landing | CTA | Large metallic button with hover glow |
| Test | Question | Centered card with question text, two answer buttons side by side |
| Test | Progress | Thin progress bar at top with percentage |
| Results | Character | Large character image/illustration, name and title prominently displayed |
| Results | Details | Two-column layout: left for character description, right for MBTI breakdown |
| Results | Actions | Share button and retake button at bottom |

### 5.3 Responsiveness

- **Desktop-first design** (primary target)
- Tablet: Stack two-column layouts
- Mobile: Single column, full-width cards, touch-optimized buttons (min 44px tap targets)

### 5.4 Atmospheric Effects

- CSS-based starfield/particle background
- Scanline overlay effect (subtle)
- Vignette around screen edges
- Glitch/corruption effects on transitions (optional)
- Ambient glow around interactive elements

## 6. Technical Constraints

- Single-page application (no routing required for MVP)
- Mobile responsive
- No backend required (all logic client-side)
- Smooth animations and transitions
- Accessible color contrast ratios
- Fast initial load time
