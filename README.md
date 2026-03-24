# Stock Chat AI

An intelligent web-based stock market chatbot that provides real-time stock information, historical analysis, and buy/sell recommendations using multiple financial APIs.

## Features

### Core Functionality
- **Stock Information Lookup** - Get detailed stock information for US (NYSE/NASDAQ) and Indian (NSE/BSE) markets
- **Real-Time Price Tracking** - Track stock prices in real-time using WebSocket connections and polling
- **Multi-Source Data** - Integrates with Alpha Vantage, Finnhub, and MarketStack APIs for reliable data
- **AI Chat Interface** - Ask natural language questions about stocks using Google Gemini AI
- **Comprehensive Stock Details** - View current price, open, high, low, previous close, market cap, P/E ratio, dividend yield, and more

### Chart & Analysis Features
- **30-Day Historical Charts** - Visualize stock performance over the last 30 days with candlestick patterns
- **Real-Time Charts** - Monitor live price updates with dynamic bar and line charts
- **Buy/Sell Suggestions** - Get AI-powered buy/sell recommendations based on 30-day trend analysis and moving averages
- **Interactive Charts** - Uses Chart.js for smooth, animated data visualization

### Supported Markets
- **US Stocks** - AAPL, MSFT, GOOGL, AMZN, TSLA, NVDA, and 15+ more
- **Indian Stocks** - TCS, RELIANCE, HDFCBANK, INFY, ICICIBANK, and 10+ more

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, or Edge)
- Internet connection for API calls

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. No additional setup or installation required!

## Project Structure

```
├── index.html       # Main HTML file with chat interface and chart containers
├── script.js        # Core functionality (stock data fetching, charts, AI integration)
├── styles.css       # Styling and responsive layout
└── README.md        # Documentation
```

## Usage

### Basic Stock Lookup
1. Type a stock query in the chat input (e.g., "AAPL stock details" or "TCS.NS stock details")
2. Click Send or press Enter
3. View detailed stock information in the chat and charts

### Using The Buttons
- **30-Day Chart** - View 30 days of historical price data after looking up a stock
- **Real-Time Charts** - Monitor live price updates with real-time data feeds
- **Buy/Sell Suggestion** - Get AI-powered trading recommendations based on trend analysis

### Supported Query Formats
- `AAPL stock details`
- `TCS.NS stock details`
- `RELIANCE.NS stock details`
- Ask any stock-related question and the AI will try to help!

## APIs Used

- **Alpha Vantage** - Stock quote and historical data
- **Finnhub** - Real-time quotes and WebSocket data streaming
- **MarketStack** - Indian stock historical data
- **Google Gemini** - Natural language AI processing

## Stock Data Coverage

### US Stocks
AAPL, MSFT, GOOGL, AMZN, TSLA, FB, NVDA, JPM, V, WMT, JNJ, PG, MA, DIS, ADBE, NFLX, PYPL, INTC, CSCO, CMCSA, META

### Indian Stocks (NSE/BSE)
TCS, RELIANCE, HDFCBANK, INFY, HINDUNILVR, ICICIBANK, SBIN, BHARTIARTL, ITC, KOTAKBANK, ASIANPAINT, BAJFINANCE, MARUTI, LT, AXISBANK, SUNPHARMA

## Features in Detail

### Real-Time Data
- WebSocket integration for US stocks (via Finnhub)
- 30-second polling interval for Indian stocks
- Automatic chart updates with live price data

### Historical Analysis
- 30-day price history with fallback mechanisms
- Moving average calculations
- Trend analysis for buy/sell signals

### AI Integration
- Natural language stock queries
- Conversational AI responses for financial questions
- Fallback responses when APIs are unavailable

### Data Caching
- 5-minute cache for stock quotes
- 2-hour cache for 30-day historical data
- Trusted stock data for popular stocks

## Error Handling

The application includes robust error handling:
- **Multi-API fallback** - If one API fails, tries alternative sources
- **Rate limit handling** - Automatic retries for API rate limits
- **Mock data generation** - Falls back to simulated data if all APIs fail
- **Graceful degradation** - Partial functionality if some features are unavailable

## Technology Stack

- **HTML5** - Structure and layout
- **CSS3** - Styling and responsive design
- **JavaScript (ES6+)** - Core functionality
- **Chart.js** - Data visualization
- **WebSocket** - Real-time data streaming
- **REST APIs** - Financial data integration

## Notes

- Stock prices are live and updated in real-time
- The chatbot cache helps reduce API calls
- Buy/sell suggestions are based on technical analysis (moving averages and trend lines)
- Always verify data before making investment decisions
- API keys are required for full functionality

## Disclaimer

This application is for informational purposes only. Stock market investments carry risk. Always consult with a financial advisor before making investment decisions. The AI recommendations are generated based on historical data and technical analysis, and should not be considered financial advice.

## License

MIT License
