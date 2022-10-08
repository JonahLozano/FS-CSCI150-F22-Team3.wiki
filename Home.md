# FantasyStock - CSCI 150 FALL 2022 Project
##### Table of Contents  
[Introduction](#introduction)  
[Description](#description)  
[Requirements](#requirements)  
[Diagrams](#diagrams)    

## 1. Introduction

### 1.1 Purpose
FantasyStock is a web-based game that allows users to create groups where they can compete against each other by picking stocks in the stock market and seeing which collection of stocks grows the most within a defined amount of time. We call these groups leagues, and in addition to creating them, we will also be joining existing leagues. We'll also allow communication within each league, the ability to add people, and customization of your profile.

### 1.2 Scope
FantasyStock is an application for anyone interested in the stock market; these people can range from people who have never heard the term stock market to professionals who deal with it for a living. We provide the ability for the unsure to test hypothetical situations in a gamified manner. Users will be able to create an account, create or join a league, and be able to communicate with others within leagues.

### 1.3 Overview
This wiki is intended to cover the critical aspects of this project's scope. Sections are broken down to explain the design, functionality, and software development tools used to build FantasyStock. This wiki is intended for developers to understand the reasoning behind how features are prioritized and broken down.

## 2. Description
### 2.1 Components
There are five main components to FantasyStock: the client, server, database, and the stock & news API.

#### 2.1.1 The Client
The client, or front end, will utilize HTML5, CSS3, JavaScript, and React.js to present a pleasant and interactive experience for the user.

#### 2.1.2 The Server
The server is the in-between for the front end and the database. The MongoDB database is connected to the server and will provide information to the server, which will then push to the client. Express and mongoose will assist in the development of backend operations. The whole backend will be done in Node.js.

#### 2.1.3 The Database
The database will be MongoDB, and information will be requested from the database by node.js functions to request user data, league data, and comment data.

#### 2.1.4 The Stock API
FantasyStock will use the stock API to get up-to-date, within a day, information on the stock market. The API will return JSON data that must be parsed and formatted on the front end. An example of an API call will result in the following JSON:
```{
    "Meta Data": {
        "1. Information": "Intraday (5min) open, high, low, close prices and volume",
        "2. Symbol": "IBM",
        "3. Last Refreshed": "2022-10-05 20:00:00",
        "4. Interval": "5min",
        "5. Output Size": "Compact",
        "6. Time Zone": "US/Eastern"
    },
    "Time Series (5min)": {
        "2022-10-05 20:00:00": {
            "1. open": "125.9300",
            "2. high": "125.9300",
            "3. low": "125.9300",
            "4. close": "125.9300",
            "5. volume": "204"
        },
        "2022-10-05 19:55:00": {
            "1. open": "125.9300",
            "2. high": "125.9300",
            "3. low": "125.9300",
            "4. close": "125.9300",
            "5. volume": "200"
        },
        "2022-10-05 18:40:00": {
            "1. open": "125.9300",
            "2. high": "125.9300",
            "3. low": "125.9300",
            "4. close": "125.9300",
            "5. volume": "145"
        },
        "2022-10-05 17:10:00": {
            "1. open": "125.7400",
            "2. high": "125.7400",
            "3. low": "125.7400",
            "4. close": "125.7400",
            "5. volume": "101"
        },
        "2022-10-05 17:00:00": {
            "1. open": "125.7400",
            "2. high": "125.7400",
            "3. low": "125.7400",
            "4. close": "125.7400",
            "5. volume": "459"
        }
    }
}
```

#### 2.1.5 The News API
FantasyStock will use the news API to get up-to-date, within a day, information on business-related news. The API will return JSON data that must be pared and formatted on the front end. An example of an API call will result in the following JSON:
```{
"status": "ok",
"totalResults": 69,
-"articles": [
-{
-"source": {
"id": "the-wall-street-journal",
"name": "The Wall Street Journal"
},
"author": "Cara Lombardo and Alexa Corse",
"title": "Elon Musk and Twitter at Odds Over Terms of Agreement to Close Deal - The Wall Street Journal",
"description": "The billionaire and the social-media platform are hashing out conditions tied to financing and dropping litigation over the stalled takeover.",
"url": ["https://www.wsj.com/articles/elon-musk-and-twitter-discussed-price-cut-to-44-billion-takeover-in-recent-weeks-11665017788"](https://www.wsj.com/articles/elon-musk-and-twitter-discussed-price-cut-to-44-billion-takeover-in-recent-weeks-11665017788),
"urlToImage": ["https://images.wsj.net/im-638143/social"](https://images.wsj.net/im-638143/social),
"publishedAt": "2022-10-06T02:30:00Z",
"content": "Representatives of Elon Musk and Twitter Inc. are still grappling with terms of an agreement that would enable the \r\npurchase of the social-media company to proceed, continuing a monthslong drama sur… [+480 chars]"
},
-{
-"source": {
"id": null,
"name": "CNBC"
},
"author": "Carmen Reinicke",
"title": "Stock futures tick up slightly on Wednesday after two-day market rally ends - CNBC",
"description": "Here's how stock futures are trading after Wednesday's market slip.",
"url": ["https://www.cnbc.com/2022/10/05/stock-futures-are-flat-on-wednesday-after-two-day-market-rally-ends.html"](https://www.cnbc.com/2022/10/05/stock-futures-are-flat-on-wednesday-after-two-day-market-rally-ends.html),
"urlToImage": ["https://image.cnbcfm.com/api/v1/image/107128598-gettyimages-1428716933-dscf7684_3e023f53-0424-4f88-8600-9825d974a1fb.jpeg?v=1665007289&w=1920&h=1080"](https://image.cnbcfm.com/api/v1/image/107128598-gettyimages-1428716933-dscf7684_3e023f53-0424-4f88-8600-9825d974a1fb.jpeg?v=1665007289&w=1920&h=1080),
"publishedAt": "2022-10-06T01:57:00Z",
"content": "U.S. stock futures were slightly higher Wednesday evening after falling in the regular trading session and breaking a massive two-day rally.\r\nDow Jones Industrial Average futures rose by 37 points, o… [+1558 chars]"
},
-{
-"source": {
"id": null,
"name": "KCCI Des Moines"
},
"author": "Todd Magel",
"title": "Patients and loved ones express concern as MercyOne deals with IT outage - KCCI Des Moines",
"description": "On Wednesday, patients and their families at MercyOne Medical Center in West Des Moines say they are watching their caregivers keeping paper records.",
"url": ["https://www.kcci.com/article/des-moines-iowa-mercyone-patients-share-concerns-amid-hospital-it-issues/41536968"](https://www.kcci.com/article/des-moines-iowa-mercyone-patients-share-concerns-amid-hospital-it-issues/41536968),
"urlToImage": ["https://kubrick.htvapps.com/vidthumb/794ef63f-78c5-4132-858c-7f328b022be7/794ef63f-78c5-4132-858c-7f328b022be7_image.jpg?crop=0.781xw:0.780xh;0,0&resize=1200:*"](https://kubrick.htvapps.com/vidthumb/794ef63f-78c5-4132-858c-7f328b022be7/794ef63f-78c5-4132-858c-7f328b022be7_image.jpg?crop=0.781xw:0.780xh;0,0&resize=1200:*),
"publishedAt": "2022-10-06T01:53:00Z",
"content": "DES MOINES, Iowa —Parts of MercyOne's computer system are currently offline.\r\nOn Monday, MercyOne sent a statement to KCCI, regarding an \"IT security incident,\" that caused them to take some of their… [+2524 chars]"
},
-{
-"source": {
"id": null,
"name": "Investor's Business Daily"
},
"author": "Investor's Business Daily",
"title": "Dow Jones Futures Rise: Market Rally At Pivotal Point; Tesla, Enphase Fall | Investor's Business Daily - Investor's Business Daily",
"description": "Tesla fell as Musk's Twitter saga isn't over. Several stocks flashed buy signals.",
"url": ["https://www.investors.com/market-trend/stock-market-today/dow-jones-shows-resilience-market-rally-at-pivotal-point-tesla-enphase-fall/"](https://www.investors.com/market-trend/stock-market-today/dow-jones-shows-resilience-market-rally-at-pivotal-point-tesla-enphase-fall/),
"urlToImage": ["https://www.investors.com/wp-content/uploads/2018/05/Stock-bullBearFrankfurt-01-adobe.jpg"](https://www.investors.com/wp-content/uploads/2018/05/Stock-bullBearFrankfurt-01-adobe.jpg),
"publishedAt": "2022-10-06T01:37:00Z",
"content": "Dow Jones futures rose modestly overnight, along with S&amp;P 500 futures and Nasdaq futures. The stock market rally attempt showed resilience Wednesday. The major indexes fell sharply Wednesday morn… [+8797 chars]"
}
]
}
```

## 3. Requirements
### 3.1 Functional Requirements
#### 3.1.1 Functional Requirement 1
ID: FR1  
Title: User Registration  
Description: If a user intends to use FantasyStock, they must register with us, and this will be done using their google account.  
Rationale: So the user will have an account to participate with throughout the application.  
Dependencies: None  

#### 3.1.2 Functional Requirement 2
ID: FR2  
Title: User Login  
Description: If a user has registered, the user should be able to log in. The user can do this through the google account they registered with when they made their account.  
Rationale: So the user has an account they can use.  
Dependencies: FR1  

#### 3.1.3 Functional Requirement 3
ID: FR3  
Title: Create League  
Description: Let users create leagues so that they can participate in games.  
Rationale: So users can participate in the main functionality we provide.  
Dependencies: None  

#### 3.1.4 Functional Requirement 4
ID: FR4  
Title: Join League  
Description: Let users join leagues so that they can participate in a game.  
Rationale: So users can participate in the main functionality we provide.  
Dependencies: FR3  

#### 3.1.5 Functional Requirement 5
ID: FR5  
Title: Add Friend  
Description: Let the users add friends they know from real life or have met in a league.  
Rationale: To allow users to see what leagues their friends are in without looking through every league.  
Dependencies: FR2  

#### 3.1.6 Functional Requirement 6
ID: FR6  
Title: Remove Friend  
Description: Let the user destroy friendships with people they know from real life or have met in a league.  
Rationale: To allow the user one more way to remove someone from their life.  
Dependencies: FR5  

#### 3.1.6 Functional Requirement 7
ID: FR7  
Title: View Friends  
Description: Let the user view everyone on their friend list.  
Rationale: To allow the user to catalog everyone they have added.  
Dependencies: FR5  

#### 3.1.6 Functional Requirement 8
ID: FR8  
Title: View Registered Leagues  
Description: Let the user view all the leagues they currently participate in within FantasyStock.  
Rationale: To allow the user to catalog every league they are in within FantasyStock.  
Dependencies: FR3  

#### 3.1.6 Functional Requirement 9
ID: FR9  
Title: Search Active Leagues  
Description: Let the user search for new leagues.  
Rationale: To allow the user to catalog every league, they can join.  
Dependencies: FR3  

#### 3.1.6 Functional Requirement 10
ID: FR10  
Title: Edit Profile  
Description: Let the user edit their profile by changing their username and bio.  
Rationale: To allow the user to change their username and bio.  
Dependencies: FR2  

#### 3.1.6 Functional Requirement 11
ID: FR11  
Title: View Profile  
Description: Let the user view their profile to know what it looks like within FantasyStock.  
Rationale: To allow the user to view their profile.  
Dependencies: FR2  

#### 3.1.2 Functional Requirement 12
ID: FR12  
Title: User Logout  
Description: Let the user logout of their profile.  
Rationale: To allow the user to logout.  
Dependencies: FR1  

#### 3.1.2 Functional Requirement 13
ID: FR13  
Title: View Store  
Description: Let users view icons for sell on the store.  
Rationale: To allow users to view all the icons available for purchase.  
Dependencies: FR1  

#### 3.1.2 Functional Requirement 14
ID: FR14  
Title: Accept Friend Request  
Description: Let users pick who adds them as a friend.  
Rationale: To allow users to accept friend requests from others.  
Dependencies: FR1  

#### 3.1.2 Functional Requirement 15
ID: FR15  
Title: Decline Friend Request  
Description: Let users pick who doesn't add them as a friend.  
Rationale: To allow users to decline friend requests from others.  
Dependencies: FR1  

#### 3.1.2 Functional Requirement 16
ID: FR16  
Title: Direct Message  
Description: Let users message friends.  
Rationale: To allow users to communicate with friends.  
Dependencies: FR1  

#### 3.1.2 Functional Requirement 17
ID: FR17  
Title: View Message  
Description: Let users view all direct messages from one place.  
Rationale: To allow users view all their communications with friends.  
Dependencies: FR1  

#### 3.1.2 Functional Requirement 18
ID: FR18  
Title: Post Comment  
Description: Let users post comments on leagues.  
Rationale: To allow users to post comments on leagues.  
Dependencies: FR1, FR3  

#### 3.1.2 Functional Requirement 19
ID: FR19  
Title: Edit Comment  
Description: Let users edit their own comments.  
Rationale: To allow the user to make changes to their comment if they made a mistake.  
Dependencies:  

#### 3.1.2 Functional Requirement 20
ID: FR20  
Title: Reply Comment  
Description: Let users reply to others comments.  
Rationale: To allow the user to have a conversation with others.  
Dependencies: FR1, FR3  

#### 3.1.2 Functional Requirement 21
ID: FR21  
Title: Delete Comment  
Description: Let users delete their comment.  
Rationale: To allow users to delete a record of something they said.  
Dependencies: FR1, FR3  

#### 3.1.2 Functional Requirement 22
ID: FR21  
Title: View Comments  
Description: Lets the users view all the comments on a league.  
Rationale: To allow users to view all comments.  
Dependencies: FR1, FR3  

#### 3.1.2 Functional Requirement 23
ID: FR23  
Title: Buy from Store  
Description: Lets the users buy icons from the store.  
Rationale: To allow the user to purchase icons.  
Dependencies: FR13  

#### 3.1.2 Functional Requirement 24
ID: FR24  
Title: Dark Mode  
Description: Lets the users toggle dark mode.  
Rationale: To allow the user to have the option between dark mode and light mode.  
Dependencies: FR1  

### 3.2 Tools and Languages
- Frontend
  - HTML5
  - CSS3
  - React.js
    - axios
    - react
    - react-dom
    - react-redux
    - react-router-dom
    - react-scripts
    - web-vitals
- Backend
  - Node.js
    - body-parser
    - connect-mongo
    - dotenv
    - express
    - express-session
    - mongoose
    - mongoose-findorcreate
    - node-schedule
    - passport
    - passport-google-oauth20
    - request
  - MongoDB

## 4. Diagrams
### 4.1 Use Case Diagram
![Diagram](https://i.imgur.com/YPfMYi0.png)
### 4.2 Wireframe
### 4.3 Site Map
![Diagram](https://i.imgur.com/noJN7fa.png)