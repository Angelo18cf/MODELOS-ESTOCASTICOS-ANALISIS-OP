[README.md](https://github.com/user-attachments/files/28199332/README.md)
# Análisis inicial de una base de datos minera usando Python

## 1. Descripción del proyecto

Este proyecto desarrolla un análisis exploratorio inicial de una base de datos minera denominada 'bd', utilizando Python en Jupyter Notebook. El análisis permite aplicar conceptos básicos de programación, tales como tipos de datos, operadores básicos, condicionales, bucles, funciones y uso de librerías.

La base de datos contiene información espacial, geoquímica y litológica, relacionada con muestras mineras.

## 2. Base de datos utilizada

El archivo utilizado fue:

`bd.csv`

La base de datos contiene las siguientes columnas:

| Variable | Descripción |
|---|---|
| X | Coordenada espacial X |
| Y | Coordenada espacial Y |
| Z | Elevación o coordenada vertical |
| Fe | Contenido de hierro |
| Si | Contenido de silicio |
| P  | Contenido de fósforo |
| Al | Contenido de aluminio |
| Mn | Contenido de manganeso |
| Rocktype | Tipo de roca |

## 3. Objetivo del análisis

Aplicar herramientas básicas de Python para realizar un análisis inicial de las variables químicas `P` y `Al`, identificar sus estadísticos principales, clasificarlas mediante percentiles y generar gráficos exploratorios.

## 4. Librerías utilizadas

En el análisis se utilizaron las siguientes librerías:

- `pandas`: para cargar, organizar y analizar la base de datos.
- `numpy`: para realizar cálculos numéricos.
- `matplotlib`: para elaborar gráficos básicos.

## 5. Procedimiento desarrollado

### 5.1 Carga de la base de datos

Se cargó la base de datos `bd_posgrado_2026.csv` en Jupyter Notebook usando la librería `pandas`, `Numpy` y 

```python
acf = pd.read_csv("bd_posgrado_2026.csv")
acf.head()
acf.info()
print("Cantidad de datos:", acf.shape[0])
print("tipo de datos:", acf.shape[1])
print("Numero de elementos:", acf.shape[1]-3)
```

Cargamos los datos y verificamos que no tenga datos anomalos.


### 5.2 analisis estadistico de datos
Se realiza analisis estadistico de los datos de la `bd.csv` mediante funcion de python
```python
def resumen_estadistico(variable):
    resumen = {
        "Variable": variable,
        "Promedio": acf[variable].mean(),
        "Mínimo": acf[variable].min(),
        "Máximo": acf[variable].max(),
        "Mediana": acf[variable].median(),
        "Desviación estándar": acf[variable].std(),
        "Percentil 33": acf[variable].quantile(0.33),
        "Percentil 66": acf[variable].quantile(0.66)
    }
    return pd.DataFrame([resumen])
```
### 5.3 Graficos histograma y dispersion

Mostramos graficos de histograma usando los datos de la columna `Fe` usando la libreria `Matplotlib`.

```python
plt.figure()

plt.hist(acf["Fe"], bins=20, edgecolor="black")

plt.title("Histograma del contenido de Fe")
plt.xlabel("Contenido de Fe")
plt.ylabel("Frecuencia")
plt.savefig("Histograma.png")
plt.show()

```
Mostramos grafico de dispersion usando los datos de las columnas `Fe` y `Mn` usando la libreria `Matplotlib`.

```python
plt.figure()

plt.scatter(acf["Fe"], acf["Mn"], alpha=0.5, edgecolor="black")

plt.title("Gráfico de dispersión entre Fe y Mn")
plt.xlabel("Fe")
plt.ylabel("Mn")
plt.savefig("Grafico de dispesión.png")
plt.show()
```

