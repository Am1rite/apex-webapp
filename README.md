# APEX (Advanced Planning and Execution System)

APEX is a personal planner and productivity tracker webapp aimed at students and similar audiences.

Live site: https://apex-webapp-nine.vercel.app/
Course: BIT 293, Group 3

## Rules for this project

- All code is written by team members. No AI-generated code.
- run `npm run build` before opening a pull request.
- Colours, fonts and sizes come from src/styles/tokens.css only.

## Tools Used

- React
- Vite
- JavaScript
- CSS
- GitHub
- Vercel

## Getting started

Needed first: Node.js LTS, Git, VS Code

1. To clone the repo, use `git clone https://github.com/Am1rite/apex-webapp`
2. Install the Node modules with `npm install` after cloning
3. Start the app with `npm run dev`
4. Check the build with `npm run build`. Make sure it runs successfully before making a pull request.

## How to work on a task

1. Pick an issue from the project board and assign it to yourself.
2. Make a branch named after the task.
3. Commit small changes with a clear message.
4. Run the build command first, then push and open a pull request.
5. Say who must review it before merging, and that you write "Closes #number" in the description.

## Folder structure

1. `docs`: project documents
   - `data-format.md`: markdown file that defines rules, layout, and data types used to store and parse site data
2. `public`: files served directly on the website
   - `favicon.svg`: browser tab icon
   - `icons.svg` : sprite sheet for site icons
3. `src`: souce code 1. `styles`: shared styling data - `tokens.css`: contains all styling variables that must be used - `main.jsx`: entry point that starts the app - `App.jsx`: top-level component - `index.css`: base page styles
   **Root**:

- Config files (`package.json, vite.config.js, eslint.config.js, .gitignore`): control packages, building, code checks and ignored files. Don't change them unless necessary.
- `index.html`: the page the app loads into. Main.jsx attaches the app to it.
- `README.md`: the project info file. The file you are reading.

## Documents

- Data format: `docs/data-format.md`
- Design: Visit [this Figma protoype](https://www.figma.com/proto/1ILvVE78OBwFtfHob4OWJf/APEX---CAPSTONE-UI-UX-WIREFRAME-PROJECT?node-id=1-3&viewport=350%2C270%2C0.43&t=Wh09X6WUwm2iECFe-1&scaling=contain&content-scaling=responsive&starting-point-node-id=1%3A3&page-id=0%3A1&hide-ui=1) to view the design of the site so far.
  All other documents are on the group's Microsoft Teams.

## Team and roles

- Kweku Kumah HACKMAN (`@Am1rite`) - Project Manager:
  Tracks the project timeline, clears obstacles, determines feature scope, and manages the GitHub repository.

- Clifford BONSU (`@cliff109`) - DevOps Engineer:
  Links the GitHub repository to web hosting, maintains automatic updates, and tests the live URL across devices.

- Kingsley ADU (`@Leysil`) - Backend Developer:
  Designs database tables, writes CRUD logic, and ensures database security.

- Paul Kuffour MARFO (`@this guy doesn't have github oh my god`) - Full-Stack Developer:
  Connects the frontend UI to backend storage, implements web push notifications, and implements app integration.

- Eric Ambrose ASARE (`@hEllCaT728`) & Abdul-Hakeem MOHAMMED (`@mohakeem433-lgtm`)- UI/UX Designers:
  Draws screen mock-ups, selects the visual style, and designs user screen flows.

- Abdul-Aziz ALHASSAN (`@aaalhassan15`) & Miracle Kekeli Kofi TAY (`@kl-tay`) - Frontend Developers:
  Build the core React application, code interactive UI areas, and handle mobile design.

- Williams Oware OSEI (`@williamsowareosei`) & Vicentia Akua Nkumah ABANKWAH (`@this girl doesn't have github oh my god`) - QA Engineers:
  Tests features, writes clear bug reports, and verifies bug fixes.

## Common problems

- If Windows PowerShell gives you a `Running scripts is disabled on this system` error when using npm, run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` to allow your computer to run scripts.

## Sources and attributions
