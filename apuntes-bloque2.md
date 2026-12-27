para subir una carpeta desde vsc a git hub, lo más conveniente es crear un repositorio con el mismo nombre en git hub y a partir de ahí, subir los archivos, etc 

Bloque 1: …or create a new repository on the command line

Sirve cuando todavía no tienes nada de Git en tu Mac (carpeta nueva, sin .git).
echo "# nuevo-proyecto" >> README.md   # crea un README.md con un título
git init                               # crea el repo local (.git)
git add README.md                      # prepara el archivo
git commit -m "first commit"           # crea el primer commit
git branch -M main                     # asegura que la rama se llame main
git remote add origin https://github.com/aylensiomarash/nuevo-proyecto.git
git push -u origin main                # sube todo a GitHub
Úsalo si empiezas desde cero en una carpeta vacía.
Bloque 2: …or push an existing repository from the command line

Sirve cuando ya tienes un repositorio local con commits en tu Mac.
git remote add origin https://github.com/aylensiomarash/nuevo-proyecto.git
git branch -M main
git push -u origin main
Úsalo si ya hiciste git init y git commit en tu carpeta local. 