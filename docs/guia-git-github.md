# Guía breve de Git y GitHub

Esta guía resume el flujo utilizado en el trabajo práctico. Los comandos se ejecutan desde la carpeta raíz del repositorio.

## Revisar el estado y el historial

```bash
git status
git log --oneline
git branch
git remote -v
```

- `git status` muestra los archivos modificados y la rama actual.
- `git log --oneline` muestra el historial de commits de forma compacta.
- `git branch` lista las ramas locales.
- `git remote -v` muestra los repositorios remotos configurados.

## Registrar cambios

```bash
git add README.md
git commit -m "Describir el cambio realizado"
```

Se recomienda preparar solo los archivos relacionados con el cambio y escribir un mensaje de commit breve y descriptivo.

## Trabajar con una rama

```bash
git switch -c nombre-de-la-mejora
```

Luego de modificar los archivos, se registran los cambios con `git add` y `git commit`. Para publicar la rama por primera vez:

```bash
git push -u origin nombre-de-la-mejora
```

## Integrar cambios desde GitHub

En GitHub se crea una pull request desde la rama de trabajo hacia `main`. Después de revisar y fusionar la pull request, se actualiza la rama principal local:

```bash
git switch main
git pull origin main
```

Antes de entregar, conviene ejecutar `git status` y confirmar que no queden cambios pendientes.
