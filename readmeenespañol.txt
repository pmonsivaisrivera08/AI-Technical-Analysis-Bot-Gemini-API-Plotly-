🤖 Bot de Análisis Técnico con IA (Gemini API + Plotly)
Autor: pmonsivaisrivera08
Este proyecto es un bot de análisis técnico y financiero avanzado desarrollado en Python que combina la potencia de la inteligencia artificial de Google Gemini con datos de mercado en tiempo real y visualizaciones interactivas de Plotly.
✨ Características Principales
1. Descarga de Datos en Tiempo Real: Utiliza yfinance para obtener datos históricos (OHLCV) de activos bursátiles (acciones, ETFs, etc.).
2. Cálculo de Indicadores: Genera una serie de indicadores técnicos esenciales como RSI, MACD, Medias Móviles (MA20, MA50) y Volatilidad (ATR).
3. Análisis Impulsado por IA: Utiliza la API de Gemini 2.5 Flash con conexión a Google Search para analizar los datos técnicos, el ranking de activos y generar un resumen conciso y recomendaciones de trading.
4. Visualización Interactiva: Crea gráficos de velas japonesas interactivos (Candlestick Charts) utilizando Plotly, incorporando todos los indicadores calculados para una visión completa del mercado.
5. Ranking de Activos: Evalúa múltiples tickers basándose en indicadores clave y los clasifica para facilitar la toma de decisiones.
⚙️ Tecnologías Utilizadas
* Lenguaje: Python 3.x
* Datos Financieros: yfinance
* Análisis Técnico: pandas, numpy
* Inteligencia Artificial: Google Gemini API (gemini-2.5-flash-preview-09-2025)
* Visualización: plotly (con make_subplots para una maquetación limpia)
* Manejo de API: requests, json
🚀 Instalación y Uso
1. Requisitos
Asegúrate de tener Python instalado. Luego, instala las bibliotecas necesarias:
pip install yfinance pandas numpy plotly requests

2. Configuración de la API de Gemini
Para que el bot funcione y pueda realizar el análisis con IA, necesitas obtener una clave de la API de Google Gemini:
1. Consigue tu clave de API en Google AI Studio.
2. Abre el archivo Bot_de_Análisis_Técnico_con_IA_(Gemini_API_+_Plotly).ipynb.
3. Busca la línea de configuración al inicio y reemplaza el placeholder:
# ¡IMPORTANTE! Reemplaza esta variable con tu clave real de la API de Google Gemini.
GEMINI_API_KEY = "TU_CLAVE_AQUI"

3. Ejecución
Puedes ejecutar el bot directamente desde el notebook de Jupyter:
   1. Abre el archivo Bot_de_Análisis_Técnico_con_IA_(Gemini_API_+_Plotly).ipynb.
   2. Modifica los Tickers: En la sección de "CONFIGURACIÓN DE EJECUCIÓN", actualiza la lista TICKERS con los símbolos de las acciones que deseas analizar (por ejemplo, ['TSLA', 'AAPL', 'NVDA']).
   3. Ejecuta todas las celdas de forma secuencial.
El bot realizará los siguientes pasos:
   * Descargará los datos.
   * Calculará los indicadores.
   * Generará el ranking de activos.
   * Llamará a la API de Gemini para un análisis en lenguaje natural.
   * Mostrará el gráfico interactivo de Plotly.
🛠️ Estructura del Código
El notebook está organizado en secciones lógicas:
Sección
	Descripción
	1.
	Funciones de Descarga y Cálculo: Incluye get_data y calculate_indicators para preparar el DataFrame.
	2.
	Funciones de Análisis con IA: Contiene analyze_with_gemini, la función principal para interactuar con la API de Gemini, incluyendo lógica de reintento (backoff exponencial).
	3.
	Funciones de Gráficos: Define plot_results para crear las visualizaciones de velas e indicadores (RSI y MACD) de Plotly.
	4.
	Función Principal (Main): Orquesta todo el proceso, desde la descarga de datos hasta la impresión del análisis de la IA y la visualización del gráfico.
	🤝 Contribuciones
¡Las contribuciones son bienvenidas! Si deseas mejorar el proyecto, considera:
   * Agregar más indicadores técnicos (e.g., Bandas de Bollinger, Volumen de Balance, etc.).
   * Implementar una interfaz de usuario (e.g., Streamlit o Dash).
   * Optimizar la estructura del systemInstruction para la IA para obtener análisis más profundos.
Si encuentras algún error o tienes sugerencias, por favor abre un Issue o envía un Pull Request.