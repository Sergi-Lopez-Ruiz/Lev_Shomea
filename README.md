# ¿Lev Shoméa? ¡Aguántame el cubata!

*Un corazón que escucha* · Sergio López Ruiz

[Leer los agradecimientos](docs/es/0-agradecimientos.md)

## Vistas previas

- [Cambios del manuscrito](https://github.com/Sergi-Lopez-Ruiz/Lev_Shomea/actions/workflows/pustaka.yml)
- [Cambios del motor editorial](https://github.com/Sergi-Lopez-Ruiz/Pustaka/actions/workflows/rebuild.yml)

Abre la última ejecución correcta y descarga `Lev_Shomea-preview`. Los PDF y EPUB están en la carpeta `downloads` del archivo ZIP.

## Edición en español

El manuscrito vive en `docs/es/`. El prólogo llevará el nombre `00-prologo.md` y los capítulos empezarán por `01-`.

## Generación con [Pustaka](https://github.com/Sergi-Lopez-Ruiz/Pustaka)

Con ambos repositorios en carpetas hermanas, Python 3.12, Pandoc, XeLaTeX y las fuentes DejaVu, ejecuta desde la raíz del libro

```sh
python -m pip install -r ../Pustaka/requirements.txt
python ../Pustaka/tests/test_book.py
python ../Pustaka
```

Cada envío a main genera una vista previa con web, PDF y EPUB en GitHub Actions. El artefacto se conserva siete días. La publicación es manual y requiere configurar Pages con GitHub Actions y crear la categoría «Capítulos» en Discussions.
