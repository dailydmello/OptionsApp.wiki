# Options Profit Calculator
The options profit calculator allows traders to simulate future profits and evaluate various option strategies such as a long call, long put, naked call, and naked put.

What are these tools?
Hints/Advice/Definitions on picking the proper strategy
-Proper definitions of different strategies and the pros/cons/risk of each
Realtime Data on Stocks/Options
-Realtime stock price information
-User inputs for Call/Puts information associated with selected stock
Charts/Graphs Analysis of Strategy
-Numerically and graphically simulate the option strategy and display profits/loss as stock price moves
-Calculate break-even point
-Save Calculations

## Audience
[Who cares/uses it? Why?]
People who take part in option trading can you this tool to evaluate different trading strategies and conduct proper research before implementing strategy on real stocks with real money. Users must have a basic background in finance/stock trading and must be comfortable using terms such as profit, cost, break-even point, and risk. This app is open to any age group as this is a tool for simulation and no real trades are conducted.
​
## Experience
A user opens the app and wants to evaluate different option strategies, to see which one will maximize their profits. Through this app, they can assess which option strategy is best for them based on purchase price, risk, and future profits/loss. A graph/chart is produced that has all the profit/risk calculations done for you.

# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
‘Stock’ Core Data Model
	- ‘thumbnailImage: UIImage’ (optional)
	- ‘stockTicker: String’
	- ‘stockOpen: Float’
	- ‘stockHigh: Float’
	- ‘stockLow: Float’
	- ‘stockClose: Float’
	- ‘stockVolume: Int’
	- ‘stockTimeframe: Date()’

Call Core Data Model
	- ‘callTicker or stockTicker: String’
	- ‘callStrikePrice: Float’
	- ‘callExpiry: Date()’
	- ‘numOfCallContracts: Int’
Note: No API so don't necessary need model

Put Core Data Model
	- ‘putTicker or stockTicker: String’
	- ‘putStrikePrice: Float’
	- ‘putExpiry: Date()’
	- ‘numOfPutContracts: Int’
Note: No API so don't necessary need model

Plot Profit Data Model
- ‘Profit: Float’
- ‘Cost: Float’
- ‘numOfContracts: Float’
- ‘breakEvenPoint: Float’
- ‘underlyingPrice: Float’

Plot Risk Data Model
Do I Need a model for this or can I do this in a controller?

## Views
## Controllers
[What controllers will we need? What will they do?]
SavedCalculation Controller
-Tableview of previous controllers
Set Parameters Controller
-Have the main screen where user can input stock and option data
GraphView Controller
-Graphs the profits/loss


## Other
[Any other frameworks / things we will need? Helpers? Services?]
Charts Library
Alpha Vantage API
Constants Supporting File
AppDelegate/Delegate
CoreData Helper
​
# Weekly Milestone
## Week 4 - Usable Build
- Build UI Views for Past Calcs/Calculator/Graph
-Tableview
- Develop viewcontrollers and models, hook up UI elements
- Import API data properly into struct/dictionary
- Develope Profit model to do calculations properly
- Package Data for charts library to use and display
- Do coredata to have phone storage of calculations
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- task 1
- task 2
- task 3
- [...]
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- task 1
- task 2
- task 3
- [...]