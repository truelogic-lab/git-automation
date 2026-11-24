# Warren Git Automation

A simple Bash automation tool that makes pushing
projects to GitHub easier.

## Features

- Automatic Git initialization
- Automatic main branch configuration
- GitHub remote configuration
- Automatic staging
- Automatic commits
- Push to GitHub
- Beautiful terminal interface
- Coloured terminal output

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/warren-git-automation.git

cd warren-git-automation

chmod +x Git

mkdir -p ~/.local/bin

cp Git ~/.local/bin/Git

echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc

source ~/.bashrc
```

## Usage

Navigate to any project directory and run:

```bash
Git
```

Enter your GitHub repository URL when prompted.

## Requirements

- Git
- Bash
- GitHub account

## License

MIT License
