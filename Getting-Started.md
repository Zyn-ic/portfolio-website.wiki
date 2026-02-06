# Getting Started

Follow these steps to set up the portfolio project on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:
- **Git**: [Download Git](https://git-scm.com/)
- **Node.js**: [Download Node.js](https://nodejs.org/) (Version 18 or higher recommended)
- **Bun**: This project uses Bun as the package manager.
  ```bash
  # Install Bun on macOS/Linux/WSL
  curl -fsSL https://bun.sh/install | bash

  # Windows users can use npm to install global packages if preferred, 
  # or follow the specific Windows installation guide for Bun.
  ```

## Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/portfolio-website.git
   cd portfolio-website
   ```

2. **Install Dependencies**
   ```bash
   bun install
   ```

## Running Development Server

Start the local development server to preview your changes in real-time.

```bash
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result. The page auto-updates as you edit the file.

## Build for Production

To create an optimized static build of the application:

```bash
bun run build
```

The output will be generated in the `out/` directory, ready for deployment.
