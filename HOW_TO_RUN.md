# How to Run EMBER in VS Code (Windows)

EMBER is a 3D multi-agent simulation of urban fire emergency response.

## 1. Install the requirements (once)

| Tool | Link |
|---|---|
| VS Code | https://code.visualstudio.com |
| Git | https://git-scm.com/download/win |
| Node.js LTS (18 or later) | https://nodejs.org |

Restart VS Code after installing. Check the installation in the terminal (``Ctrl + ` ``):

```powershell
git --version
node --version
npm --version
```

## 2. Get the project

```powershell
cd "$HOME\Documents"    # or any folder where you want to keep the project
git clone https://github.com/rameen57/ember.git
cd ember
code -r .
```

If you already have the folder, use **File > Open Folder** and select `ember` (the folder containing `package.json`).

## 3. Install and run

```powershell
npm install
npm run dev
```

Open http://localhost:3000 in Chrome or Edge. Keep the terminal open while using the app. Press `Ctrl + C` to stop it.

`npm install` is needed only the first time.

## 4. Use the simulation

1. Choose the number of agents, the load and the seed in the bottom bar.
2. Click **Start** (or press `Space`).
3. Drag to rotate the city and scroll to zoom.
4. Click an agent or emergency marker to see its details.
5. Try **+ Emergency**, **Block road**, **Fail agent** and **Recover**.
6. Click **Experiments...** to run trials, or **Export** to download the results.

## 5. Other commands

| Command | What it does |
|---|---|
| `npm test` | Runs the automated tests |
| `npm run experiments` | Runs the experiments and rewrites the `results` folder |
| `npm run build` | Creates a production build in `dist` |
| `npm run preview` | Serves that build on port 3000 |

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| "Running scripts is disabled on this system" | Use `npm.cmd` instead of `npm` |
| `git` or `npm` is not recognized | Restart VS Code, or reinstall the tool |
| `package.json` not found | Run `cd ember` first |
| `EPERM` error or very slow install | Pause OneDrive syncing, or move the project to `C:\Projects` |
| Port 3000 is busy | Open the address shown in the terminal |
| Blank or slow 3D view | Turn on hardware acceleration in the browser settings |
