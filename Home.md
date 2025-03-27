# Arkyt CLI Wiki

## Overview
**Arkyt** is a command-line tool for scaffolding Flutter projects efficiently. It automates project setup, applies custom templates, and provides a structured approach to Flutter development. This version is designed with a modular architecture, allowing for future expansion to support other frameworks such as Go or Express.

## Table of Contents
- [[Folder Structure](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#folder-structure)](#folder-structure)
  - [[cmd/](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#cmd)](#cmd)
  - [[internal/](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#internal)](#internal)
  - [[pkg/](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#pkg)](#pkg)
  - [[templates/](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#templates)](#templates)
- [[Features](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#features)](#features)
- [[Installation](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#installation)](#installation)
- [[Usage](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#usage)](#usage)
  - [[Create a Flutter Project](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#create-a-flutter-project)](#create-a-flutter-project)
  - [[List Available Templates](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#list-available-templates)](#list-available-templates)
  - [[Customize a Project](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#customize-a-project)](#customize-a-project)
- [[Contributing](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#contributing)](#contributing)
- [[License](https://chatgpt.com/c/67e59c6f-f620-8000-b6ae-1e6ae6dd8951#license)](#license)

## Folder Structure

```
arkyt/
├── cmd/                  # CLI command definitions
│   ├── root.go           # Main CLI entry point (`arkyt` command)
│   ├── create.go         # Handles project creation (`arkyt create`)
│   ├── flutter.go        # Handles Flutter-specific project creation (`arkyt create flutter-app`)
│   ├── list.go           # Lists available templates or configurations (`arkyt list`) [Future]
│   ├── customize.go      # Allows customization of templates (`arkyt customize`) [Future]
├── internal/             # Core business logic (separate from CLI handling)
│   ├── scaffold/         # Handles project scaffolding
│   │   ├── flutter/      # Contains Flutter-specific scaffolding logic
│   │   │   ├── template/ # Stores Flutter project templates
│   │   │   ├── modify.go # Modifies project structure or files as needed
│   │   │   ├── setup.go  # Handles project setup (dependencies, config files, etc.)
│   ├── utils.go          # General utility functions (e.g., logging, error handling)
├── pkg/                  # Reusable components and utilities
│   ├── executor/         # Runs commands like `flutter create`
│   ├── files/            # Handles file operations (copy, modify, delete)
│   ├── config/           # Loads and manages configuration settings
│   ├── logger/           # Logging utility for structured logging
├── templates/            # Customizable project templates
│   ├── flutter/          # Contains base template modifications for Flutter projects
├── go.mod                # Go module file
├── main.go               # CLI entry point, initializes commands
├── README.md             # Documentation for the project
```

### cmd/
Contains all command-line interface (CLI) commands that Arkyt supports.
- **root.go**: The base CLI command that initializes the tool.
- **create.go**: Handles the `arkyt create` command, used to generate new projects.
- **flutter.go**: Specifically manages the creation of Flutter projects.
- **list.go**: (Future) Lists available templates or project types.
- **customize.go**: (Future) Allows modifying or customizing generated projects.

### internal/
Holds core application logic that is separated from the CLI command handlers.
- **scaffold/**: Manages project scaffolding.
  - **flutter/**: Handles Flutter-specific logic, including:
    - **template/**: Contains pre-built templates for Flutter projects.
    - **modify.go**: Applies modifications to generated Flutter projects.
    - **setup.go**: Automates project setup (dependencies, initial configurations, etc.).
- **utils.go**: General helper functions used across the tool.

### pkg/
Reusable utilities and core functions that are independent of the CLI.
- **executor/**: Runs external commands (e.g., executing `flutter create`).
- **files/**: Handles file operations like copying, modifying, or deleting files.
- **config/**: Manages configuration settings (e.g., user preferences).
- **logger/**: Provides structured logging across the CLI.

### templates/
Holds base template files used for generating new projects.
- **flutter/**: Stores base template configurations for Flutter projects.

## Features
- **Project Scaffolding**: Easily create new Flutter projects with custom templates.
- **Custom Modifications**: Modify generated projects with predefined settings.
- **Extendable**: Built to support additional frameworks in the future.

## Installation
1. Install Go if you haven't already.
2. Clone this repository:
   ```sh
   git clone https://github.com/yourusername/arkyt.git
   cd arkyt
   ```
3. Install dependencies:
   ```sh
   go mod tidy
   ```
4. Build the CLI:
   ```sh
   go build -o arkyt
   ```
5. Run the CLI:
   ```sh
   ./arkyt
   ```

## Usage
### Create a Flutter Project
```sh
arkyt create flutter-app my_project
```

### List Available Templates (Future Feature)
```sh
arkyt list
```

### Customize a Project (Future Feature)
```sh
arkyt customize --template=custom_template
```

## Contributing
- Fork the repository and create a new branch for your feature.
- Ensure your code follows best practices and is well-documented.
- Submit a pull request for review.

## License
MIT License. See `LICENSE` for more details.