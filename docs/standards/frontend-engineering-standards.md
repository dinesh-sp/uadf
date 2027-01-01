# Frontend Engineering Standards

**Phase 5:** Beta evaluates appropriate framework-specific practices for frontend applications. Select components according to actual project needs.

## Technology Evaluation (Examples)

### React + TypeScript
- Feature-based component architecture (colocate components, hooks, types, tests)
- Reusable components (compound components, render props, custom hooks)
- Type-safe interfaces (strict TypeScript, Zod for runtime validation)
- UI library: MUI, Radix UI + Tailwind, shadcn/ui, or Chakra UI
- Data fetching: RTK Query, TanStack Query (React Query), SWR, or Apollo
- State management: Redux Toolkit, Zustand, Jotai, or Context API (avoid over-engineering)
- Forms: React Hook Form + Zod, or TanStack Form
- Validation: Zod (schema-first, inferred types)
- Routing: React Router v6+, TanStack Router, or Next.js App Router
- Authentication integration (next-auth, clerk, custom JWT handling)
- API client organization (generated from OpenAPI, or typed fetch wrappers)
- Centralized API error handling (interceptors, error boundaries)
- Error boundaries (class components or react-error-boundary)
- Theme and design tokens (CSS variables, Tailwind config, Theme UI)
- Responsive design (mobile-first, container queries)
- Accessibility (WCAG 2.1 AA, semantic HTML, ARIA when needed, testing with axe)
- Performance optimization (code splitting, lazy loading, memoization, virtualization)
- Code splitting (route-based, component-based, dynamic imports)
- Component and integration testing (Vitest + React Testing Library, Playwright)
- ESLint and formatting standards (ESLint + Prettier, TypeScript ESLint, import sorting)

### Vue 3 + TypeScript
- Composition API with `<script setup>`
- Feature-based component structure
- Type-safe props/emits (defineProps, defineEmits with types)
- UI library: PrimeVue, Vuetify, or headless + Tailwind
- Data fetching: Pinia + TanStack Query, or useFetch
- State management: Pinia (preferred), or composables
- Forms: VeeValidate + Zod, or FormKit
- Validation: Zod
- Routing: Vue Router 4
- Authentication integration
- API client: typed fetch, or generated from OpenAPI
- Centralized error handling
- Error handling (errorCaptured, global handlers)
- Theme/design tokens (CSS variables, UnoCSS/Tailwind)
- Responsive design
- Accessibility
- Performance (lazy components, defineAsyncComponent, Vite code splitting)
- Testing (Vitest + Vue Test Utils, Playwright)
- ESLint + Prettier + Vue ESLint

### Svelte 5 + TypeScript
- Runes-based reactivity
- Feature-based structure
- UI library: shadcn-svelte, Flowbite, or custom + Tailwind
- Data fetching: TanStack Query, or native fetch + stores
- State management: Svelte 5 runes, or Svelte stores
- Forms: Superforms + Zod, or Felte
- Validation: Zod
- Routing: SvelteKit (file-based)
- Authentication integration
- API client: generated or typed
- Error handling (error boundaries, +error.svelte)
- Theme/tokens (Tailwind, CSS variables)
- Responsive, accessible
- Performance (granular reactivity, no VDOM)
- Testing (Vitest + Svelte Testing Library, Playwright)
- ESLint + Prettier + Svelte ESLint

## General Principles (Apply to All Frontends)
- **Type safety end-to-end:** Share types between backend and frontend (OpenAPI → TypeScript, tRPC, or manual sync)
- **Component-driven:** Build reusable, composable, accessible components
- **State minimalism:** Prefer server state (TanStack Query) over client state; avoid global state unless necessary
- **Performance budgets:** Set and enforce bundle size, Core Web Vitals targets
- **Accessibility by default:** Semantic HTML, keyboard navigation, focus management, color contrast
- **Testing pyramid:** Unit for logic, integration for components, E2E for critical flows
- **Developer experience:** Fast HMR, type checking on save, linting on commit