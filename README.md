# melos-scoop-bucket

Bucket de [Scoop](https://scoop.sh/) para [Melos](https://github.com/AlfonsoFichas-bit/melos), el reproductor de música de escritorio simple construido con Go + Fyne.

## Instalar

```powershell
scoop bucket add melos https://github.com/AlfonsoFichas-bit/melos-scoop-bucket
scoop install melos
```

## ¿Qué es este bucket?

Es un repositorio comunitario (bucket) mantenido por el autor de Melos. Contiene el manifiesto `melos.json` que le dice a Scoop cómo descargar, extraer y agregar al `PATH` el ejecutable de Melos.

No se requiere cuenta de Scoop, ni empresa, ni organización. Cualquiera puede agregar este bucket y usar Melos.

## Estructura

- `bucket/melos.json` — manifiesto de la app.
- `.github/workflows/autoupdate.yml` — actualiza el manifiesto automáticamente en cada nuevo release de GitHub.

## Contribuir

Si quieres actualizar la versión o corregir el manifiesto, abre un pull request contra este repositorio.

## Enlaces

- [Melos en GitHub](https://github.com/AlfonsoFichas-bit/melos)
- [Documentación de manifiestos de Scoop](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)
