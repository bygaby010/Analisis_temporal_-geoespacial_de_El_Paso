# Análisis temporal y espacial de la actividad volcánica en El Paso (La Palma)

## 1. Descripción del proyecto

Este proyecto analiza la deformación del terreno y la distribución espacial de la sismicidad en El Paso durante el periodo previo a la erupción volcánica del 19 de septiembre de 2021.
Se estudian las series temporales de desplazamiento GNSS y se aplican técnicas estadísticas y de aprendizaje automático para identificar patrones relaciones con la actividad volcánica.

## 2. Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `el_paso.ipynb` | Notebook principal del proyecto. |
| `el_paso.html` | Visualización del notebook sin ejecutar el código. |
| `MAZO_serie_temporal_mm.csv` | Datos de desplazamiento GNSS. |
| `sismos_el_paso.csv` | Datos de sismicidad. |
| `environment_el_paso.yml` | Entorno de dependencias para Conda. |
| `requirements.txt` | Dependencias para Python y pip. |
| `README.md` | Documentación del proyecto. |

## 3. Instalación y ejecución del entorno

Descargar el repositorio y abrir una terminal dentro de la carpeta del proyecto.

### Opción A: Con Conda

Crear y activar el entorno:

```bash
conda env create -f environment_el_paso.yml
conda activate el_paso
```

Para ejecutar desde JupyterLab:

```bash
jupyter lab el_paso.ipynb
```

Para ejecutar desde Visual Studio Code:

```bash
code .
```

### Opción B: Sin Conda (Windows)

Es necesario tener Python 3.11 de 64 bits instalado.

Crear un entorno virtual e instalar las dependencias:

Abre Windows PowerShell

Pon la dirección de la carpeta con cd

Este paso se realiza si no tiene la version de Python 3.11:
```powershell
winget install --id Python.Python.3.11 -e
```

Creación del entorno:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Para ejecutar desde Visual Studio Code:

```powershell
code .
```

En Visual Studio Code, instalar las extensiones Python y Jupyter, seleccionar el kernel del entorno correspondiente y ejecutar todas las celdas del notebook.
Si no te sale el entorno pincha en Manage en el aviso superior de Restricted Mode y selecciona Trust para confiar en tu carpeta.

## 4. Autor

**Gabriel Pérez Rodríguez**

Grado en Ingeniería de las Tecnologías de la Información Geoespacial.

Universidad Politécnica de Madrid (UPM).