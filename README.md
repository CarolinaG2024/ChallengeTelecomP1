<h1 align="center">Challenge TelecomX Parte 1</h1>

![Portada Readme](https://github.com/user-attachments/assets/cfca95a3-dfdd-4eaa-b6d0-0105a1c1efa3)


## :loudspeaker: Estado del Proyecto
<h4 align="center">
:trophy: Proyecto Finalizado :trophy:
</h4>

![Badges-version-programa](https://img.shields.io/badge/versión_1-G8_ONE-blue)

## :blue_book: Descripción del Proyecto

Este proyecto fue desarrollado como parte del reto de ciencia de datos de Alura Latam, en el marco del curso de Data Science. El objetivo principal fue analizar a una empresa que enfrenta una alta tasa de cancelaciones y necesita comprender los factores que llevan a la pérdida de clientes. Telecom X es una empresa de telecomunicaciones y he sido contratado como analista de datos para trabajar en un proyecto específico de Churn de clientes. La empresa está enfrentando un alto índice de evasión de clientes y aún no han identificado el problema de esta evasión. Para ello, me han proporcionado algunos datos en los que tendré que buscar, tratar y realizar un análisis exploratorio para, una vez limpiados estos datos, poder proporcionárselos al equipo de ciencia de datos. De esta manera, podrán realizar un análisis predictivo y determinar de dónde proviene esta evasión de clientes.

El desafío ha sido recopilar, procesar y analizar los datos, utilizando Python y sus principales bibliotecas para extraer información valiosa. A partir del análisis, el equipo de Data Science puede avanzar en modelos predictivos y desarrollar estrategias para reducir la evasión.

🎯 Propósito del Análisis
El análisis permite formular hipótesis respaldadas con datos y análisis estadístico, para establecer posibles razones y estrategias para mitigar la evasión de clientes:

📌 Conclusión
El análisis exploratorio reveló que la evasión de clientes está fuertemente influenciada por el tipo de contrato, los cargos mensuales y el servicio de internet.

1. Vulnerabilidad del contrato mensual: Los clientes que eligen contratos a corto plazo son el segmento de mayor riesgo.
2. Sensibilidad al costo: Los cargos mensuales son un factor determinante en la decisión del cliente de abandonar la compañía.
3. Problemas en el servicio de fibra óptica: La alta tasa de churn en este segmento podría ser un indicador de insatisfacción relacionada con la calidad, la velocidad o la fiabilidad del servicio.

Como recomendaciones:

Basado en los hallazgos, se sugieren las siguientes acciones para mitigar el churn:

1. Programas de fidelización: Ofrecer descuentos o beneficios a los clientes con contratos mensuales para incentivarlos a cambiarse a contratos de mayor duración.
2. Análisis de rentabilidad: Evaluar la rentabilidad de los clientes con cargos mensuales elevados y ofrecer paquetes más atractivos para retenerlos.
3. Auditoría del servicio: Realizar un estudio detallado sobre el servicio de fibra óptica para identificar y resolver los problemas subyacentes que generan insatisfacción en los clientes.
4. Campaña de retención proactiva: Utilizar estos hallazgos para identificar a los clientes con un alto riesgo de churn y contactarlos con ofertas personalizadas antes de que decidan irse.

## :rotating_light: Funcionalidades del Proyecto
- `Funcionalidad 1`: Importar y manipular datos desde una API de manera eficiente.
- `Funcionalidad 2`: Aplicar los conceptos de ETL (Extracción, Transformación y Carga) en la preparación de los datos.
- `Funcionalidad 3`: Crear visualizaciones estratégicas para identificar patrones y tendencias.
- `Funcionalidad 4`: Realizar un Análisis Exploratorio de Datos (EDA) y generar un informe con insights relevantes.

## :key: Acceso al Proyecto
Para acceder al proyecto, haz click en el siguiente enlace al repositorio público en GitHub: https://carolinag2024.github.io/Allura-Store_Challenge/

:one: Requisitos previos

Este proyecto es un Notebook que solo requiere un navegador moderno, como:

- ✅ Google Chrome
- ✅ Mozilla Firefox
- ✅ Microsoft Edge

Y contar con una cuenta de GoogleColab, desde donde se ejecutará Python, Pandas, Matplot.

--

:two: Clonar o Descargar el Proyecto

Para obtener el código fuente:

* Clonar el repositorio (recomendado)

![Imagen Bash](https://github.com/user-attachments/assets/da6f7f8c-ccdb-4cac-97b1-bb450af65b38)

* Descargar el código manualmente

Ir al repositorio en GitHub.
Hacer clic en "Code" → "Download ZIP".
Extraer el archivo ZIP en tu computadora.

--

:three: Estructura del Proyecto

El proyecto tiene la siguiente organización:

![Estructura del proyecto](https://github.com/user-attachments/assets/db217d09-4973-4f55-b937-7ba310f58c04)

--

:four: Ejecutar el Notebook en GitHub

- `Paso 1`: Abrir el repositorio Allura Challenge.

- `Paso 2`: Abrir la carpeta challenge1-data-science-latam-main

- `Paso 3`: Hacer doble clic en AluraStoreLatam.ipynb.

- `Paso 4`: Se abrirá en el navegador automáticamente.

--

## :unlock: Abrir y Ejecutar
Para abrir y ejecutar el proyecto, utilizamos GoogleColab desargando las diferentes librerias y preparando el DataFrame.

![Abrir en GoogleColab]([https://github.com/user-attachments/assets/a1c623bc-9f07-438a-bf82-cf22fc7984b1](https://github.com/user-attachments/assets/f4c44ff5-7723-469a-9b13-40dc9bacace5))

:one: Cómo Usar el Notebook

- ✅ Abre el archivo AluraStoreLatam.ipynb en Google Colab.
  
- ✅ Asegúrate de tener acceso a los enlaces de los CSV (url, url2, etc.).

- ✅ Ejecuta las celdas en orden para: 1) Cargar los datos, 2) Procesarlos y agruparlos, 3) Generar los gráficos, 4) Mostrar conclusiones y recomendaciones.

--

💡 Personalización:

- Para modificar estilos gráficos, utiliza librerias Matplot y Plotly
  
- Para programar la lógica, ajusta código en Python.

--

📊 Ejemplos de Gráficos e Insights
- Gráfico de boxplot: Se analizó la relación entre el tipo de contrato y la tasa de churn. Los resultados demuestran que los clientes con contratos mensuales son significativamente más propensos a la evasión.

  ![Grafico Boxplot](https://github.com/user-attachments/assets/c34d82b0-64cd-4374-954b-eaf258176f1e)


- Gráficos de correlación: Permite analizar correlación estdistica entre variables numéricas.

  ![Matriz correlacione numerica](https://github.com/user-attachments/assets/73b6d489-b948-4486-9132-e6d0c949eae3)


## :computer: Tecnología utilizada
- `Funcionalidad`: Google Colab | Python | JSON

![GoogleColab_muestra]([https://github.com/user-attachments/assets/416482d6-6726-4c63-b0bd-1244c178fc3b](https://github.com/user-attachments/assets/7e9bd7ce-3bb7-4fbc-b547-6b19d76df3fd))


 - `Estilo`: Pandas | MatPlot | Plotly

![Plot graficos_muestra]([https://github.com/user-attachments/assets/ed445dfc-9a43-4398-ac7a-ddc98249d66a](https://github.com/user-attachments/assets/1eb7a6d0-01eb-40f3-89d1-df06ec3a83d4))


 - `Tools`: Octocat, Canva, Repositorios GitHub, Shields.io

![GitHub_muestra](https://github.com/user-attachments/assets/f52f05a1-0587-4c59-8b10-03350305fc8f)


## :information_desk_person: Autores
|www.linkedin.com/in/gloria-carolina-guerrero-velandia|
|:---:|
![octocat-1742248602823](https://github.com/user-attachments/assets/660be175-d307-4dfa-9bbd-03f8e75dc66b)

## :information_desk_person: Licencias
![Badges-version-programa](https://img.shields.io/badge/Licencia_MIT-2025-violet)
