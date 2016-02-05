# Brunel Visualization Cookbook
Sometimes you just need a chart.  Below is a list of common charts including the Brunel syntax to produce them.  Click on the chart name to see a live graph and then substitute your own data.  For more details, read the the interactive [language tutorial] (http://brunel.mybluemix.net/docs/).

***
### Basic Charts
**[Bar of Counts](http://brunel.mybluemix.net/gallery_app/renderer?title=Bar+of+Counts&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28Region%29+y%28%23count%29&description=Number+of+states+for+each+region&width=400&height=400&control_height=0)** Number of states for each region

`data('sample:US States.csv') bar x(Region) y(#count)`

**[Bar of Means (sorted)](http://brunel.mybluemix.net/gallery_app/renderer?title=Bar+of+Means+%28sorted%29&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28Region%29+y%28Rain%29+mean%28Rain%29+sort%28Rain%29&description=Average+rainfall+for+each+region+sorted+by+the+average+value.&width=400&height=400&control_height=0)** Average rainfall for each region sorted by the average value.

`data('sample:US States.csv') bar x(Region) y(Rain) mean(Rain) sort(Rain)`

**[Clustered Bar Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Clustered+Bar+Chart&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28Region%2C+Presidential_Choice%29+y%28%23count%29+color%28Presidential_Choice%29&description=Counts+of+presidential+choices+of+states+within+region.&width=600&height=400&control_height=0)** Counts of presidential choices of states within region.

`data('sample:US States.csv') bar x(Region, Presidential_Choice) y(#count) color(Presidential_Choice)`

**[Horizontal Bars](http://brunel.mybluemix.net/gallery_app/renderer?title=Horizontal+Bars&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28Region%29+y%28Rain%29+mean%28Rain%29+sort%28Rain%29+transpose&description=Average+rainfall+bars+shown+horizontally&width=600&height=400&control_height=0)** Average rainfall bars shown horizontally

`data('sample:US States.csv') bar x(Region) y(Rain) mean(Rain) sort(Rain) transpose`

**[Stacked Bars](http://brunel.mybluemix.net/gallery_app/renderer?title=Stacked+Bars&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28Region%29+y%28Income%29+sum%28Income%29+color%28Presidential_Choice%29+stack&description=Regional+income+totals+by+presidential+choice&width=600&height=400&control_height=0)** Regional income totals by presidential choice

`data('sample:US States.csv') bar x(Region) y(Income) sum(Income) color(Presidential_Choice) stack`

**[Scatterplot](http://brunel.mybluemix.net/gallery_app/renderer?title=Scatterplot&brunel_src=data%28%27sample%3AUS+States.csv%27%29+x%28Summer%29+y%28Winter%29&description=Summer+vs.+winter+temperatures+for+the+50+US+states&width=400&height=400&control_height=0)** Summer vs. winter temperatures for the 50 US states

`data('sample:US States.csv') x(Summer) y(Winter)`

**[Scatterplot with Color](http://brunel.mybluemix.net/gallery_app/renderer?title=Scatterplot+with+Color&brunel_src=data%28%27sample%3AUS+States.csv%27%29+x%28Population%29+y%28Income%29+color%28Presidential_Choice%29&description=Population+vs.+income+for+each+US+state+colored+by+presidential+choice&width=600&height=400&control_height=0)** Population vs. income for each US state colored by presidential choice

`data('sample:US States.csv') x(Population) y(Income) color(Presidential_Choice)`

**[Line Plot](http://brunel.mybluemix.net/gallery_app/renderer?title=Line+Plot&brunel_src=data%28%27sample%3AAirlineDelays.csv%27%29+x%28Month%29+y%28Late%29+sum%28Late%29+line&description=Total+number+of+late+flights+per+month&width=600&height=400&control_height=0)** Total number of late flights per month

`data('sample:AirlineDelays.csv') x(Month) y(Late) sum(Late) line`

**[Series Lines](http://brunel.mybluemix.net/gallery_app/renderer?title=Series+Lines&brunel_src=data%28%27sample%3AUnemployment.csv%27%29+x%28%23row%29+y%28Women%2C+Men%29+color%28%23series%29+line&description=Unemployment+Rates+2005-2015+Men%2FWomen+over+20+yrs+of+age&width=600&height=400&control_height=0)** Unemployment Rates 2005-2015 Men/Women over 20 yrs of age

`data('sample:Unemployment.csv') x(#row) y(Women, Men) color(#series) line`

**[Area Plot](http://brunel.mybluemix.net/gallery_app/renderer?title=Area+Plot&brunel_src=data%28%27sample%3AAirlineDelays.csv%27%29+x%28Month%29+y%28Count%29+sum%28Count%29+area&description=Total+number+of+flights+per+month&width=600&height=400&control_height=0)** Total number of flights per month

`data('sample:AirlineDelays.csv') x(Month) y(Count) sum(Count) area`

**[Pie Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Pie+Chart&brunel_src=data%28%27sample%3AUS+States.csv%27%29+stack+polar+bar+x%28%22const%22%29+y%28%23count%29+color%28region%29+legends%28none%29+label%28region%29&description=Proportion+of+number+of+states+in+each+region&width=400&height=400&control_height=0)** Proportion of number of states in each region

`data('sample:US States.csv') stack polar bar x("const") y(#count) color(region) legends(none) label(region)`

***
### Statistical Graphics
**[Linear Fit](http://brunel.mybluemix.net/gallery_app/renderer?title=Linear+Fit&brunel_src=data%28%27sample%3AUS+States.csv%27%29+point+x%28Summer%29+y%28Winter%29+%2B+data%28%27sample%3AUS+States.csv%27%29+line+x%28Summer%29+y%28Winter%29+fit%28Winter%29&description=Summer+vs+winter+temperatures+of+US+states+with+linear+fit+line&width=400&height=400&control_height=0)** Summer vs winter temperatures of US states with linear fit line

`data('sample:US States.csv') point x(Summer) y(Winter) + data('sample:US States.csv') line x(Summer) y(Winter) fit(Winter)`

**[Rectangular Binned Scatterplot](http://brunel.mybluemix.net/gallery_app/renderer?title=Rectangular+Binned+Scatterplot&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+point+x%28Rating%29+y%28Age%29+bin%28Rating%2CAge%29+opacity%28%23count%29&description=Distribution+of+whiskey+ratings+vs.+age&width=400&height=400&control_height=0)** Distribution of whiskey ratings vs. age

`data('sample:whiskey.csv') point x(Rating) y(Age) bin(Rating,Age) opacity(#count)`

**[Smooth Line](http://brunel.mybluemix.net/gallery_app/renderer?title=Smooth+Line&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+line+x%28Rating%29+y%28Price%29+smooth%28Price%29+%2B+data%28%27sample%3Awhiskey.csv%27%29+point+x%28Rating%29+y%28Price%29&description=Whisky+ratings+vs.+price+with+smoothed+fit+line&width=600&height=400&control_height=0)** Whisky ratings vs. price with smoothed fit line

`data('sample:whiskey.csv') line x(Rating) y(Price) smooth(Price) + data('sample:whiskey.csv') point x(Rating) y(Price)`

**[Median and Inner Quartile Range](http://brunel.mybluemix.net/gallery_app/renderer?title=Median+and+Inner+Quartile+Range&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28Region%29+yrange%28Summer%29+iqr%28Summer%29+%2B+data%28%27sample%3AUS+States.csv%27%29+point+x%28Region%29+y%28Summer%29+median%28Summer%29+style%28%27symbol%3Arect%3Bheight%3A2%27%29&description=Variations+of+summer+temperatures+per+Region&width=400&height=400&control_height=0)** Variations of summer temperatures per Region

`data('sample:US States.csv') bar x(Region) yrange(Summer) iqr(Summer) + data('sample:US States.csv') point x(Region) y(Summer) median(Summer) style('symbol:rect;height:2')`

**[Histogram](http://brunel.mybluemix.net/gallery_app/renderer?title=Histogram&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28Summer%29+y%28%23count%29+bin%28Summer%29+style%28%22size%3A100%25%22%29&description=Distribution+of+summer+temperatures&width=600&height=400&control_height=0)** Distribution of summer temperatures

`data('sample:US States.csv') bar x(Summer) y(#count) bin(Summer) style("size:100%")`

**[Brushing/Linking](http://brunel.mybluemix.net/gallery_app/renderer?title=Brushing%2FLinking&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+x%28Category%29+y%28Price%3Alinear%29+mean%28Price%29+bar+interaction%28select%3Amouseover%29++color%28%23selection%29+%7C+data%28%27sample%3Awhiskey.csv%27%29+x%28ABV%29+y%28Age%29+color%28%23selection%29+size%28%23selection%29&description=Whiskey+price+by+category+linked+age+and+alcohol+content+%28mouse+over+event%29&width=1000&height=400&control_height=0)** Whiskey price by category linked age and alcohol content (mouse over event)

`data('sample:whiskey.csv') x(Category) y(Price:linear) mean(Price) bar interaction(select:mouseover)  color(#selection) | data('sample:whiskey.csv') x(ABV) y(Age) color(#selection) size(#selection)`

***
### Information Visualization
**[Heatmap](http://brunel.mybluemix.net/gallery_app/renderer?title=Heatmap&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+x%28Categories%29+y%28Mechanics%29+color%28%23count%3Ared%29+style%28%27symbol%3Arect%3B+size%3A100%25%3B+stroke%3Anone%27%29+sort%28%23count%29&description=Number+of+games+for+each+category+and+game+mechanics.&width=600&height=600&control_height=0)** Number of games for each category and game mechanics.

`data('sample:BGG Top 2000 Games.csv') x(Categories) y(Mechanics) color(#count:red) style('symbol:rect; size:100%; stroke:none') sort(#count)`

**[Spark Line](http://brunel.mybluemix.net/gallery_app/renderer?title=Spark+Line&brunel_src=data%28%27sample%3Acpi.csv%27%29+line+x%28%23row%29+y%28Value%29+axes%28none%29&description=US+Consumer+Price+Index+2005-2015&width=600&height=200&control_height=0)** US Consumer Price Index 2005-2015

`data('sample:cpi.csv') line x(#row) y(Value) axes(none)`

**[Bubble Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Bubble+Chart&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+bubble+x%28Categories%29+color%28Categories%29+size%28PlayingTime%29+label%28Categories%29+sum%28PlayingTime%29+legends%28none%29&description=Game+playing+time+totals+per+game+category&width=600&height=600&control_height=0)** Game playing time totals per game category

`data('sample:BGG Top 2000 Games.csv') bubble x(Categories) color(Categories) size(PlayingTime) label(Categories) sum(PlayingTime) legends(none)`

**[Tag Cloud](http://brunel.mybluemix.net/gallery_app/renderer?title=Tag+Cloud&brunel_src=data%28%27sample%3AUS+States.csv%27%29+cloud+color%28Region%29+size%28Rain%29+label%28Region%29+mean%28Rain%29+legends%28none%29&description=US+Regions+sized+by+average+rainfall&width=600&height=600&control_height=0)** US Regions sized by average rainfall

`data('sample:US States.csv') cloud color(Region) size(Rain) label(Region) mean(Rain) legends(none)`

**[Treemap](http://brunel.mybluemix.net/gallery_app/renderer?title=Treemap&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+treemap+x%28Language%2C+Categories%29+color%28PlayerAge%3Acontinuous%29+size%28Rating%29+label%28%22Rating%3A+%22%2C+Rating%29+mean%28PlayerAge%2C+Rating%29&description=Game+category+within+median+%27language+used%27+sized+by+average+game+rating+and+colored+by+average+player+age.&width=800&height=600&control_height=0)** Game category within median 'language used' sized by average game rating and colored by average player age.

`data('sample:BGG Top 2000 Games.csv') treemap x(Language, Categories) color(PlayerAge:continuous) size(Rating) label("Rating: ", Rating) mean(PlayerAge, Rating)`

**[Chord Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Chord+Chart&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+chord+x%28Country%29+y%28Category%29+color%28%23count%29+tooltip%28%23all%29&description=Category+of+whiskey+produced+by+each+country&width=600&height=600&control_height=0)** Category of whiskey produced by each country

`data('sample:whiskey.csv') chord x(Country) y(Category) color(#count) tooltip(#all)`

**[Filtered Bar Chart](http://brunel.mybluemix.net/gallery_app/renderer?title=Filtered+Bar+Chart&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+x%28Category%29+y%28Price%3Alinear%29+mean%28Price%29+bar+filter%28Age%2C+ABV%29&description=Average+whiskey+price+per+category+filtered+by+age+and+alcohol+content&width=600&height=600&control_height=100)** Average whiskey price per category filtered by age and alcohol content

`data('sample:whiskey.csv') x(Category) y(Price:linear) mean(Price) bar filter(Age, ABV)`

***
### Maps and Networks
**[Map of the USA](http://brunel.mybluemix.net/gallery_app/renderer?title=Map+of+the+USA&brunel_src=data%28%27sample%3AUS+States.csv%27%29+map+key%28state%29+label%28state%29&description=USA+by+states%2C+labeled&width=600&height=400&control_height=0)** USA by states, labeled

`data('sample:US States.csv') map key(state) label(state)`

**[Rainfall over the United States](http://brunel.mybluemix.net/gallery_app/renderer?title=Rainfall+over+the+United+States&brunel_src=data%28%27sample%3AUS+States.csv%27%29+map+color%28rain%3A%5Breds%2C+blues%5D%29+key%28state%29+label%28state%29&description=Choropleth+map+of+the+USA%2C+showing+average+annual+rainfall&width=600&height=400&control_height=0)** Choropleth map of the USA, showing average annual rainfall

`data('sample:US States.csv') map color(rain:[reds, blues]) key(state) label(state)`

**[Multiple Attributes of States](http://brunel.mybluemix.net/gallery_app/renderer?title=Multiple+Attributes+of+States&brunel_src=data%28%27sample%3AUS+States.csv%27%29+map+color%28population%3Agreens%29+key%28state%29+%2B+point+map+color%28date%3A%5Bblack%5D%29+size%28winter%3A400%25%29+key%28state%29&description=Regions+show+population+by+shadings%3B+points+show+winter+mean+temp+by+size+and+date+of+statehood+by+color&width=600&height=400&control_height=0)** Regions show population by shadings; points show winter mean temp by size and date of statehood by color

`data('sample:US States.csv') map color(population:greens) key(state) + point map color(date:[black]) size(winter:400%) key(state)`

**[Minard's Map of Napoleon's march on Russia](http://brunel.mybluemix.net/gallery_app/renderer?title=Minard%27s+Map+of+Napoleon%27s+march+on+Russia&brunel_src=data%28%27sample%3Aminard-troops.csv%27%29+map%28%27russia%27%2C+%27belarus%27%2C+%27lithuania%27%29+%2B+path+x%28long%29+y%28lat%29+color%28direction%29+size%28survivors%3A400%25%29+split%28group%29+legends%28none%29+%2B+map%28labels%29&description=The+width+of+the+path+is+proportional+to+the+size+of+the+army%3B+city+names+are+modern&width=700&height=300&control_height=0)** The width of the path is proportional to the size of the army; city names are modern

`data('sample:minard-troops.csv') map('russia', 'belarus', 'lithuania') + path x(long) y(lat) color(direction) size(survivors:400%) split(group) legends(none) + map(labels)`

**[Europe, highlighting France](http://brunel.mybluemix.net/gallery_app/renderer?title=Europe%2C+highlighting+France&brunel_src=map%28%27Europe%27%2C+%27France%27%29&description=A+background+map+with+no+data%2C+just+geography&width=600&height=600&control_height=0)** A background map with no data, just geography

`map('Europe', 'France')`

**[The Sierpinski Gasket](http://brunel.mybluemix.net/gallery_app/renderer?title=The+Sierpinski+Gasket&brunel_src=data%28%27sample%3Asierpinski.csv%27%29+edge+key%28a%2C+b%29+%2B+network+y%28a%2C+b%29+color%28%23values%29+label%28%23values%29+legends%28none%29&description=Layout+of+the+Sierpinski+data+--+a+purely+abstract+network&width=600&height=600&control_height=0)** Layout of the Sierpinski data -- a purely abstract network

`data('sample:sierpinski.csv') edge key(a, b) + network y(a, b) color(#values) label(#values) legends(none)`




