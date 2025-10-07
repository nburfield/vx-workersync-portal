# WorkerSync Portal - Admin Dashboard

A modern React admin dashboard built with Vite, Tailwind CSS, and TanStack Table.

## Features

- 🎨 Modern UI with Tailwind CSS
- 📊 Interactive data tables with TanStack Table
- 🧭 Sidebar navigation with React Router
- 📱 Responsive design
- 🎯 TypeScript-ready structure
- 🔧 Customizable components

## Tech Stack

- **React 19** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **TanStack Table** - Data tables
- **React Router** - Navigation
- **Lucide React** - Icons

## Project Structure

```
src/
├── components/
│   ├── ui/                 # Reusable UI components
│   │   ├── Button.jsx
│   │   ├── Card.jsx
│   │   └── DataTable.jsx
│   └── layout/             # Layout components
│       ├── Layout.jsx
│       ├── Header.jsx
│       └── Sidebar.jsx
├── pages/                  # Page components
│   ├── Dashboard.jsx
│   ├── Users.jsx
│   ├── Analytics.jsx
│   ├── Reports.jsx
│   └── Settings.jsx
├── hooks/                  # Custom React hooks
├── utils/                  # Utility functions
│   └── cn.js
├── services/               # API services
├── types/                  # TypeScript type definitions
└── constants/              # App constants
```

## Environment Setup

This project requires Node.js and npm. If you don't have Node.js installed, we recommend using NVM (Node Version Manager) to manage your Node.js installation.

### Prerequisites

- A Unix-like operating system (Linux, macOS, or WSL on Windows)
- Git (for cloning the repository)
- curl or wget (for downloading NVM)

### Installing Node.js with NVM

1. **Install NVM** (if not already installed):
   ```bash
   # Using curl
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
   
   # Or using wget
   wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
   ```

2. **Reload your shell configuration**:
   ```bash
   source ~/.bashrc
   # or
   source ~/.zshrc
   ```

3. **Verify NVM installation**:
   ```bash
   nvm --version
   ```

4. **Install and use the recommended Node.js version**:
   ```bash
   # Install Node.js v22.12.0 (current project version)
   nvm install 22.12.0
   
   # Use this version
   nvm use 22.12.0
   
   # Set as default (optional)
   nvm alias default 22.12.0
   ```

5. **Verify Node.js and npm installation**:
   ```bash
   node --version  # Should show v22.12.0
   npm --version   # Should show 11.5.2 or compatible
   ```

### Alternative: Direct Node.js Installation

If you prefer not to use NVM, you can install Node.js directly:

- **Linux**: Use your package manager (apt, yum, pacman, etc.)
- **macOS**: Use Homebrew (`brew install node`)
- **Windows**: Download from [nodejs.org](https://nodejs.org/)

**Note**: Ensure you have Node.js v22.12.0 or compatible and npm v11.5.2 or compatible.

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser and navigate to `http://localhost:8069`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Dashboard Features

### Overview Cards
- Total Users
- Active Sessions
- Pending Tasks
- Completed Tasks

### Data Table
- Sortable columns
- Search functionality
- Pagination
- Responsive design
- User management actions

## Customization

The dashboard is built with a modular component system, making it easy to customize:

- **Colors**: Modify the color palette in `tailwind.config.js`
- **Components**: Update UI components in `src/components/ui/`
- **Layout**: Customize the layout in `src/components/layout/`
- **Pages**: Add new pages in `src/pages/`

## License

MIT License