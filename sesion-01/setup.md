# Sesión 01 — Entorno, Git y GitHub

## Entorno configurado
- Python 
- venv
- Git

## Comandos ejecutados

### Python y venv
python3 --version
python3 -m venv .venv
source venv/bin/activate

### Git global
git config --global user.name "usuario"
git config --global user.email "email"

### SSH key
ssh-keygen -t ed25519 -C 'email'
cat ~/.ssh/id_ed25519.pub

### Repositorio
git clone git@github.com:jmrivera82/portfolio-python-linux.git
git checkout -b setup
git add .
git commit -m "init: setup repo"
git push origin setup
