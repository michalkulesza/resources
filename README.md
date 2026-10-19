# resources

Portable engineering guidelines and shared tooling configs for my projects. Drop them into a new repository so people and AI coding assistants follow the same rules from day one.

## Contents

| File                                                                                   | What it covers                                                                       |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [ml-guidelines/general.md](ml-guidelines/general.md)                                   | General engineering rules for AI/ML coding assistants, meant as `AGENTS.md` or `CLAUDE.md` |
| [ml-guidelines/typescript-react-guidelines.md](ml-guidelines/typescript-react-guidelines.md) | Defaults for readable, predictable React apps in strict TypeScript                   |
| [ml-guidelines/documentation.md](ml-guidelines/documentation.md)                       | How to structure project documentation by reader question                            |
| [ml-guidelines/readme.md](ml-guidelines/readme.md)                                     | How to write a README, plus a worked recipe for one project                          |
| [eslint.config.js](eslint.config.js)                                                   | ESLint flat config: TypeScript, React Hooks, React Refresh and Prettier              |
| [.prettierrc](.prettierrc)                                                             | Prettier formatting settings                                                         |
| [tsconfig.json](tsconfig.json)                                                         | Strict TypeScript config for a Vite + React app (`src/`, bundler resolution, no emit) |

## Usage

1. Clone the repository:

   ```bash
   git clone git@github.com:michalkulesza/resources.git
   ```

2. Link the general guidelines into your project as its assistant instruction file:

   ```bash
   ln -s /path/to/resources/ml-guidelines/general.md AGENTS.md
   ```

3. Copy the guideline files that match your stack (for example `typescript-react-guidelines.md`) and fill in their **Project decisions** section.

4. Copy `eslint.config.js`, `.prettierrc` and `tsconfig.json` into the project root, then install the packages the ESLint config imports:

   ```bash
   pnpm add -D eslint @eslint/js typescript typescript-eslint eslint-plugin-react-hooks eslint-plugin-react-refresh eslint-config-prettier eslint-plugin-prettier prettier
   ```

Repository-specific instructions always win over these defaults when they conflict.

## License

<!-- TODO: no LICENSE file yet. Add one and name it here. -->
