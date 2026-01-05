# CLAUDE.md - AI Assistant Guide for Portfolio Tracker

## Repository Overview

**Portfolio Tracker** is a single-page web application for tracking cryptocurrency portfolios. It provides real-time price updates, portfolio analytics, and multi-currency support (USD, BTC, VND).

- **Type**: Static Single-Page Application (SPA)
- **Build System**: None (vanilla HTML/CSS/JS)
- **Deployment**: Static file hosting (GitHub Pages compatible)
- **Primary File**: `index.html` (contains all HTML, CSS, and JavaScript)

## Architecture

### Application Type
This is a **monolithic single-file application**. All code (HTML structure, styles, and JavaScript logic) resides in `index.html:1-808`.

### Technology Stack

| Technology | Purpose | Source |
|-----------|---------|--------|
| **Tailwind CSS** | Styling framework | CDN (`cdn.tailwindcss.com`) |
| **Axios** | HTTP client for API requests | CDN (`unpkg.com`) |
| **Chart.js** | Portfolio visualization | CDN (`cdn.jsdelivr.net`) |
| **Google Fonts** | Inter font family | CDN |
| **Vanilla JavaScript** | Application logic | Inline |
| **LocalStorage API** | Data persistence | Browser native |

### Key External Dependencies

1. **CoinGecko API** (`index.html:540,621`)
   - Endpoint: `https://api.coingecko.com/api/v3/coins/{id}`
   - Rate limiting: Consider API limits when refreshing
   - No authentication required

2. **Exchange Rate API** (`index.html:596`)
   - Endpoint: `https://api.exchangerate-api.com/v4/latest/USD`
   - Used for USD to VND conversion
   - Refreshes every 5 minutes

## Code Structure

### HTML Structure (`index.html:1-235`)

```
├── Head Section (lines 3-60)
│   ├── Meta tags
│   ├── CDN imports
│   └── Inline styles (glass-morphism design)
├── Body Section (lines 61-235)
│   ├── Portfolio Summary Card (lines 65-182)
│   │   ├── Currency toggles (USD/BTC/VND)
│   │   ├── Total value display with show/hide
│   │   ├── Target value inputs
│   │   └── Progress bars
│   ├── Portfolio Chart (lines 183-186)
│   ├── Add Coin Interface (lines 187-194)
│   └── Crypto Table (lines 195-233)
└── JavaScript Application Logic (lines 237-805)
```

### CSS Styling (`index.html:11-59`)

**Design System:**
- **Background**: Purple gradient (`#667eea` to `#764ba2`)
- **Glass-morphism**: `backdrop-filter: blur(10px)` with semi-transparent backgrounds
- **Color Scheme**: Dark theme with light text (`#E5E7EB`)
- **Animations**: Spinner animation for loading states

### JavaScript Architecture (`index.html:237-805`)

#### Global State Variables (`index.html:238-252`)

```javascript
let cryptoData = [];           // Array of crypto coin objects
let portfolio = {};            // Map: coinId -> holdings amount
let targetPrices = {};         // Map: coinId -> target price
let chart;                     // Chart.js instance
let targetValue = 1000000;     // USD target
let targetValueBtc = 10;       // BTC target
let targetValueVnd = 25000000000; // VND target
let usdToVndRate = 24000;      // Exchange rate
let isTotalValueHidden = true; // Visibility toggles...
```

#### Core Functions

| Function | Location | Purpose |
|----------|----------|---------|
| `initializeDefaultCryptos()` | `index.html:517` | Loads default coins (bitcoin, hyperliquid) |
| `fetchAndAddCoin(cryptoId)` | `index.html:537` | Fetches coin data from CoinGecko |
| `loadPortfolio()` | `index.html:559` | Loads portfolio from localStorage |
| `savePortfolio()` | `index.html:564` | Saves portfolio to localStorage |
| `calculateTotalValue()` | `index.html:568` | Calculates total USD value |
| `calculateTotalValueInBtc()` | `index.html:576` | Calculates total BTC value |
| `calculateTotalValueInVnd()` | `index.html:585` | Calculates total VND value |
| `refreshPrices()` | `index.html:613` | Manually refreshes all coin prices |
| `updateUI()` | `index.html:661` | Orchestrates all UI updates |
| `renderTable()` | `index.html:670` | Renders the crypto table |
| `updateChart()` | `index.html:765` | Updates Chart.js doughnut chart |

## Data Flow

### Application Initialization (`index.html:254-262`)

```
window.onload
├── loadPortfolio() - Load saved holdings
├── loadTarget() - Load saved target values
├── loadTargetPrices() - Load saved target prices
├── fetchExchangeRate() - Get USD/VND rate
├── initializeDefaultCryptos() - Load default coins
└── Set intervals
    ├── refreshPrices() every 60s
    └── fetchExchangeRate() every 5min
```

### Data Persistence Strategy

**LocalStorage Keys:**
- `cryptoPortfolio` - Holdings: `{ coinId: amount }`
- `addedCoins` - Array of user-added coin IDs
- `targetPrices` - Target prices: `{ coinId: targetPrice }`
- `targetValue` - USD target value
- `targetValueBtc` - BTC target value
- `targetValueVnd` - VND target value
- `isTargetValueHidden` - Boolean visibility flags

**Important**: All data persistence is client-side. No backend or database.

### API Request Flow

1. **Coin Data Fetch** (`index.html:540-556`)
   ```javascript
   GET https://api.coingecko.com/api/v3/coins/{cryptoId}
   → Extract: id, symbol, name, image, current_price, price_change_percentage_24h
   → Push to cryptoData array
   ```

2. **Price Refresh** (`index.html:613-637`)
   ```javascript
   For each coin in cryptoData:
     GET https://api.coingecko.com/api/v3/coins/{crypto.id}
     → Update: current_price, price_change_percentage_24h, circulating_supply, market_cap
   ```

## Key Features

### 1. Multi-Currency Support (`index.html:304-339`)
- **USD View**: Default, green color scheme
- **BTC View**: Orange color scheme, denominated in Bitcoin
- **VND View**: Vietnamese Dong support with live exchange rates

### 2. Privacy Features
- **Hidden Values**: Total portfolio value can be hidden (`index.html:283-302`)
- **Hidden Targets**: Target values can be masked with asterisks (`index.html:341-388`)
- Toggle show/hide buttons for sensitive information

### 3. Portfolio Analytics
- **Progress Tracking**: Visual progress bars toward target values (`index.html:490-515`)
- **Predicted Value**: Calculate future value based on target prices (`index.html:569`)
- **Portfolio Distribution**: Doughnut chart visualization (`index.html:765-803`)
- **24h Change Indicators**: Color-coded price changes (`index.html:700`)

### 4. Dynamic Coin Management
- **Add Coins**: Search by CoinGecko coin ID (`index.html:639-648`)
- **Remove Coins**: Delete coins and their associated data (`index.html:650-659`)
- **Update Holdings**: Inline input for each coin (`index.html:722-733`)
- **Set Target Prices**: Predict future portfolio value (`index.html:735-749`)

## Development Workflow

### Making Changes

1. **Edit the HTML file** directly - all code is in `index.html`
2. **Test locally** by opening `index.html` in a browser
3. **No build step required** - changes are immediately visible
4. **Commit and push** to deploy (if using GitHub Pages)

### Testing Approach

Since there's no test framework:
1. **Manual testing** is required for all changes
2. **Browser console** for debugging JavaScript
3. **LocalStorage inspection** via DevTools → Application → Local Storage
4. **Network tab** to verify API requests to CoinGecko

### Common Development Tasks

#### Adding a New Feature

1. Identify the section in `index.html` to modify
2. Add HTML markup if UI changes are needed
3. Add JavaScript functions (typically before `</script>` tag)
4. Update `updateUI()` if the feature affects display
5. Add localStorage persistence if data should be saved

#### Modifying Styles

1. Locate styles in `<style>` tag (`index.html:11-59`)
2. Modify existing CSS classes or add new ones
3. Use Tailwind utility classes in HTML for quick styling
4. Custom animations go in the `<style>` block

#### Adding a New API Integration

1. Follow the pattern from `fetchExchangeRate()` (`index.html:594-607`)
2. Use `axios.get()` for HTTP requests
3. Add error handling with try/catch
4. Update relevant state variables
5. Call `updateUI()` to reflect changes

## Code Conventions

### Naming Conventions

- **Functions**: camelCase (`updatePortfolioValue`, `calculateTotalValue`)
- **Variables**: camelCase (`cryptoData`, `targetPrices`)
- **Constants**: UPPER_SNAKE_CASE (`REFRESH_INTERVAL`)
- **DOM IDs**: camelCase (`totalValue`, `cryptoTableBody`)
- **CSS Classes**: kebab-case for custom, Tailwind utilities as-is

### Function Organization

Functions are organized by category:
1. **Initialization**: `window.onload`, `initialize*`
2. **Data Loading/Saving**: `load*`, `save*`
3. **Calculations**: `calculate*`, `format*`
4. **UI Updates**: `update*`, `render*`, `toggle*`
5. **User Actions**: `addNewCoin`, `removeCoin`, `updateHoldings`

### Error Handling Pattern

```javascript
try {
    // API call or operation
    const response = await axios.get(url);
    // Process response
} catch (error) {
    console.error('Descriptive error message:', error);
    alert('User-friendly error message');
    // Fallback behavior if applicable
}
```

### UI Update Pattern

The centralized `updateUI()` function (`index.html:661-668`) calls:
1. `renderTable()` - Update table with latest data
2. `updatePortfolioValue()` - Update total value displays
3. `updateChart()` - Refresh Chart.js visualization
4. `updateProgressBar()` / `updateProgressBarBtc()` / `updateProgressBarVnd()` - Update progress indicators

## Important Considerations for AI Assistants

### When Modifying Code

1. **Single File Architecture**: All changes go in `index.html`
2. **No Breaking Changes**: Ensure localStorage compatibility when changing data structures
3. **API Rate Limits**: CoinGecko free tier has rate limits; avoid excessive requests
4. **Browser Compatibility**: Stick to ES6+ features supported by modern browsers
5. **CDN Dependencies**: Don't change CDN URLs without verifying the new source

### Common Pitfalls

1. **LocalStorage Serialization**: Always `JSON.parse()` and `JSON.stringify()` objects
2. **Async Operations**: Use `async/await` for API calls; maintain existing patterns
3. **Chart.js Instance**: Always destroy previous chart before creating new one (`index.html:772`)
4. **Currency Conversions**: BTC calculations depend on Bitcoin being in `cryptoData`
5. **Hidden Values**: When values are hidden, inputs show asterisks - check before parsing

### Security Considerations

1. **No Sensitive Data**: Never store private keys or passwords
2. **XSS Prevention**: User input (coin IDs) goes through API validation
3. **HTTPS APIs**: Both CoinGecko and Exchange Rate API use HTTPS
4. **No Backend**: No server-side vulnerabilities, all client-side

### Performance Optimization

1. **Batch API Requests**: Use `Promise.all()` when fetching multiple coins (`index.html:525`)
2. **Debounce User Input**: Consider adding debounce for frequent operations
3. **Chart Destroy**: Always destroy chart before recreation to prevent memory leaks
4. **Efficient Rendering**: Only call `updateUI()` when necessary

## Git Workflow

### Branch Strategy

- **Development Branch**: `claude/add-claude-documentation-gjvSy` (current)
- **Commits**: Use descriptive messages like "Update index.html"
- **No Build Artifacts**: Only commit `index.html` and documentation

### Deployment

For GitHub Pages deployment:
1. Push changes to repository
2. Enable GitHub Pages in repository settings
3. Select branch and root folder
4. Access at `https://{username}.github.io/{repo-name}/`

## Debugging Guide

### Common Issues

| Issue | Location | Solution |
|-------|----------|----------|
| Coins not loading | `index.html:517-535` | Check CoinGecko API, verify coin IDs |
| Prices not updating | `index.html:613-637` | Check browser console for API errors, rate limits |
| Chart not rendering | `index.html:765-804` | Verify Chart.js CDN, check data format |
| LocalStorage not persisting | Various `save*` functions | Check browser privacy settings, localStorage quota |
| VND values incorrect | `index.html:594-607` | Verify exchange rate API, check `usdToVndRate` |

### Debugging Tools

1. **Browser Console**: `console.log(cryptoData)` to inspect state
2. **Network Tab**: Monitor API requests and responses
3. **Application Tab**: Inspect localStorage contents
4. **Vue DevTools**: Not applicable (vanilla JS)

## Future Enhancement Ideas

Potential improvements to consider:
- Add more cryptocurrencies by default
- Implement sorting/filtering in the table
- Add historical price charts for individual coins
- Support for more fiat currencies
- Dark/light mode toggle
- Export portfolio data to CSV
- Import portfolio from exchange APIs
- Mobile app version (PWA)
- Backend integration for multi-device sync

## Quick Reference

### Essential File Locations

- **Main Application**: `index.html:1-808`
- **Styles**: `index.html:11-59`
- **JavaScript**: `index.html:237-805`
- **Portfolio Summary UI**: `index.html:65-182`
- **Data Table UI**: `index.html:195-233`

### Key API Endpoints

```
CoinGecko: https://api.coingecko.com/api/v3/coins/{id}
Exchange Rate: https://api.exchangerate-api.com/v4/latest/USD
```

### LocalStorage Schema

```javascript
{
  "cryptoPortfolio": { "bitcoin": 0.5, "hyperliquid": 100 },
  "addedCoins": ["bitcoin", "hyperliquid", "ethereum"],
  "targetPrices": { "bitcoin": 100000, "ethereum": 5000 },
  "targetValue": 1000000,
  "targetValueBtc": 10,
  "targetValueVnd": 25000000000,
  "isTargetValueHidden": true,
  "isTargetValueBtcHidden": true,
  "isTargetValueVndHidden": true
}
```

## Version Information

- **Last Updated**: 2026-01-05
- **Current Commit**: d213e2e
- **Repository**: portfoliotracker
- **Branch**: claude/add-claude-documentation-gjvSy

---

**Note for AI Assistants**: This is a simple, well-structured single-page application. When making changes:
1. Preserve the existing architecture (single HTML file)
2. Maintain backward compatibility with existing localStorage data
3. Follow the established naming conventions
4. Test thoroughly in a browser before committing
5. Keep the user experience smooth and responsive
