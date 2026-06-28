## Document

- To know product design requirements, you can refer to the PRD document. see "/.trae/documents/PRD-Running-Event-Ticketing.md"
- To know Technical document, you can refer to the Technical Architecture document. see "/.trae/documents/TECH-ARCH-Running-Event-Ticketing.md"
- For UI, use React Spectrum as highest priority UI library. If a component is not available in React Spectrum, use the shadcn UI library instead.
- use pnpm instead of npm
- components will be located in the "src/components" directory, separated by feature and role, for example, admin components located in the "src/components/admin" directory, for general components located in the "src/components/" directory
- use Tailwind numeric spacing values (e.g., `gap-6`, `p-3`) instead of size-name tokens (`gap-md`, `p-sm`) — size-name tokens are not valid Tailwind CSS classes
- follow /DESIGN.md for design guidelines and component design decisions
