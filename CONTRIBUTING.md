## ⚠️ IMPORTANT: WE DO NOT ACCEPT VULNERABILITY FIXES FOR CUSTOM ADDONS

# Contributing to SNTE

Thank you for contributing to SNTE. All contributions should be clear, focused, and follow the guidelines below.

## Branches and scope

- Never make changes directly on the main branch (`main`).
- Create a dedicated branch for your work before you start.
- One feature per branch. Keep each branch and pull request focused on a single objective; separate unrelated features.
- Use a descriptive branch name, such as `feature/feature-name` or `fix/issue-description`.


## Lua code quality

- Follow the formatting conventions and **[glualint](https://github.com/FPtje/GLuaFixer)** rules.
- Run glualint on modified Lua files before opening a pull request, and address relevant errors and warnings.
- Follow the style of the surrounding code and limit changes to what is needed for the branch's objective.
- Use descriptive names and the prefix corresponding to each variable's type:

| Prefix | Type | Example |
| --- | --- | --- |
| `s` | String | `sName` |
| `a` | Array, especially when the element type is unspecified | `aEntries` |
| `t` | table | `tConfig` |
| `o` | Object | `oPlayer` |
| `m` | Matrix | `mTransform` |
| `vec` | Position / vector (`Vector`) | `vecPosition` |
| `ang` | Angle | `angDirection` |
| `i` | Integer | `iCount` |
| `f` | Float | `fDelay` |
| `b` | Boolean | `bEnabled` |

Choose the rest of the name to describe the variable's purpose, and keep the prefix consistent throughout its scope. Do not use a prefix that does not match the variable's type.

## Pull requests

Open a pull request from your dedicated branch to the main branch. Its description must formally and clearly explain the proposal so it can be understood and reviewed without assumptions. Include:

- **Context and objective:** The problem or need addressed by the change.
- **Changes:** What was changed and, where relevant, important design decisions.
- **Validation:** Checks and tests performed, including the glualint result for the relevant Lua files. Clearly mention any checks that could not be performed.
- **Game version:** The Garry's Mod version used to test the change, as shown in the F10 console. If you could not test it in-game, state that explicitly.
- **Impact:** Any behavior changes, incompatibilities, or required configuration.
- **References:** Related issues or discussions, if applicable.

Keep each pull request limited to the objective of its branch. Do not include unrelated changes; submit them in a separate branch and pull request.
