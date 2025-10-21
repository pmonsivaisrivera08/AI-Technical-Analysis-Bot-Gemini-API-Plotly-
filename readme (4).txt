🤖 AI Technical Analysis Bot (Gemini API + Plotly)
Author: pmonsivaisrivera08
This project is an advanced technical and financial analysis bot developed in Python. It combines the power of Google Gemini's artificial intelligence with real-time market data and interactive visualizations from Plotly.
✨ Key Features
1. Real-Time Data Download: Uses yfinance to retrieve historical data (OHLCV) for market assets (stocks, ETFs, etc.).
2. Indicator Calculation: Generates a series of essential technical indicators such as RSI, MACD, Moving Averages (MA20, MA50), and Volatility (ATR).
3. AI-Powered Analysis: Utilizes the Gemini 2.5 Flash API with Google Search grounding to analyze technical data, rank assets, and generate a concise summary and trading recommendations.
4. Interactive Visualization: Creates interactive Candlestick Charts using Plotly, incorporating all calculated indicators for a comprehensive market view.
Imagen de Candlestick chart
5. Asset Ranking: Evaluates multiple tickers based on key indicators and ranks them to facilitate decision-making.
⚙️ Technologies Used
   * Language: Python 3.x
   * Financial Data: yfinance
   * Technical Analysis: pandas, numpy
   * Artificial Intelligence: Google Gemini API (gemini-2.5-flash-preview-09-2025)
   * Visualization: plotly (with make_subplots for a clean layout)
   * API Handling: requests, json
🚀 Installation and Usage
1. Requirements
Ensure you have Python installed. Then, install the necessary libraries:
pip install yfinance pandas numpy plotly requests

2. Gemini API Configuration
For the bot to function and perform AI analysis, you need to obtain a Google Gemini API key:
   1. Get your API key from Google AI Studio.
   2. Open the file Bot_de_Análisis_Técnico_con_IA_(Gemini_API_+_Plotly).ipynb.
   3. Locate the configuration line at the beginning and replace the placeholder:
# IMPORTANT! Replace this variable with your actual Google Gemini API key.
GEMINI_API_KEY = "YOUR_KEY_HERE"

3. Execution
You can run the bot directly from the Jupyter notebook:
      1. Open the file Bot_de_Análisis_Técnico_con_IA_(Gemini_API_+_Plotly).ipynb.
      2. Modify Tickers: In the "CONFIGURACIÓN DE EJECUCIÓN" section (Execution Configuration), update the TICKERS list with the stock symbols you want to analyze (e.g., ['TSLA', 'AAPL', 'NVDA']).
      3. Run all cells sequentially.
The bot will perform the following steps:
      * Download data.
      * Calculate indicators.
      * Generate the asset ranking.
      * Call the Gemini API for natural language analysis.
      * Display the interactive Plotly chart.
🛠️ Code Structure
The notebook is organized into logical sections:
Section
	Description
	1.
	Data Download and Calculation Functions: Includes get_data and calculate_indicators to prepare the DataFrame.
	2.
	AI Analysis Functions: Contains analyze_with_gemini, the main function for interacting with the Gemini API, including exponential backoff retry logic.
	3.
	Plotting Functions: Defines plot_results to create the candlestick and indicator (RSI and MACD) visualizations using Plotly.
	4.
	Main Function: Orchestrates the entire process, from data download to printing the AI analysis and displaying the chart.
	🤝 Contributions
Contributions are welcome! If you wish to improve the project, consider:
      * Adding more technical indicators (e.g., Bollinger Bands, On-Balance Volume, etc.).
      * Implementing a user interface (e.g., Streamlit or Dash).
      * Optimizing the systemInstruction structure for the AI to get deeper analysis.
If you find any errors or have suggestions, please open an Issue or submit a Pull Request.