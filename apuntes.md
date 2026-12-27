# Curso de Git — Apuntes

## Bloque 1: Fundamentos y configuración

### ¿Qué es Git?
- Sistema de control de versiones distribuido.
- Guarda snapshots (fotografías) del proyecto.

### Las 3 zonas
1. Working Directory
2. Staging Area
3. Repository

### Comandos aprendidos
- `git --version`
- `git config --global user.name "..."`
- `git init`
- `git status`
- `ls -la`

### Dudas y aclaraciones
- `~` = /Users/aylen
- `cd` = cambiar de carpeta
- `mkdir` = crear carpeta 

# Curso de Git — Apuntes

## Bloque 1: Fundamentos, Terminal y Configuración

### ¿Qué es Git?
- Sistema de Control de Versiones Distribuido (DVCS).
- Guarda "fotografías" (snapshots) del proyecto mediante commits.
- Es distribuido porque cada copia local tiene todo el historial; puedes trabajar sin internet.
- Git ≠ GitHub: Git es local; GitHub es la nube donde se alojan repositorios.

### Las 3 zonas de Git
1. **Working Directory**: carpeta donde editas archivos.
2. **Staging Area (Index)**: sala de espera de lo que entrará en el próximo commit (`git add`).
3. **Repository**: historial permanente de commits dentro de `.git` (`git commit`).

### Comandos básicos de terminal (macOS / zsh)
- `pwd`: muestra la carpeta actual.
- `cd <carpeta>`: cambia de carpeta (¡siempre con espacio después de `cd`!).
- `cd ..`: sube una carpeta.
- `cd ~`: va a tu carpeta personal (`/Users/aylen`).
- `~`: atajo de `/Users/aylen`.
- `ls`: lista archivos y carpetas visibles.
- `ls -la`: lista todo, incluidos archivos ocultos (como `.git`).
- `mkdir <nombre>`: crea una carpeta.
- `touch <archivo>`: crea un archivo vacío.

### Configuración inicial de Git
```bash
git --version
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
git config --global init.defaultBranch main
git config --list

--global: afecta a todos los repositorios de tu usuario (~/.gitconfig).
--local (o sin bandera): afecta solo al repositorio actual (.git/config).

para incializar repositorio:
git init
git status
ls -la

git init crea la carpeta oculta .git.
.git/HEAD apunta a la rama actual (main).
Antes del primer commit, la rama está "no nacida" (unborn branch): No commits yet.

COMANDOS PRINCIPALES:
git status          # estado completo
git status -s       # estado corto (?? untracked, A añadido, M modificado)
git add archivo     # prepara un archivo
git add .           # prepara todo lo nuevo/modificado
git commit -m "mensaje"   # guarda en el repositorio
git log --oneline   # historial resumido
git log --stat      # archivos y líneas cambiadas por commit

PARA CCONECTAR Y SUBIR (para un repo que ya existe en local)
git remote add origin https://github.com/aylensiomarash/apuntes-git.git #es la ruta de mi repositorio en la nube, en el cual, se subiran los cambios
git remote -v
git branch -M main
git push -u origin main

Imagina que tu proyecto es una oficina:
Carpeta apuntes-git → el edificio físico donde trabajas.
Rama main → el escritorio principal dentro de ese edificio.
origin → la dirección de la oficina en la nube (GitHub).
git remote add origin ... → guardas esa dirección en tu agenda.
git push → envías los documentos de tu escritorio a la oficina en la nube.
-u → dejas marcado “este escritorio local corresponde a este escritorio remoto” para no repetir la dirección cada vez.

Comando / flag	¿Qué hace?	¿Modifica algo?
git remote add origin <URL>	Guarda la dirección de GitHub con el apodo origin	Sí, crea el remoto
git remote -v	Muestra la dirección guardada	No, solo verifica
git branch -M main	Fuerza que la rama actual se llame main	Sí, renombra si hace falta
git push	Envía commits locales al remoto	Sí, sube archivos
-u (--set-upstream) "git push -u origin main"	Guarda la relación rama local ↔ rama remota	Sí, configura el seguimiento.