# Brunel Visualization Language

Welcome to Brunel!

## General Information

Brunel was created by [Graham Wills](mailto:gwills@us.ibm.com) and [Dan Rope](mailto:drope@us.ibm.com) and is intended as a layer on top of low-level visualization technology that does not require programming to design compelling interactive visualizations. It is targeted at the data specialist (data scientist, data journalist) or anyone who wants to see their data in visual form rapidly and simply.

## Resources

* Use the interactive [language tutorial] (http://brunel.mybluemix.net/docs/) or [try it out online](http://brunel.mybluemix.net/gallery_app/renderer?title=Bubble+chart+of+2000+games&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FBGG+Top+2000+Games.csv%27%29+bubble+color%28rating%29+size%28voters%29+sort%28rating%29+label%28title%29+tooltip%28title%2C+%23all%29+legends%28none%29+style%28%27*+%7Bfont-size%3A+7pt%7D%27%29&description=A+simple+bubble+chart+showing+the+top+ranked+games.+The+color+shows+the+BGG+rating+and+the+size+of+each+bubble+represents+the+number+of+voters+for+that+game.+The+data+is+already+sorted+by+rank%2C+so+no+sort+was+needed.+Data+is+from+March+2015)
* Check out the [Brunel Visualization Cookbook](https://github.com/Brunel-Visualization/Brunel/wiki/Brunel-Visualization-Cookbook)
* Download the [latest build](https://github.com/Brunel-Visualization/Brunel/releases)
* Try [Brunel via Python](https://pypi.python.org/pypi/brunel) in IPython/Jupyter notebooks.
* Visit the [Github Home](https://github.com/Brunel-Visualization/Brunel) and request [features or raise issues] (https://github.com/Brunel-Visualization/Brunel/issues)
* Read about the [Project Structure and Build Details](https://github.com/Brunel-Visualization/Brunel/wiki/Project-Structure-and-Builds) and look at the sample ["Hello World" App](https://github.com/Brunel-Visualization/Brunel/blob/master/etc/src/main/java/org/brunel/app/SampleApp.java)


## Samples

Click on any visualization of interest below to open up the online viewer and editor where you can see the results live, edit the chart, and grab some HTML to embed in your system:

<table>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Bubble+chart+of+2000+games&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+bubble+color%28rating%29+size%28voters%29+sort%28rating%29+label%28title%29+tooltip%28title%2C+%23all%29+legends%28none%29+style%28%27*+%7Bfont-size%3A+7pt%7D%27%29&description=A+simple+bubble+chart+showing+the+top+ranked+games.+The+color+shows+the+BGG+rating+and+the+size+of+each+bubble+represents+the+number+of+voters+for+that+game.+The+data+is+already+sorted+by+rank%2C+so+no+sort+was+needed.+Data+is+from+March+2015.&width=1000&height=800&control_height=0"><img title="A simple bubble chart showing the top ranked games. The color shows the BGG rating and the size of each bubble represents the number of voters for that game. The data is already sorted by rank, so no sort was needed. Data is from March 2015." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggbubble.png"/></a>
  <p>Bubble chart of 2000 games</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Treemap+of+game+designers+and+mechanics&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+treemap+x%28designer%2C+mechanics%29+color%28rating%29+size%28voters%29+sort%28%23count%29+label%28published%29+tooltip%28%23all%2C+title%29+sum%28voters%29+mean%28rating%29+min%28published%29+list%28title%3A50%29&description=The+treemap+sizes+are+calculated+by+summing+the+votes+for+each+category%2C+and+the+color+is+the+mean+rating+for+games+in+those+categories.+Tooltips+list+the+titles%2C+and+labels+give+the+earliest+date+for+any+game+in+that+category.+Data+is+from+March+2015.&width=1000&height=800&control_height=0"><img title="The treemap sizes are calculated by summing the votes for each category, and the color is the mean rating for games in those categories. Tooltips list the titles, and labels give the earliest date for any game in that category. Data is from March 2015." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggtreemap.png"/></a>
  <p>Treemap of game designers and mechanics</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Chord+chart+for+game+player+age&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+chord+x%28categories%29+y%28playerage%29+color%28playerage%29+size%28%23count%29+tooltip%28%23all%29&description=The+chord+chart+shows+which+categories+of+games+are+rated+as+suitable+for+given+ages+of+players.+These+age+ratings+are+given+by+the+BGG+reviewers+and+are+the+median+responses+for+each+game&width=600&height=600&control_height=0"><img title="The chord chart shows which categories of games are rated as suitable for given ages of players. These age ratings are given by the BGG reviewers and are the median responses for each game" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggchord.png"/></a>
  <p>Chord chart for game player age</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=US+Airport+Flight+Traffic&brunel_src=data%28%27sample%3AUS+States.csv%27%29+map+x%28State%29+color%28Income%3Ablues%29++%2B+map%28labels%29+%2B+data%28%27sample%3Aairports2008na.csv%27%29+x%28Long%29++y%28Lat%29+size%28Flights%3A500%25%29+legends%28none%29&description=US+airports+sized+by+the+number+of+flights.++The+states+are+also+colored+by+income+levels+using+a+separate+data+source.&width=800&height=600&control_height=0"><img title="US airports sized by the number of flights.  The states are also colored by income levels using a separate data source." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/airport_map.png"/></a>
  <p>US Airport Flight Traffic</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Character+Connections+in+Les+Mis&brunel_src=data%28%27sample%3ALesMis-Connections.csv%27%29+edge+key%28a%2C+b%29+opacity%28Count%29+tooltip%28Count%29++%2B+data%28%27sample%3ALesMis-Characters.csv%27%29+network%282.0%29+color%28main%3A%5Bbeige%2C+brown%5D%29+size%28main%3A%5B60%25%2C+100%25%5D%29+key%28id%29+label%28name%3A3%29+tooltip%28name%29+legends%28none%29+style%28%27*+%7Bfont-size%3A+7pt%7D%27%29&description=How+characters+in+Les+Mis+are+related.++The+main+characters+are+larger+and+brown.++The+edges+have+opacity+depending+on+the+number+of+times+the+characters+appear+together.&width=800&height=600&control_height=0"><img title="How characters in Les Mis are related.  The main characters are larger and brown.  The edges have opacity depending on the number of times the characters appear together." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/lesmis.png"/></a>
  <p>Character Connections in Les Mis</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=When+top+games+were+published&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+path+x%28published%29+y%28categories%29+color%28categories%29+size%28voters%3A200%25%29+top%28published%3A1800%29+sum%28voters%29+legends%28none%29+%2B+x%28published%29+y%28categories%29+size%28voters%3A300%25%29+tooltip%28%27%23%27%2C+rank%2C+%27%3A+%27%2C+title%29+top%28published%3A1800%2C+rating%3A20%29&description=The+main+path+element+shows%2C+by+size%2C+the+number+of+games+published+each+year%2C+with+points+superimposed+to+show+the+top+20+games%2C+with+tooltips.+The+data+has+been+trimmed+to+remove+the+earliest+100+games%2C+as+they+are+from+the+early+parts+for+the+century.&width=800&height=500&control_height=0"><img title="The main path element shows, by size, the number of games published each year, with points superimposed to show the top 20 games, with tooltips. The data has been trimmed to remove the earliest 100 games, as they are from the early parts for the century." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggpub.png"/></a>
  <p>When top games were published</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=State+temperatures&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28state%29+yrange%28summer%2C+winter%29+color%28population%29+sort%28latitude%29&description=Differences+between+winter+and+summer+temperatures%2C+sorted+by+the+latitude+of+the+state.+Color+encodes+the+state+population.&width=1000&height=400&control_height=0"><img title="Differences between winter and summer temperatures, sorted by the latitude of the state. Color encodes the state population." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/statesbar.png"/></a>
  <p>State temperatures</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Text+Scatterplot+of+state+info&brunel_src=data%28%27sample%3AUS+States.csv%27%29+text+x%28area%29+y%28population%29+color%28dem_rep%3Areds-blues%29+label%28abbr%29+tooltip%28%23all%29+style%28%27font-size%3A36px%3Bfont-family%3Atimes%27%29&description=Areas+and+Populations+for+US+states%2C+colored+by+the+percentage+difference+in+votes+between+democrat+and+republican+in+the+2012+election.&width=1000&height=800&control_height=0"><img title="Areas and Populations for US states, colored by the percentage difference in votes between democrat and republican in the 2012 election." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/statestext.png"/></a>
  <p>Text Scatterplot of state info</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Interactive+linked+state+charts&brunel_src=data%28%27sample%3AUS+States.csv%27%29+x%28Income%29+y%28Violent_Crimes%29+color%28%23count%3Ablue%29+label%28%23selection%29+bin%28violent_crimes%2C+income%29+legends%28none%29+style%28%27.label+%7Bfont-size%3A40px%7D%27%29+interaction%28select%29+%7C+bubble+color%28violent_crimes%3Areds%29+size%28population%29+sort%28population%29+label%28abbr%29+interaction%28filter%29&description=Linking+from+a+heatmap+of+state+data+to+a+bubble+plot+of+the+states+themselves&width=1000&height=800&control_height=0"><img title="Linking from a heatmap of state data to a bubble plot of the states themselves" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/states2plots.gif"/></a>
  <p>Interactive linked state charts</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Airline+delays&brunel_src=data%28%27sample%3AAirlineDelays.csv%27%29+text+x%28month%29+y%28day%29+color%28count%3Areds%29+size%28count%3A200%25%29+label%28month%2C+%27%2F%27%2C+day%29+top%28result%3A1%29+sum%28count%29+axes%28none%29&description=Data+from+an+ASA+competition+showing+a+summary+of+which+days+are+the+worst+to+travel+on.+Note+that+the+time+period+9%2F11+-+9%2F15+are+outliers+due+to+the+impact+of+cancellations+in+2001.&width=1000&height=800&control_height=0"><img title="Data from an ASA competition showing a summary of which days are the worst to travel on. Note that the time period 9/11 - 9/15 are outliers due to the impact of cancellations in 2001." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/airlinesDelay.png"/></a>
  <p>Airline delays</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Airline+Overview&brunel_src=data%28%27sample%3AAirlineDelays.csv%27%29+area+x%28month%29+y%28Count%29+stack+color%28result%29+percent%28Count%29&description=Data+from+an+ASA+competition+showing+a+summary+of+which+days+are+the+worst+to+travel+on.+This+chart+shows+what+happens+on+a+per-month+basis&width=1000&height=800&control_height=0"><img title="Data from an ASA competition showing a summary of which days are the worst to travel on. This chart shows what happens on a per-month basis" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/airlinesDelay2.png"/></a>
  <p>Airline Overview</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B1%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Whiskey+data+as+a+simple+chart&width=1000&height=800&control_height=0"><img title="Whiskey data as a simple chart" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey1.png"/></a>
  <p>Whiskey Categories and Countries [1]</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B2%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+chord+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27chord%27+to+brunel+--+no+other+changes+needed+to+make+this+a+chord+diagram&width=1000&height=800&control_height=0"><img title="Adding 'chord' to brunel -- no other changes needed to make this a chord diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey2.png"/></a>
  <p>Whiskey Categories and Countries [2]</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B3%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+treemap+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27treemap%27+to+brunel+--+no+other+changes+needed+to+make+this+a+treemap+diagram&width=1000&height=800&control_height=0"><img title="Adding 'treemap' to brunel -- no other changes needed to make this a treemap diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey3.png"/></a>
  <p>Whiskey Categories and Countries [3]</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B4%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+bubble+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27bubble%27+to+brunel+--+no+other+changes+needed+to+make+this+a+bubble+diagram&width=1000&height=800&control_height=0"><img title="Adding 'bubble' to brunel -- no other changes needed to make this a bubble diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey4.png"/></a>
  <p>Whiskey Categories and Countries [4]</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Minard%27s+famous+map+of+Napoleon%27s+advance+on+Moscow&brunel_src=data%28%27sample%3Aminard-troops.csv%27%29+path+x%28long%29+y%28lat%29+color%28direction%3A%5B%23ddbb88%2C+black%5D%29+size%28survivors%3A1250%25%29+split%28group%29+axes%28none%29+legends%28none%29+at%28-10%2C+0%2C+112%2C+80%29+style%28%27stroke%3Anone%3B+fill-opacity%3A1%27%29+%2B+data%28%27sample%3Aminard-cities.csv%27%29+text+x%28long%29+y%28lat%29+label%28city%29+style%28%27fill%3Ablack%3Bfont-family%3ATimes%3B+font-size%3A12pt%27%29+%2B+data%28%27sample%3Aminard-troops.csv%27%29+x%28long%29+y%28lat%29+size%28survivors%3A1250%25%29+tooltip%28group%2C+survivors%2C+direction%29+style%28%27fill-opacity%3A0%3Bstroke-opacity%3A0%27%29+%7C+data%28%27sample%3Aminard-temp.csv%27%29+line+x%28long%29+y%28temp%29+at%280%2C+60%2C+110%2C+100%29+style%28%27stroke%3Agreen%27%29+%2B++text+x%28long%29+y%28temp%29+label%28temp%2C+%27C+%27%2C+month%2C+%27+%27%2C+day%29+style%28%27font-family%3A+Times%3B+font-style%3Aitalic%3B+fill%3Ablack%27%29&description=This+graph+shows+the+catastrophic+loss+of+life+in+Napoleon%27s+Grand+Army+as+it+advanced+on%2C+and+then+retreated+from+Russia.++The+size+of+the+army%2C+initially+422%2C000+strong%2C+is+shown+by+the+width+of+the+path.+Below+it%2C+aligned+with+the+main+chart%2C+is+a+temperature+chart+showing+the+increasingly+brutal+cold+which+followed+the+soldiers%27+retreat.&width=1000&height=450&control_height=0"><img title="This graph shows the catastrophic loss of life in Napoleon's Grand Army as it advanced on, and then retreated from Russia.  The size of the army, initially 422,000 strong, is shown by the width of the path. Below it, aligned with the main chart, is a temperature chart showing the increasingly brutal cold which followed the soldiers' retreat." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/minard1.png"/></a>
  <p>Minard's famous map of Napoleon's advance on Moscow</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Drill-Down&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+bubble+x%28Country%29+color%28Country%29+size%28%23count%29+label%28Country%29+tooltip%28%23all%29+legends%28none%29+at%280%2C0%2C+60%2C+50%29+interaction%28select%29+%7C+x%28Price%29+y%28Age%29+tooltip%28Name%29+at%2860%2C+10%2C+100%2C+45%29+interaction%28filter%29++%2B+line+x%28Price%29+y%28Age%29+fit%28Age%29+interaction%28filter%29+++%7C+cloud+color%28Rating%3Acontinuous%29+label%28Category%29+mean%28Rating%29+interaction%28filter%29+++at%280%2C+50%2C+100%2C+100%29&description=The+bubble+chart+shows+the+total+number+whiskeys+per+country.+Click+on+a+country+to+see+a+comparison+of+price+by+age+of+whiskeys+for+the+given+country+as+well+as+the+categories+of+whiskey+produced+by+that+country+colored+by+the+average+rating.&width=1000&height=900&control_height=0"><img title="The bubble chart shows the total number whiskeys per country. Click on a country to see a comparison of price by age of whiskeys for the given country as well as the categories of whiskey produced by that country colored by the average rating." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskeydd.gif"/></a>
  <p>Whiskey Drill-Down</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Word+Frequencies+in+%22Moby+Dick%22&brunel_src=data%28%27sample%3Amobydickcounts.csv%27%29+cloud+color%28occurrence%29+size%28occurrence%29+sort%28occurrence%29+++label%28word%29+style%28%27%3Anth-child%28odd%29+%7B+font-family%3AImpact%3Bfont-style%3Anormal%27%29+style%28%27%3Anth-child%28even%29+%7B+font-family%3ATimes%3B+font-style%3Aitalic%3Bfont-size%3A200px%27%29++legends%28none%29&description=A+Tag+Cloud+depicting+the+frequencies+of+common+words+in+%22Moby+Dick%22.++Here%2C+Brunel+is+given+the+results+of+the+word+frequencies+to+plot.&width=800&height=800&control_height=0"><img title="A Tag Cloud depicting the frequencies of common words in "Moby Dick".  Here, Brunel is given the results of the word frequencies to plot." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/moby.png"/></a>
  <p>Word Frequencies in "Moby Dick"</p>
</td>
</tr>
</table>