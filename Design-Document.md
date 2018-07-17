#StockPicker
The stock picker app allows the user to get real time price data and news related to the company’s stock in a user friendly interface. The user can also build and simulate a simple portfolio.

## Audience
[Who cares/uses it? Why?]
The audience for this app are beginner and intermediate traders who need information to evaluate companies for investments.
​
## Experience
A user opens the app... [complete this thought]
A user opens the app and has a table view of selected stocks. After selecting a stock, the user will be directed to the stock’s price graph, high’s/low’s and news about the company. The user can then display different company stocks on the same graph to spot trends and build a simple portfolio.
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
Stock Data will be provided by Alpha Vantage API
News Data
The graphs will be developed using an existing iOS charts library

## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]

Initial View - list of stocks
Stock Profile of selected stock
Comparison view
Stock Portfolio Picker View

## Controllers
[What controllers will we need? What will they do?]
InitialVC
StockProfileVC
CompareStockVC
Portfolio VC

## Other
[Any other frameworks / things we will need? Helpers? Services?]
​
# Daily Milestone
## Tuesday - Starting Code
- Import stock data from API and create data model 
- Complete Initial VC
- Create graph using chart library and data model
- Display graph on Stock Profile VC
- Complete Stock Profile VC
​
## Wednesday - Usable Build
[List of tasks to complete the implementation of features]
- Complete Stock Profile VC if behind
- Compare two graphs on same view
 - Work on Compare Stock VC
​
## Thursday - Feature Complete
[List of tasks needed to polish and ship to the app store]
- Complete Compare Stock VC
- Complete Portfolio VC
- Integrate All
- Testing

## Friday - Polish
[List of tasks needed to polish and ship to the app store]
- Make design clean and bug free