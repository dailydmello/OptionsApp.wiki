Welcome to the OptionsApp wiki!
# Options Tutor
The Options Tutor is an app that teaches novice traders about options trading. The app allows the user to save and simulate profits of various option strategies such as a long call, long put, naked call, and naked put.

## Audience
People who want to learn about options trading can use this tool to practice and conduct proper research before implementing option strategies on real stocks with real money. Users must have a basic background in finance/stock trading and be comfortable using terms such as profit, cost, break-even point, and risk. If not, don't worry, a few helpful links are provided in the help section. This app is open to any age group as this is a tool for simulation and no real trades are conducted.
​
## Experience
A user opens the app and wants to evaluate different option strategies, to see which one will maximize/protect their profits. Through this app, they can assess which option strategy is best for them and make an informed choice. A graph/chart is produced that has all the profit/risk calculations done for you, ready to be analyzed. 

# Technical
## Models
### Stock Data Model  
    var _open: String?  
    var _high: String?  
    var _low: String?  
    var _close: String?  
    var _volume: String?  
    var _timeStamp: Date  
- Will use Aplha Vantage API to populate this models

### Calculation Data Model  
    underlyingTicker: String?  
    underlyingPrice: String?  
    strikePrice: String?  
    strategyTitleLabel: String?  
    strategy: Double?  
    numOfContracts: String?  
    modificationTime: String?  
    expiryDate: String?  
    entryCost: String?  
    callPrice: String?  
    strategy: Double?  
    numOfContracts: String?  

## Views
[[images/Views.jpg]]
## Controllers
### Saved Calculation View Controller
Tableview of previous calculations
### Calculator View Controller
User inputs stock and option data, and calculates cost/premium
### Graph View Controller
Graph of profit/loss, breakeven point, strike price

## Other 
Charts Library  
Alpha Vantage API  
AppDelegate/Delegate  
CoreData Model  
CoreData Helper   
Styling Assets(logo, colour palette)  
​
# Weekly Milestone
## Week 1 - Usable Build
- Build UI Views for Past Calcs/Calculator/Graph
- Tableview
- Develop viewcontrollers and models, hook up UI elements
- Import API data properly into struct/dictionary
- Develop calculation model 
​
## Week 2 - Finish Features
- Format calculation data for charts library to use and display
- Implement coredata to have data persistence of calculations
- Begin user testing
​
## Week 3 - Polish
- Fix crashes and continue user testing
- Polish fonts, constraints, colours
- Build and Ship to apple store
