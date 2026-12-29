

# Kanban for macOS | Task Manager, Project Planner & Calendar

**A simple, minimalist Kanban board and productivity app for macOS. Organize tasks, manage projects, plan your schedule, and stay focused with an all-in-one desktop task manager.**

![Kanban App Banner](assets/github-banner.png)

Kanban is a lightweight desktop productivity app built with Electron that brings **task management, project organization, Kanban boards, and calendar planning** together in one clean workspace.

Whether you're organizing daily tasks, tracking projects, planning deadlines, or managing your personal workflow, Kanban helps you stay organized without unnecessary complexity.

## ✨ Features

- **Kanban Board:** Visually organize tasks across columns and track progress through your workflow.
- **Task Management:** Create, edit, organize, and manage tasks in one place.
- **Calendar View:** Plan your schedule, manage events, and keep track of important dates.
- **Search & Filters:** Quickly find tasks and filter your workspace.
- **Customizable Themes:** Personalize the app's appearance.
- **Local Data:** Keep your workspace and information available on your device.
- **Backup & Restore:** Export your data and restore your workspace when needed.
- **Desktop App:** A dedicated macOS productivity experience powered by Electron.

## 🖥️ Screenshots

See how Kanban helps organize projects, tasks, and schedules.

| Kanban Board | Calendar View |
|---|---|
| Add board screenshot here | Add calendar screenshot here |

## 📥 Download & Installation

### macOS

1. Visit the [Kanban Releases page](https://github.com/GamerDAC/kanban/releases).
2. Download the latest macOS `.zip` release.
3. Extract the downloaded ZIP file.
4. Move **Kanban.app** into your Applications folder.
5. Open Kanban from Applications.

**Note:** If macOS blocks the app because it is not signed or notarized, you may need to approve it under **System Settings → Privacy & Security**. Only proceed if you trust the release source.

## 🛠️ Development

Kanban is built with Electron and Node.js.

### Requirements

- Node.js
- npm
- macOS for building and testing the Mac application

### Run locally

Clone the repository:

```bash
git clone https://github.com/GamerDAC/kanban.git
cd kanban
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm start
```

### Build for macOS Apple Silicon

```bash
npm install
npx electron-forge make --arch=arm64
```

Build output is generated in the `out/make` directory.

## 🔐 Privacy & Data

Kanban is designed to provide a straightforward workspace for managing personal tasks and projects.

The app's data storage and authentication features depend on the current application configuration. Check the release documentation for details about data handling and any external services.

## 🤝 Contributing

Have an idea, suggestion, or found a bug?

Contributions and feedback are welcome. Please [open an issue](https://github.com/GamerDAC/kanban/issues) to report a problem or suggest an improvement.

---

**Kanban**  
*Organize your work. Keep your focus.*

