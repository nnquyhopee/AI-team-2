# Wireframe Design Plan - Smart Nutrition Assistant

**Created**: 2026-01-03
**Status**: Plan Complete - Ready for Implementation
**Fidelity**: Mid-fidelity (detailed)
**Approach**: Screen-by-screen flow
**Priority**: Full coverage (all modules)

---

## Quick Links

- **[Main Plan](./plan.md)** - Comprehensive wireframe planning document
- **[Research Report](./research/260103-1635-mobile-wireframing-best-practices.md)** - Mobile wireframing best practices (2025-2026)

---

## Plan Overview

Comprehensive mid-fidelity wireframe plan for Smart Nutrition Assistant mobile app (Flutter/iOS/Android) covering 40+ screens across 4 priority modules.

### Scope
- **Onboarding & Authentication**: 8 screens
- **Core Discovery & Navigation**: 12 screens
- **Behavioral AI & Learning**: 8 screens
- **Monetization & Subscriptions**: 6 screens
- **Pro/Advanced Features**: 6 screens

**Total**: 40 screens (Must: 24, Should: 13, Nice: 3)

### User Preferences
Based on user input:
- **Fidelity Level**: Mid-fidelity (detailed layouts, component states, annotations)
- **Priority Modules**: All modules selected (core journey, AI interactions, monetization, pro features)
- **Approach**: Screen-by-screen flow following user journeys

---

## Key Deliverables

### 1. Design System Foundation
- 8pt grid system
- Typography scale (5 sizes)
- Component library (Atoms → Molecules → Organisms)
- Spacing system (8, 16, 24, 32, 48, 64px)
- Color strategy (grayscale + accent)

### 2. User Flows
- Onboarding (first-time user)
- Restaurant discovery (main use case)
- Allergen detection (behavioral learning)
- Subscription upgrade
- Post-workout recommendations

### 3. Navigation Pattern
- Bottom tab bar (4 tabs: Discover, Saved, Health, Profile)
- Platform-adaptive (iOS/Android)
- Tablet-responsive (navigation rail)

### 4. Wireframe Specifications
- Mid-fidelity layouts
- Component states (default, hover, active, disabled, loading, error)
- Interaction annotations
- Accessibility specs
- Edge case handling

---

## Implementation Phases

### Phase 1: Foundation (Week 1)
- Design system setup
- Component library
- Onboarding flow (8 screens)
- Core discovery screens (5 screens)

### Phase 2: Core Flows (Week 2)
- Discovery module (12 screens total)
- Behavioral AI module (8 screens)
- User flow diagrams

### Phase 3: Monetization & Advanced (Week 3)
- Subscription flow (6 screens)
- Pro features (6 screens)
- Interactive prototype

### Phase 4: Polish & Handoff (Week 4)
- Refinement
- Developer documentation
- Asset exports
- Dev team walkthrough

---

## Research Insights

### Key Findings (2025-2026)
1. **Platform patterns**: iOS bottom tabs vs Material Design bottom nav
2. **Component approach**: Atomic Design (Atoms → Molecules → Organisms)
3. **Accessibility**: Build in from wireframe stage (not afterthought)
4. **Responsive**: Multi-device support (phone, tablet, landscape)
5. **Figma-first**: Auto Layout, Variables, Dev Mode for handoff

### Recommended Tools
- **Primary**: Figma (design system + collaboration)
- **Dev Handoff**: Figma Dev Mode + design tokens JSON
- **Documentation**: Widgetbook (Flutter visual catalog)

### Mobile UX Patterns
- Permission timing (value first, progressive disclosure)
- Dual-view toggle (map/list)
- Skeleton screens (loading states)
- Micro-interactions (swipe, tap, long-press)
- Empty states (actionable guidance)

---

## Success Criteria

### Functional
- [ ] 40 priority screens wireframed
- [ ] 5 primary user flows documented
- [ ] Design system component library
- [ ] Developer handoff docs complete

### Quality
- [ ] Design system consistency
- [ ] Accessibility compliance (WCAG AA)
- [ ] Platform guidelines adherence
- [ ] Technical feasibility (Flutter)

### Timeline
- [ ] Phase 1 complete (Week 1)
- [ ] Phase 2 complete (Week 2)
- [ ] Phase 3 complete (Week 3)
- [ ] Phase 4 complete (Week 4)

---

## Next Steps

### Immediate (Post-Plan)
1. Set up Figma workspace
2. Build design system foundation
3. Begin Phase 1 wireframing
4. Schedule review checkpoints
5. Coordinate with dev team

### Open Questions
1. Tablet support inclusion?
2. WCAG AA vs AAA compliance?
3. Animation detail level?
4. Component naming convention?
5. Wireframe version control?

---

## Directory Structure

```
plans/2026-01-03-wireframe-design/
├── README.md (this file)
├── plan.md (main planning document)
├── research/
│   └── 260103-1635-mobile-wireframing-best-practices.md
├── reports/ (future progress reports)
└── scout/ (future scout reports if needed)
```

---

**Plan Status**: ✅ Complete
**Research Status**: ✅ Complete
**Implementation Status**: ⏳ Not started
**Active Plan**: Yes (set via set-active-plan.cjs)

