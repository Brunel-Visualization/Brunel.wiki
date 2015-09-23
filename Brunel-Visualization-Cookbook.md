# Brunel Visualization Cookbook
Sometimes you just need a chart.  Below is a list of common charts including the Brunel syntax to produce them.  Click on the chart name to see a live graph and then substitute your own data.  For more details, read the the interactive [language tutorial] (http://brunel.jupyter.ninja:9080/brunel-service/docs/).

***
### Basic Charts
**[Bar of Counts](http://brunel.mybluemix.net/gallery_app/renderer?title=Bar+of+Counts&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+bar+x%28Region%29+y%28%23count%29&description=Number+of+states+for+each+region&width=400&height=400&control_height=0)** Number of states for each region

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') bar x(Region) y(#count)`

**[Bar of Means (sorted)](http://brunel.mybluemix.net/gallery_app/renderer?title=Bar+of+Means+%28sorted%29&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+bar+x%28Region%29+y%28Rain%29+mean%28Rain%29+sort%28Rain%29&description=Average+rainfall+for+each+region+sorted+by+the+average+value.&width=400&height=400&control_height=0)** Average rainfall for each region sorted by the average value.

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') bar x(Region) y(Rain) mean(Rain) sort(Rain)`

**[Horizontal Bars](http://brunel.mybluemix.net/gallery_app/renderer?title=Horizontal+Bars&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+bar+x%28Region%29+y%28Rain%29+mean%28Rain%29+sort%28Rain%29+transpose&description=Average+rainfall+bars+shown+horizontally&width=600&height=400&control_height=0)** Average rainfall bars shown horizontally

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') bar x(Region) y(Rain) mean(Rain) sort(Rain) transpose`

**[Stacked Bars](http://brunel.mybluemix.net/gallery_app/renderer?title=Stacked+Bars&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+bar+x%28Region%29+y%28Income%29+sum%28Income%29+color%28Presidential_Choice%29+stack&description=Regional+income+totals+by+presidential+choice&width=600&height=400&control_height=0)** Regional income totals by presidential choice

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') bar x(Region) y(Income) sum(Income) color(Presidential_Choice) stack`

**[Scatterplot](http://brunel.mybluemix.net/gallery_app/renderer?title=Scatterplot&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+x%28Summer%29+y%28Winter%29&description=Summer+vs.+winter+temperatures+for+the+50+US+states&width=400&height=400&control_height=0)** Summer vs. winter temperatures for the 50 US states

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') x(Summer) y(Winter)`

**[Scatterplot with Color](http://brunel.mybluemix.net/gallery_app/renderer?title=Scatterplot+with+Color&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+x%28Population%29+y%28Income%29+color%28Presidential_Choice%29&description=Population+vs.+income+for+each+US+state+colored+by+presidential+choice&width=600&height=400&control_height=0)** Population vs. income for each US state colored by presidential choice

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') x(Population) y(Income) color(Presidential_Choice)`

**[Line Plot](http://brunel.mybluemix.net/gallery_app/renderer?title=Line+Plot&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FAirlineDelays.csv%27%29+x%28Month%29+y%28Late%29+sum%28Late%29+line&description=Total+number+of+late+flights+per+month&width=600&height=400&control_height=0)** Total number of late flights per month

`data('http://brunel.mybluemix.net/sample_data/AirlineDelays.csv') x(Month) y(Late) sum(Late) line`

**[Series Lines](http://brunel.mybluemix.net/gallery_app/renderer?title=Series+Lines&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FBigTenWins.csv%27%29+x%28Year%29+y%28Points_Scored%2C+Points_Allowed%29+color%28%23series%29+line+sum%28Points_Scored%2C+Points_Allowed%29&description=Big+Ten+teams+total+points+scored+vs.+allowed+for+each+season+since+1950&width=600&height=400&control_height=0)** Big Ten teams total points scored vs. allowed for each season since 1950

`data('http://brunel.mybluemix.net/sample_data/BigTenWins.csv') x(Year) y(Points_Scored, Points_Allowed) color(#series) line sum(Points_Scored, Points_Allowed)`

**[Area Plot](http://brunel.mybluemix.net/gallery_app/renderer?title=Area+Plot&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FAirlineDelays.csv%27%29+x%28Month%29+y%28Count%29+sum%28Count%29+area&description=Total+number+of+flights+per+month&width=600&height=400&control_height=0)** Total number of flights per month

`data('http://brunel.mybluemix.net/sample_data/AirlineDelays.csv') x(Month) y(Count) sum(Count) area`

**[Pie Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Pie+Chart&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+stack+polar+bar+x%28%22const%22%29+y%28%23count%29+color%28region%29+legends%28none%29+label%28region%29&description=Proportion+of+number+of+states+in+each+region&width=400&height=400&control_height=0)** Proportion of number of states in each region

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') stack polar bar x("const") y(#count) color(region) legends(none) label(region)`

***
### Statistical Graphics
**[Linear Fit](http://brunel.mybluemix.net/gallery_app/renderer?title=Linear+Fit&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+point+x%28Summer%29+y%28Winter%29+%2B+data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+line+x%28Summer%29+y%28Winter%29+fit%28Winter%29&description=Summer+vs+winter+temperatures+of+US+states+with+linear+fit+line&width=400&height=400&control_height=0)** Summer vs winter temperatures of US states with linear fit line

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') point x(Summer) y(Winter) + data('http://brunel.mybluemix.net/sample_data/US%20States.csv') line x(Summer) y(Winter) fit(Winter)`

**[Rectangular Binned Scatterplot](http://brunel.mybluemix.net/gallery_app/renderer?title=Rectangular+Binned+Scatterplot&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FConferences.csv%27%29+point+x%28Home_Score%29+y%28Visitor_Score%29+bin%28Home_Score%2C+Visitor_Score%29+opacity%28%23count%29&description=Distribution+of+home+vs.+visitor+scores+for+NCAA+Div+1-A+football+games+since+1978&width=400&height=400&control_height=0)** Distribution of home vs. visitor scores for NCAA Div 1-A football games since 1978

`data('http://brunel.mybluemix.net/sample_data/Conferences.csv') point x(Home_Score) y(Visitor_Score) bin(Home_Score, Visitor_Score) opacity(#count)`

**[Smooth Line](http://brunel.mybluemix.net/gallery_app/renderer?title=Smooth+Line&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2Fwhiskey.csv%27%29+line+x%28Rating%29+y%28Price%29+smooth%28Price%29+%2B+data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2Fwhiskey.csv%27%29+point+x%28Rating%29+y%28Price%29&description=Whisky+ratings+vs.+price+with+smoothed+fit+line&width=600&height=400&control_height=0)** Whisky ratings vs. price with smoothed fit line

`data('http://brunel.mybluemix.net/sample_data/whiskey.csv') line x(Rating) y(Price) smooth(Price) + data('http://brunel.mybluemix.net/sample_data/whiskey.csv') point x(Rating) y(Price)`

**[Median and Inner Quartile Range](http://brunel.mybluemix.net/gallery_app/renderer?title=Median+and+Inner+Quartile+Range&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+bar+x%28Region%29+yrange%28Summer%29+iqr%28Summer%29+%2B+data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+point+x%28Region%29+y%28Summer%29+median%28Summer%29+style%28%27symbol%3Arect%3Bheight%3A2%27%29&description=Variations+of+summer+temperatures+per+Region&width=400&height=400&control_height=0)** Variations of summer temperatures per Region

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') bar x(Region) yrange(Summer) iqr(Summer) + data('http://brunel.mybluemix.net/sample_data/US%20States.csv') point x(Region) y(Summer) median(Summer) style('symbol:rect;height:2')`

**[Histogram](http://brunel.mybluemix.net/gallery_app/renderer?title=Histogram&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FUS%2520States.csv%27%29+bar+x%28Summer%29+y%28%23count%29+bin%28Summer%29+style%28%22size%3A100%25%22%29&description=Distribution+of+summer+temperatures&width=600&height=400&control_height=0)** Distribution of summer temperatures

`data('http://brunel.mybluemix.net/sample_data/US%20States.csv') bar x(Summer) y(#count) bin(Summer) style("size:100%")`

**[Brushing/Linking](http://brunel.mybluemix.net/gallery_app/renderer?title=Brushing%2FLinking&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2Fwhiskey.csv%27%29+x%28Category%29+y%28Price%3Alinear%29+mean%28Price%29+bar+interaction%28select%3Amouseover%29++color%28%23selection%29+%7C+data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2Fwhiskey.csv%27%29+x%28ABV%29+y%28Age%29+color%28%23selection%29+size%28%23selection%29&description=Whiskey+price+by+category+linked+age+and+alcohol+content+%28mouse+over+event%29&width=1000&height=400&control_height=0)** Whiskey price by category linked age and alcohol content (mouse over event)

`data('http://brunel.mybluemix.net/sample_data/whiskey.csv') x(Category) y(Price:linear) mean(Price) bar interaction(select:mouseover)  color(#selection) | data('http://brunel.mybluemix.net/sample_data/whiskey.csv') x(ABV) y(Age) color(#selection) size(#selection)`

***
### Information Visualization
**[Heatmap](http://brunel.mybluemix.net/gallery_app/renderer?title=Heatmap&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FBGG%2520Top%25202000%2520Games.csv%27%29+x%28Categories%29+y%28Mechanics%29+color%28%23count%3Ared%29+style%28%27symbol%3Arect%3B+size%3A100%25%3B+stroke%3Anone%27%29+sort%28%23count%29&description=Number+of+games+for+each+category+and+game+mechanics.&width=600&height=600&control_height=0)** Number of games for each category and game mechanics.

`data('http://brunel.mybluemix.net/sample_data/BGG%20Top%202000%20Games.csv') x(Categories) y(Mechanics) color(#count:red) style('symbol:rect; size:100%; stroke:none') sort(#count)`

**[Spark Line](http://brunel.mybluemix.net/gallery_app/renderer?title=Spark+Line&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FBigTenWins.csv%27%29+line+x%28Year%29+y%28Win%29+sum%28Win%29+axes%28none%29&description=All+Big+Ten+Wins+since+1950&width=600&height=200&control_height=0)** All Big Ten Wins since 1950

`data('http://brunel.mybluemix.net/sample_data/BigTenWins.csv') line x(Year) y(Win) sum(Win) axes(none)`

**[Bubble Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Bubble+Chart&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FBigTenWins.csv%27%29+bubble+x%28Team%29+size%28Win%29+sum%28Win%29+color%28Team%29+label%28Team%29+legends%28none%29&description=Number+of+wins+for+each+Big+Ten+team+since+1950&width=600&height=600&control_height=0)** Number of wins for each Big Ten team since 1950

`data('http://brunel.mybluemix.net/sample_data/BigTenWins.csv') bubble x(Team) size(Win) sum(Win) color(Team) label(Team) legends(none)`

**[Tag Cloud](http://brunel.mybluemix.net/gallery_app/renderer?title=Tag+Cloud&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FBigTenWins.csv%27%29+cloud+label%28Team%29+size%28Win%29+sum%28Win%29+color%28Division%29&description=Big+Ten+team+names+sized+by+number+of+wins&width=600&height=600&control_height=0)** Big Ten team names sized by number of wins

`data('http://brunel.mybluemix.net/sample_data/BigTenWins.csv') cloud label(Team) size(Win) sum(Win) color(Division)`

**[Treemap](http://brunel.mybluemix.net/gallery_app/renderer?title=Treemap&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2FBigTenWins.csv%27%29+treemap+x%28Division%2C+Team%29+label%28%27Scored%3A+%27%2CPoints_Scored%29+size%28Points_Scored%29+color%28Points_Allowed%3Acontinuous%29+mean%28Points_Scored%2C+Points_Allowed%29&description=Big+Ten+average+points+scored%2C+colored+by+average+points+allowed+%28per+year%29&width=800&height=600&control_height=0)** Big Ten average points scored, colored by average points allowed (per year)

`data('http://brunel.mybluemix.net/sample_data/BigTenWins.csv') treemap x(Division, Team) label('Scored: ',Points_Scored) size(Points_Scored) color(Points_Allowed:continuous) mean(Points_Scored, Points_Allowed)`

**[Chord Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Chord+Chart&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2Fwhiskey.csv%27%29+chord+x%28Country%29+y%28Category%29+color%28%23count%29+tooltip%28%23all%29&description=Category+of+whiskey+produced+by+each+country&width=600&height=600&control_height=0)** Category of whiskey produced by each country

`data('http://brunel.mybluemix.net/sample_data/whiskey.csv') chord x(Country) y(Category) color(#count) tooltip(#all)`

**[Filtered Bar Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Filtered+Bar+Chart&brunel_src=data%28%27http%3A%2F%2Fbrunel.mybluemix.net%2Fsample_data%2Fwhiskey.csv%27%29+x%28Category%29+y%28Price%3Alinear%29+mean%28Price%29+bar+filter%28Age%2C+ABV%29&description=Average+whiskey+price+per+category+filtered+by+age+and+alcohol+content&width=600&height=600&control_height=100)** Average whiskey price per category filtered by age and alcohol content

`data('http://brunel.mybluemix.net/sample_data/whiskey.csv') x(Category) y(Price:linear) mean(Price) bar filter(Age, ABV)`



