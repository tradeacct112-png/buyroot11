# SpikeTrade - Sophisticated Spike Trading Application

## Overview
SpikeTrade is a machine learning-powered trading signal analysis system designed to identify and act on market spikes. Its core purpose is to generate intelligent trading signals by filtering out noise and preventing multiple trades from the same market event through a standard deviation-based cooldown override. The application aims to provide a robust, configurable, and performance-optimized platform for both day trading and swing trading strategies.

## Recent Changes (October 28, 2025)

### 🐛 CRITICAL BUG FIXES: Optimizer, Backtest, and Questrade Connection Issues - October 28, 2025

#### Fixed Optimizer Entry Time Parsing
- **✅ Fixed optimizer failure with ISO format entry_time**
  - Issue: TradeOptimizer expected datetime objects but entry_time is stored as ISO strings
  - Fixed: Added pd.to_datetime() parsing for ISO format strings in prepare_training_data
  - Result: Optimizer now correctly handles trades from trade_tracker
  - Line: src/trade_optimizer.py:153-161

#### Fixed Backtest Client Access Errors
- **✅ Fixed "AttributeError: 'NoneType' object has no attribute 'using_fallback'"**
  - Issue: TradeSimulator.get_results() accessed client.using_fallback without None check
  - Fixed: Added defensive None check before accessing client properties
  - Result: Backtest completes successfully even if client is None
  - Line: main.py:2262-2264

#### Fixed Questrade Client Initialization
- **✅ Added error handling for client initialization failures**
  - Issue: Invalid Questrade tokens caused uncaught exceptions
  - Fixed: Wrapped client creation in try/except with fallback initialization
  - Result: App gracefully falls back to yfinance when Questrade fails
  - Lines: main.py:7291-7300

#### Fixed Backtest "No Trades" Issue
- **✅ Fixed backtest warmup period preventing trades**
  - Issue: Warmup period of 200+ bars consumed all data in short backtests
  - Fixed: Removed warmup for backtests (trades from bar 1)
  - Live trading warmup reduced from 200 to 30 bars
  - Result: Backtests now generate trades as expected
  - Line: main.py:2032-2037

- **✅ Added comprehensive signal generation diagnostics**
  - Added detailed logging showing why buy signals are/aren't generated
  - Shows breakdown of each condition's success rate
  - Helps identify overly restrictive parameter combinations
  - Provides actionable warnings when no signals are generated
  - Line: main.py:1488-1545

#### Notes on Questrade Authentication
- **Important**: The Questrade refresh token in `trading_settings.json` needs to be valid
- If authentication fails, the system automatically falls back to Yahoo Finance (yfinance)
- To get a valid Questrade token: https://www.questrade.com/api/home
- The current token format appears invalid - the app will use yfinance fallback

### 🐛 PREVIOUS FIX: Timezone Issues Resolved - October 28, 2025

#### Fixed Timestamp Comparison Errors
- **✅ Fixed "Cannot compare tz-naive and tz-aware timestamps" errors**
  - Issue: yfinance returns timezone-aware timestamps, but code used timezone-naive datetime.now()
  - Fixed: Added timezone normalization in main.py for all DataFrame timestamp extractions
  - Lines fixed: 2038-2042 (backtest loop), 1629-1635 (spike detection loop)
  
- **✅ Fixed "Cannot subtract tz-naive and tz-aware datetime-like objects" errors**
  - Issue: BacktestTrade entry_time and exit_time had mixed timezone awareness
  - Fixed: Normalized timestamps before creating trade duration calculations
  - Result: Sharpe ratio and Calmar ratio calculations now work correctly

- **✅ Fixed spike_analyzer.py timestamp comparison errors**
  - Fixed _detect_ramping_effect method: Normalized spike timestamps before comparisons
  - Fixed _update_rolling_statistics method: Normalized reference times before filtering
  - Lines fixed: 1182-1197, 1471-1486

#### Replit Environment Setup
- **✅ Installed all dependencies via uv sync**
  - All 42 packages installed successfully
  - Validation script passes all tests
  
- **✅ Created Replit-specific workflow**
  - Shows validation status on startup
  - Provides clear instructions for local usage
  - Explains GUI limitations in cloud environment

### 🚀 MAJOR UPGRADE: Optimizer & Backtest System Overhaul - October 28, 2025

#### Critical Fixes - Data Leakage Eliminated
- **✅ Time-Aware Train/Test Split**: Completely rewrote TradeOptimizer to prevent data leakage
  - Previously: Random train/test split allowed model to "see the future"
  - Now: Chronological split (first 70% training, last 30% testing)
  - Added `time_aware_split()` method that respects temporal ordering
  - Prevents look-ahead bias and ensures models train only on past data

- **✅ Out-of-Sample Validation**: Added comprehensive validation metrics
  - New fields in OptimizationResult: `train_score`, `test_score`, `performance_degradation_pct`
  - Reports both in-sample and out-of-sample performance
  - Shows realistic performance expectations (e.g., "Train: 85%, Test: 72%, Degradation: 15%")
  - Warns users when performance degrades significantly out-of-sample

#### Advanced Optimization Features
- **✅ Walk-Forward Optimization**: Simulates real trading conditions
  - New method: `walk_forward_optimize(trades, window_size=60, step_size=30)`
  - Implements rolling window validation (train on months 1-3, test on month 4, repeat)
  - Returns average out-of-sample performance across multiple time windows
  - Prevents overfitting to specific market conditions

- **✅ Monte Carlo Simulation**: Statistical robustness testing
  - New method: `monte_carlo_test(trades, n_simulations=100)`
  - Uses bootstrap resampling to validate statistical significance
  - Provides 95% confidence intervals for profit and win rate
  - Example output: "Profit: 12.5% (95% CI: 8.2% to 16.8%)"

- **✅ Improved Bayesian Optimization**: More robust parameter search
  - Added intelligent fallback for small sample sizes (< 30 trades)
  - Uses median of top quartile profitable trades instead of model predictions
  - Prevents unstable recommendations from overfitting
  - Validates parameter bounds before optimization

#### Enhanced Backtest Metrics
- **✅ Advanced Risk Metrics**: Professional-grade performance analysis
  - **Sortino Ratio**: Uses only downside deviation (better than Sharpe for asymmetric returns)
  - **Calmar Ratio**: Annualized return / maximum drawdown percentage
  - **Value at Risk (VaR 95%)**: Expected loss in worst 5% of cases
  - **Conditional VaR (CVaR 95%)**: Average loss in worst 5% of cases  
  - **Maximum Consecutive Losses**: Longest losing streak tracking

- **✅ Fixed Sharpe Ratio Calculation**: Proper annualization
  - Now annualizes based on actual trade duration (entry_time to exit_time)
  - Intraday trades: Uses sqrt(252 * 6.5 / avg_trade_hours)
  - Multi-day trades: Uses sqrt(252 / avg_days)
  - Added epsilon guard (minimum 36 seconds) to prevent division by zero

#### System Improvements
- **✅ Dynamic Warmup Period**: Adaptive indicator initialization
  - New method: `calculate_dynamic_warmup_period()` in TradingStrategyCalculator
  - Calculates warmup as max(max_indicator_period * 2, 200)
  - Ensures all indicators (BB, RSI, ADX, MFI, VWAP, ATR) have sufficient data
  - Eliminates inconsistencies across different timeframes

#### Backwards Compatibility
- All changes are fully backwards compatible
- Existing code and configurations continue to work
- New features are opt-in (old methods still available)
- Clear migration path with comprehensive logging

### AI Optimizer Fixes - Earlier October 28, 2025
- **🐛 Fixed min_strength_increase_pct Error**: Removed obsolete parameter
- **✅ Fixed GUI Slider Update Issue**: Proper UI refresh after optimization
- **📊 Added Comprehensive Logging**: End-to-end parameter tracing
- **✅ All Validation Tests Pass**: Dependencies, modules, and MFI calculation verified

## User Preferences
- Conservative approach to spike filtering (avoid false positives)
- Comprehensive logging for debugging and analysis
- Configuration-driven behavior (avoid hard-coded values)
- Machine learning enhanced when training data available

## System Architecture

### UI/UX Decisions
The application features a Tkinter GUI with a modern popup-style interface for the Analytics tab. Metrics are clickable, leading to detailed dialogs. Data is presented in TreeViews with color-coding (e.g., green for high-quality spikes, red for low). UI components like buttons are minimalist for performance. GUI performance has been optimized by reducing update frequencies, simplifying styling, and throttling chart updates.

### Technical Implementations
- **ML Model Persistence**: The `ModelRepository` class handles saving and loading trained RandomForest classifiers and StandardScaler models using `joblib` for efficient serialization. Models are stored in `data/models/` and auto-load on startup and auto-save after training.
- **AI Integration Layer**: A `GeminiAdvisor` service stub is in place for future integration with the Google Gemini API (Firebase AI Logic) to facilitate AI-powered settings optimization.
- **Performance Optimizations**: Reduced GUI update frequencies, optimized chart rendering (max 100 data points, `draw_idle()`, static grid/legend), migrated data structures to NumPy-backed `CircularBuffer` for time-series data, and implemented incremental TreeView updates.
- **Day Trading Mode**: Provides aggressive intraday settings with adaptive `spike_window`, reduced warmup, 1-min candles, tight risk management, short cooldowns, relaxed spike thresholds, and focused indicators.
- **Spike Detection & Filtering**:
    - **Root Spike Detection**: Requires positive price momentum (`price_roc > 0`) and utilizes RandomForest ML models for quality, root spike, and combination detection.
    - **Buy Spike Configuration**: Configurable parameters for minimum quality and magnitude.
    - **Piggyback Prevention**: Configurable `spike_reuse_cooldown_minutes` and `spike_cooldown_stddev_threshold` prevent re-trading the same spike.
    - **Spike Cooldown Override**: Requires new spikes to exceed previous ones by a configurable standard deviation threshold (z-score comparison) to prevent duplicate trades.
    - **Prototypical Spike System**: Maintains rolling statistics (mean, stddev of last 100 spikes) for each symbol/spike_type pair.
- **AI-Powered Settings Optimizer**: A comprehensive ML-based parameter optimization system that uses backtest results as the primary data source. It captures complete parameter snapshots for ML training, utilizes Random Forest for parameter importance, Bayesian Optimization for efficient parameter space exploration, and Association Rule Mining for discovering winning Signal Rules combinations. It considers multiple objectives (profit, win rate, risk), includes overfitting protection, and features an adaptive learning mode for performance drift detection. A dedicated GUI tab ("🤖 AI Optimizer") displays confidence scores, expected improvement, and allows one-click application of optimized settings.
- **Configuration System**: A centralized `config_validator.py` handles validation, type safety, range validation, and legacy parameter migration for all trading parameters, externalized in `trading_settings.json`.

### Feature Specifications
- **Trading Signal Analysis**: Uses machine learning to analyze market spikes for trading signals.
- **Intelligent Spike Filtering**: Prevents over-trading on market spikes.
- **Day/Swing Trading Modes**: Supports different trading styles with optimized parameter sets.
- **Comprehensive Notifications**: Provides detailed signal information including all 8 ROC metrics (Price, RSI, OBV, MFI, Bollinger Position, Percent B, VWAP, Volume) and raw indicator values in Windows toast notifications.
- **Intra-Day Backtesting**: Allows backtesting within a single day using near-real-time data including extended hours trading.

### System Design Choices
- **Modularity**: Core components include `config_validator`, `spike_analyzer`, `questrade_client`, `spike_labeler`, and `trade_tracker`.
- **Configuration-Driven**: All critical trading parameters are externalized in `trading_settings.json`.
- **ML Integration**: RandomForest classifiers are used for spike detection and quality gating.
- **Windows Desktop Application**: Designed to run locally on Windows with Python 3.11+ using Tkinter for the GUI.

## External Dependencies
- **Python Libraries**: `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `requests`, `yfinance`, `Pillow`, `joblib`, `bayesian-optimization`, `scikit-optimize`, `mlxtend`
- **Package Manager**: `uv` for Python dependency management
- **Broker API**: Questrade (`questrade_client.py`)
- **Future Integrations**: Google Gemini API / Firebase AI Logic (placeholder ready in `src/gemini_advisor.py`)