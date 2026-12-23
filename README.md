# Every Airline, Through Three Lenses

A Power BI report on the global airline industry: 12,188 airlines, 59,627 routes, 2,983 airports, 20,815 passenger reviews and 919 safety events in one model, analysed through network reach, passenger reputation and safety record. It matters because the three sources barely overlap: only 90 airlines (0.7%) have routes, matched reviews and a safety record at the same time, so a ranking built on one lens is usually describing a different set of airlines than the ranking next to it.

## Overview

| Data | Count |
| --- | --- |
| Airlines | 12,188 (2,545 active, 9,643 defunct) |
| Unique routes | 59,627 |
| Airports served | 2,983 |
| Passenger reviews | 20,815 (19,876 matched to an airline) |
| Safety events | 919 (394 fatal, 8,940 fatalities, 478 hull losses) |

The report reads the industry through three lenses:

- **Network**: how far each airline reaches, through routes, airports, distance and international share.
- **Reputation**: what passengers say, across seven review categories and five cabin classes.
- **Safety**: 919 recorded events and what came out of them.

Active and defunct airlines can be switched on every page. The report runs from P00 to P15, and P00 is the index.

## dashboard photos

![P00 Home](dashboard photos/P00.png)

*P00 Home: the three lenses, the headline counts and the route into every page.*

![P01 Executive Summary](dashboard photos/P01.png)

*P01 Executive Summary: 12 global KPIs, lens coverage by data source, and reviews and average rating by year.*

![P03 Network Overview](dashboard photos/P03.png)

*P03 Network Overview: airline ranking by routes, distance bands and a bubble map of home countries.*

![P11 Traveller and Cabin](dashboard photos/P11.png)

*P11 Traveller and Cabin: satisfaction by traveller type, reviewer geography, seasonality and rating distribution by cabin class.*

![P13 Safety Deep Dive](dashboard photos/P13.png)

*P13 Safety Deep Dive: event type by period, event mix for active and defunct airlines, airline age at the event and a decomposition tree down to the airline.*

![P07 Airline Scorecard](dashboard photos/P07.png)

*P07 Airline Scorecard: all three lenses in one row per airline, and rating against accident rate in four quadrants.*

![P14 Risk vs Reputation](dashboard photos/P14.png)

*P14 Risk vs Reputation: what the health score is made of, routes against rating with accidents as bubble size, and the ranked scorecard.*

![P15 Data Quality and Documentation](dashboard photos/P15.png)

*P15 Data Quality and Documentation: the nine validation checks, review matching, imputation rates and the decision log.*

The `dashboard photos/` folder also holds P02, P04, P05, P06, P10 and P12. P08 is a drill-through page and P09 is the airport explorer, so neither has a standalone screenshot here.

## Key findings

1. **Only 90 airlines appear in all three lenses.** That is 0.7% of 12,188, and 53 of them have 30 or more reviews. Fair three-lens comparison rests on that small group; everywhere else the report labels which lens is missing.
2. **Defunct airlines carry more risk than their share of the market.** They hold 17.5% of routes but 33.1% of accidents, and their crash share is 44% against 33% for active airlines.
3. **Ratings fell after 2020.** The average is 5.01 out of 10 with 43.4% of reviewers recommending. Before 2020 the average was 5.60; from 2020 it is 3.32, and 2021 is the lowest year at 2.77.
4. **Wi-Fi is the weakest category and cabin staff the strongest.** Wi-Fi scores 2.22 out of 5 and cabin staff 3.05. Economy averages 4.80 against 6.29 for Business and 6.32 for First.
5. **Value for money drives recommendation.** Passengers who score value 4 or 5 recommend 10.2 times more often (92.8% against 9.1%), and Economy is 75.4% of all reviews, so the weakest cells sit where most passengers are.
6. **The network is short-haul.** 350 airlines have route data across 2,983 airports. 53.0% of routes are international, the average length is 1,921 km, and 58.2% of routes are under 1,500 km. Ryanair leads with 2,484 routes, ahead of American (2,354) and United (2,180).
7. **Home market shapes the picture.** The United States has 12,784 routes, only 26.6% international, and rates 3.87. China rates 6.22 on 7,061 routes. Countries under 30% international average 4.33; those over 70% average 5.38.
8. **Safety events are falling.** 206 events in 2005-2009, 138 in 2020-2024. Crash alone is 36.5% of events and the top three types reach 68.3%, so prevention has a narrow target.
9. **Accident exposure rises with age, and clusters early.** Accidents per airline run at 0.01 for airlines 0-2 years old and 0.46 at 50 years and over, while the 0-4 age band alone holds 98 events and the median airline age at an event is 20 years.
10. **The cross-lens scorecard separates reputation from risk.** Of 83 airlines with enough reviews, 22 are Star, 20 Loved but risky, 20 Safe but disliked and 21 on the Watch list. The health score, weighted 40 reputation / 40 safety / 20 network, puts China Southern first at 85.6, then Azul at 84.9 and Lufthansa at 84.7.
11. **Fleet is the thinnest lens.** 159 aircraft types appear and the Airbus A320 leads with 13,792 routes, ahead of the 737-800 on 9,909, but fleet data covers only 23 airlines (0.2%), so aircraft comparisons stay directional.

## Data model

| Table | Type | What it holds |
| --- | --- | --- |
| `DimAirlines` | Dimension | One row per airline: name, active or defunct status, home country, start year |
| `Dim_Airport` | Dimension | Airport, city, country and IATA code |
| `Dim_Date` | Dimension | Calendar table behind the date axes and the review cutoff |
| `Fact_Routes` | Fact | One row per route, with origin, destination, distance and international flag |
| `Fact_Reviews` | Fact | One row per passenger review, with category scores, cabin and traveller type |
| `Fact_Accidents` | Fact | One row per safety event, with event type, fatalities and hull loss |
| `Bridge_Route_Equipment` | Bridge | Many-to-many bridge between routes and aircraft types |
| `Airport Pick`, `Direction`, `Top N`, `Min Reviews`, `Min Routes` | Parameters | Thresholds and selections the measures read |

`Dim_Airport` reaches `Fact_Routes` twice: once on `origin_iata` as the active relationship, and once on `dest_iata` as an inactive one. Outbound counts use the active relationship; inbound counts switch it with `USERELATIONSHIP`, so an airport can be measured as a destination without duplicating the fact table or adding a second airport table.

Routes and aircraft types are many-to-many, since a route can list several equipment codes and an aircraft type flies many routes. `Bridge_Route_Equipment` resolves that, which is why the aircraft pages warn that shares can add up to more than 100%.

The source is an Excel workbook, cleaned in Power Query: route ids are added, distance bands are derived, the source Y/N codeshare flag becomes a text flag, and city and country are removed from the fact table so they live only in `Dim_Airport`.

## Pages

| Page | Name | What it answers |
| --- | --- | --- |
| P00 | Home | Index of the report: the three lenses, headline counts and a link to every page |
| P01 | Executive Summary | Global KPIs across network, reputation and safety, and how many airlines each source covers |
| P02 | Reviews by Date | Old period against new period around a 1 January 2024 cutoff |
| P03 | Network Overview | Routes, reach, distance and international share, with a ranking table and a home-country bubble map |
| P04 | Country Summary | How home markets compare, with a minimum-reviews filter so thin countries do not rank |
| P05 | Reviews Analysis | Reviews by year, category and cabin class, with the weakest and strongest categories |
| P06 | Safety Analysis | Events by type, by five-year period and by outcome |
| P07 | Airline Scorecard | All three lenses in one row per airline, plus the rating against accident rate quadrants |
| P08 | Airline Profile | Drill-through target: opens in place from a row on P07 or P09, with Back restoring filters, sort and scroll |
| P09 | Airport and Route Explorer | Airports, hubs and route types, with a Routes out / Routes in toggle |
| P10 | Aircraft and Equipment | Which aircraft types are flown, and how much fleet data exists |
| P11 | Traveller and Cabin | Who is unhappy: cabin class, traveller type, reviewer country and season |
| P12 | Airline Lifecycle | When airlines start, how long they survive and when they end |
| P13 | Safety Deep Dive | Event type by period, airline age at the event, shared events and a decomposition tree down to the airline |
| P14 | Risk vs Reputation | A composite health score, the three parts behind it, and routes against rating with accidents as bubble size |
| P15 | Data Quality and Documentation | The nine validation checks, review matching, imputation rates and the decision log |

## How it is built

Every page is a single **HTML Content** visual driven by one long DAX measure that returns the whole page as a string: markup, CSS and JavaScript together. The measure builds the HTML, packs the data into delimited strings, and a short script inside the visual unpacks them in the browser and draws the charts.

The shape of a page measure, simplified:

```dax
P09 HTML =
VAR _rows  = /* data gathered and packed into delimited strings */
VAR _html  =
    "<style>/* page CSS, EgyptAir palette */</style>" &
    "<div class='page'>" &
    "  <header>...</header>" &
    "  <div id='chart'></div>" &
    "  <script>/* unpack the strings, draw, wire hover cards */</script>" &
    "</div>"
RETURN
    _html
```

A native Power BI visual gives a fixed set of marks, a theme that overrides parts of the colour choices, and a tooltip layer you cannot fully control. Inside an HTML Content visual the page is yours: exact layout, hover cards on every field, row clicks that open the airline profile in place, and one visual per page that behaves identically wherever it is placed. That is why the interaction and the drill-throughs live inside the measure rather than in native visuals. The trade-off is that a page has no visual editor; it is code, and it is maintained as code.

Two practical constraints shaped the build:

- A measure this long has to be pasted in pieces. Pasted whole, it can arrive truncated in the formula bar and fail with `The syntax for '' is incorrect`. Each page is pasted in sections, and a page can also be split into a few measures that build parts of the string before the final concatenation.
- Code pasted from rich text or chat can carry non-breaking spaces, which DAX rejects as an invalid token. Pasting from a plain `.txt` file avoids it.

Data is packed as delimited strings rather than as rows because the visual receives a single scalar value; the script parses the delimiters back into arrays before drawing.

The design is consistent across pages: navy `#002147` and `#00265D`, gold `#D49F00` and `#916700`, a blue ramp for magnitude, light background only. Every page carries the logo, the page title and a one-line purpose under it, and the KPI cards follow one spec so text sizes match from page to page.

## Data quality and limitations

The report is built to be read with its limits visible. Every figure that comes from a filtered subset says so on the page, not in a footnote.

All nine validation checks pass. Each one compares a headline figure with the same figure counted another way: the airline count against the master list (12,188), routes (59,627), fatal accidents (394), fatalities (8,940), hull losses (478), the active and defunct split, and old plus new reviews against the matched total (19,470 + 406 = 19,876). A pass means the model is internally consistent. It does not mean the source data is correct, and no page presents it as proof that it is.

| Limitation | Size | How the report handles it |
| --- | --- | --- |
| Reviews not linked to an airline | 939 of 20,815 (4.5%) | Kept in total reviews, never in airline averages |
| Reviews with an imputed category score | 84.5% (Wi-Fi 83%) | Averages and distributions use real values only |
| Airlines with no start year | 2,406 of 12,188 | Counted everywhere, left off the year axis |
| Fleet coverage | 23 airlines (0.2%) | Read as directional; no airline-to-airline fleet comparison |
| Missing traveller type | 53.2% of matched reviews | Shown as its own group, never merged into a real type |
| Unknown reviewer country | 165 countries known | Stays in the slicers, never ranked |
| Defunct airlines with no end year | 1,310 | Not placed on the timeline; counts are a lower bound |
| Airline age at the event | known for 692 of 919 events | Age charts use only those events and say so |
| Shared accident events | 0 events involve 2 or more airlines | A toggle for accidents excluding shared events |
| Partial final period | 2025-2026 | Marked with an asterisk on every chart and table |

Two more things a reader should know:

- Recent reviews are thin. Only 2.0% of reviews fall after 1 January 2024, so the newest period is read as a direction, not a trend.
- The top eight airlines by health score have no safety record at all. Their Safety score of 100 means no data, not proven safety, and the report says so where those airlines appear.

Where the source is thin, the report states the gap instead of filling it.

## Repository structure

```
.
├── README.md
├── Airlines.pbix
└── dashboard photos/
    ├── P00.png
    ├── P01.png
    ├── P02.png
    ├── P03.png
    ├── P04.png
    ├── P05.png
    ├── P06.png
    ├── P07.png
    ├── P10.png
    ├── P11.png
    ├── P12.png
    ├── P13.png
    ├── P14.png
    └── P15.png
```

## How to open the report

1. Install Power BI Desktop (Windows).
2. Open `Airlines.pbix`. The model opens populated, so the pages render without a refresh.
3. The pages use the HTML Content custom visual, which is a certified visual on AppSource. If Power BI asks for it on first open, add it from the visual gallery.
4. To refresh from the source workbook, point the Power Query source at your copy of the Excel file.

