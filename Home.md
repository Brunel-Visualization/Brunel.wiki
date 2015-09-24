# Brunel Visualization Language

Welcome to Brunel!

## General Information

Brunel was created by [Graham Wills](mailto:gwills@us.ibm.com) and [Dan Rope](mailto:drope@us.ibm.com) and is intended as a layer on top of low-level visualization technology that does not require programming to design compelling interactive visualizations. It is targeted at the data specialist (data scientist, data journalist) or anyone who wants to see their data in visual form rapidly and simply.

## Resources

* Use the interactive [language tutorial] (http://brunel.mybluemix.net/docs/)
* [Try it out online](http://brunel.mybluemix.net/gallery_app/renderer?title=Bubble+chart+of+2000+games&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FBGG+Top+2000+Games.csv%27%29+bubble+color%28rating%29+size%28voters%29+sort%28rating%29+label%28title%29+tooltip%28title%2C+%23all%29+legends%28none%29+style%28%27*+%7Bfont-size%3A+7pt%7D%27%29&description=A+simple+bubble+chart+showing+the+top+ranked+games.+The+color+shows+the+BGG+rating+and+the+size+of+each+bubble+represents+the+number+of+voters+for+that+game.+The+data+is+already+sorted+by+rank%2C+so+no+sort+was+needed.+Data+is+from+March+2015)
* Check out the [Brunel Visualization Cookbook](https://github.com/Brunel-Visualization/Brunel/wiki/Brunel-Visualization-Cookbook)
* Download the [latest build](https://github.com/Brunel-Visualization/Brunel/releases)
* Visit the [Github Home](https://github.com/Brunel-Visualization/Brunel)
* Request [features or raise issues] (https://github.com/Brunel-Visualization/Brunel/issues)


## Samples

Click on any visualization of interest below to open up the online viewer and editor where you can see the results live, edit the chart, and grab some HTML to embed in your system:

<table width="100%">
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
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=When+top+games+were+published&brunel_src=data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+path+x%28published%29+y%28categories%29+color%28categories%29+size%28voters%3A200%29+top%28published%3A1800%29+sum%28voters%29+legends%28none%29+%2B+data%28%27sample%3ABGG+Top+2000+Games.csv%27%29+x%28published%29+y%28categories%29+size%28voters%3A300%29+tooltip%28%27%23%27%2C+rank%2C+%27%3A+%27%2C+title%29+top%28published%3A1800%2C+rating%3A20%29&description=The+main+path+element+shows%2C+by+size%2C+the+number+of+games+published+each+year%2C+with+points+superimposed+to+show+the+top+20+games%2C+with+tooltips.+The+data+has+been+trimmed+to+remove+the+earliest+100+games%2C+as+they+are+from+the+early+parts+fo+the+century.&width=800&height=500&control_height=0"><img title="The main path element shows, by size, the number of games published each year, with points superimposed to show the top 20 games, with tooltips. The data has been trimmed to remove the earliest 100 games, as they are from the early parts fo the century." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggpub.png"/></a>
  <p>When top games were published</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=State+temperatures&brunel_src=data%28%27sample%3AUS+States.csv%27%29+bar+x%28state%29+yrange%28summer%2C+winter%29+color%28population%29+sort%28latitude%29&description=Differences+between+winter+and+summer+temperatures%2C+sorted+by+the+latitude+of+the+state.+Color+encodes+the+state+population.&width=1000&height=400&control_height=0"><img title="Differences between winter and summer temperatures, sorted by the latitude of the state. Color encodes the state population." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/statesbar.png"/></a>
  <p>State temperatures</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Text+Scatterplot+of+state+info&brunel_src=data%28%27sample%3AUS+States.csv%27%29+text+x%28area%29+y%28population%29+color%28dem_rep%3Ared-blue%29+label%28abbr%29+tooltip%28%23all%29+style%28%27font-size%3A36px%3Bfont-family%3Atimes%27%29&description=Areas+and+Populations+for+US+states%2C+colored+by+the+percentage+difference+in+votes+between+democrat+and+republican+in+the+2012+election.&width=1000&height=800&control_height=0"><img title="Areas and Populations for US states, colored by the percentage difference in votes between democrat and republican in the 2012 election." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/statestext.png"/></a>
  <p>Text Scatterplot of state info</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Interactive+linked+state+charts&brunel_src=data%28%27sample%3AUS+States.csv%27%29+x%28Income%29+y%28Violent_Crimes%29+color%28%23count%3Ablue%29+label%28%23selection%29+bin%28violent_crimes%2C+income%29+legends%28none%29+style%28%27.label+%7Bfont-size%3A40px%7D%27%29+interaction%28select%29+%7C+data%28%27sample%3AUS+States.csv%27%29+bubble+color%28violent_crimes%3Ared%29+size%28population%29+sort%28population%29+label%28abbr%29+interaction%28filter%29&description=Linking+from+a+heatmap+of+state+data+to+a+bubble+plot+of+the+states+themselves&width=1000&height=800&control_height=0"><img title="Linking from a heatmap of state data to a bubble plot of the states themselves" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/states2plots.gif"/></a>
  <p>Interactive linked state charts</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Airline+delays&brunel_src=data%28%27sample%3AAirlineDelays.csv%27%29+text+x%28month%29+y%28day%29+color%28count%3Ared%29+size%28count%3A200%29+label%28month%2C+%27%2F%27%2C+day%29+top%28result%3A1%29+sum%28count%29+axes%28none%29&description=Data+from+an+ASA+competition+showing+a+summary+of+which+days+are+the+worst+to+travel+on.+Note+that+the+time+period+9%2F11+-+9%2F15+are+outliers+due+to+the+impact+of+cancellations+in+2001.&width=1000&height=800&control_height=0"><img title="Data from an ASA competition showing a summary of which days are the worst to travel on. Note that the time period 9/11 - 9/15 are outliers due to the impact of cancellations in 2001." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/airlinesDelay.png"/></a>
  <p>Airline delays</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Airline+Overview&brunel_src=data%28%27sample%3AAirlineDelays.csv%27%29+area+x%28month%29+y%28Count%29+stack+color%28result%29+percent%28Count%29&description=Data+from+an+ASA+competition+showing+a+summary+of+which+days+are+the+worst+to+travel+on.+This+chart+shows+what+happens+on+a+per-month+basis&width=1000&height=800&control_height=0"><img title="Data from an ASA competition showing a summary of which days are the worst to travel on. This chart shows what happens on a per-month basis" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/airlinesDelay2.png"/></a>
  <p>Airline Overview</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B1%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Whiskey+data+as+a+simple+chart&width=1000&height=800&control_height=0"><img title="Whiskey data as a simple chart" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey1.png"/></a>
  <p>Whiskey Categories and Countries [1]</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B2%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+chord+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27chord%27+to+brunel+--+no+other+changes+needed+to+make+this+a+chord+diagram&width=1000&height=800&control_height=0"><img title="Adding 'chord' to brunel -- no other changes needed to make this a chord diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey2.png"/></a>
  <p>Whiskey Categories and Countries [2]</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B3%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+treemap+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27treemap%27+to+brunel+--+no+other+changes+needed+to+make+this+a+treemap+diagram&width=1000&height=800&control_height=0"><img title="Adding 'treemap' to brunel -- no other changes needed to make this a treemap diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey3.png"/></a>
  <p>Whiskey Categories and Countries [3]</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B4%5D&brunel_src=data%28%27sample%3Awhiskey.csv%27%29+bubble+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27bubble%27+to+brunel+--+no+other+changes+needed+to+make+this+a+bubble+diagram&width=1000&height=800&control_height=0"><img title="Adding 'bubble' to brunel -- no other changes needed to make this a bubble diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey4.png"/></a>
  <p>Whiskey Categories and Countries [4]</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Minard%27s+famous+map+of+Napoleon%27s+advance+on+Moscow&brunel_src=data%28%27sample%3Aminard-troops.csv%27%29+path+x%28long%29+y%28lat%29+color%28direction%29+size%28survivors%3A0%3A1250%29+split%28group%29+axes%28none%29+legends%28none%29+at%28-10%2C+0%2C+112%2C+80%29+style%28%27stroke%3Anone%3B+fill-opacity%3A1%27%29+%2B+data%28%27sample%3Aminard-cities.csv%27%29+text+x%28long%29+y%28lat%29+label%28city%29+style%28%27fill%3Ablack%3Bfont-family%3ATimes%3B+font-size%3A12pt%27%29+%2B++data%28%27sample%3Aminard-troops.csv%27%29++size%28survivors%3A0%3A1250%29+x%28long%29+y%28lat%29+style%28%27fill-opacity%3A0%3Bstroke-opacity%3A0%27%29+tooltip%28group%2C+survivors%2C+direction%29+%7C+data%28%27sample%3Aminard-temp.csv%27%29+line+x%28long%29+y%28temp%29+at%280%2C+60%2C+110%2C+100%29+style%28%27stroke%3Agreen%27%29+%2B+data%28%27sample%3Aminard-temp.csv%27%29+text+x%28long%29+y%28temp%29+label%28temp%2C+%27%C2%B0C+%27%2C+month%2C+%27+%27%2C+day%29+style%28%27font-family%3A+Times%3B+font-style%3Aitalic%3B+fill%3Ablack%27%29&description=This+graph+shows+the+catastrophic+loss+of+life+in+Napoleon%27s+Grand+Army+as+it+advanced+on%2C+and+then+retreated+from+Russia.++The+size+of+the+army%2C+initially+422%2C000+strong%2C+is+shown+by+the+width+of+the+path.+Below+it%2C+aligned+with+the+main+chart%2C+is+a+temperature+chart+showing+the+increasingly+brutal+cold+which+followed+the+soldiers%27+retreat.&width=1000&height=450&control_height=0"><img title="This graph shows the catastrophic loss of life in Napoleon's Grand Army as it advanced on, and then retreated from Russia.  The size of the army, initially 422,000 strong, is shown by the width of the path. Below it, aligned with the main chart, is a temperature chart showing the increasingly brutal cold which followed the soldiers' retreat." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/minard1.png"/></a>
  <p>Minard's famous map of Napoleon's advance on Moscow</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Big+Ten+Football+Wins&brunel_src=data%28%27sample%3ABigTenWins.csv%27%29+bubble+x%28Division%2C+Team%29+size%28Win%29+color%28Team%29+label%28Team%29++sum%28Win%29+tooltip%28%23all%29+legends%28none%29+interaction%28select%29+at%280%2C-12%2C60%2C60%29+%7C+data%28%27sample%3ABigTenWins.csv%27%29+x%28Points_Allowed%29+y%28Points_Scored%29+interaction%28filter%29+tooltip%28Year%29+at%2860%2C10%2C100%2C45%29+%2B+data%28%27sample%3ABigTenWins.csv%27%29+x%28Points_Allowed%29+y%28Points_Scored%29+interaction%28filter%29++line+fit%28Points_Scored%29++%7C+data%28%27sample%3ABigTenWins.csv%27%29+x%28Year%29+y%28Win%29+area+stack+split%28Team%29+opacity%28%23selection%29+style%28%27stroke-width%3A.5%27%29+at%280%2C50%2C100%2C100%29&description=The+bubble+chart+shows+the+total+number+of+wins+for+each+Big+Ten+team+since+1950%2C+partitioned+by+the+current+East%2FWest+divisions.+Click+on+a+team+to+see+the+history+of+wins+per+each+year+as+they+compare+to+the+rest+of+the+Big+Ten+teams+over+time+as+well+as+a+plot+of+the+number+of+points+allowed+vs.+the+number+of+points+scored+for+each+year--which+also+includes+a+fit+line+to+show+the+trend.&width=1000&height=900&control_height=0"><img title="The bubble chart shows the total number of wins for each Big Ten team since 1950, partitioned by the current East/West divisions. Click on a team to see the history of wins per each year as they compare to the rest of the Big Ten teams over time as well as a plot of the number of points allowed vs. the number of points scored for each year--which also includes a fit line to show the trend." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bigtenwins.gif"/></a>
  <p>Big Ten Football Wins</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=NCAA+Division+1-A+Conference+Wins&brunel_src=data%28%27sample%3AConferences.csv%27%29+x%28Wins%29+y%28%23count%3Alinear%29+bar++transpose+sort%28%23count%3A+ascending%29+tooltip%28%23all%29+interaction%28select%29+at+%280%2C0%2C45%2C50%29+%7C+data%28%27sample%3AConferences.csv%27%29+chord+x%28As_Home%29+y%28As_Visitor%29+color%28%23count%29+interaction%28filter%29+tooltip%28%23all%29+at+%2845%2C0%2C100%2C60%29+%7C+data%28%27sample%3AConferences.csv%27%29+x%28As_Home%29+yrange%28Score_Difference%3Alinear%29+iqr%28Score_Difference%29+bar+interaction%28filter%29+at%280%2C60%2C50%2C100%29+tooltip%28%23all%29+%2B+data%28%27sample%3AConferences.csv%27%29+x%28As_Home%29+y%28Score_Difference%3Alinear%29+median%28Score_Difference%29+point+style%28%27symbol%3Arect%3Bborder-radius%3A5%27%29+interaction%28filter%29++tooltip%28%23all%29++%7C+data%28%27sample%3AConferences.csv%27%29+x%28As_Visitor%29+yrange%28Score_Difference%3Alinear%29+bar+interaction%28filter%29+iqr%28Score_Difference%29++tooltip%28%23all%29+at%2850%2C60%2C100%2C100%29+%2B+data%28%27sample%3AConferences.csv%27%29+x%28As_Visitor%29+y%28Score_Difference%3Alinear%29+median%28Score_Difference%29+point+style%28%27symbol%3Arect%3Bborder-radius%3A5%27%29+interaction%28filter%29++tooltip%28%23all%29&description=The+bar+chart+shows+the+total+number+of+wins+each+conference+has+against+opposing+conferences+since+1978.++Clicking+on+a+bar+shows+a+chord+chart+of+victories+for+the+selected+conference+against+opponents+in+other+conferences.++Darker+blue+indicates+a+greater+number+of+victories.++The+bottom+two+charts+show+the+spread+of+the+point+differentials+%28difference+between+final+game+scores%29+when+the+selected+conference+is+the+home+vs.+the+away+team.&width=1000&height=600&control_height=0"><img title="The bar chart shows the total number of wins each conference has against opposing conferences since 1978.  Clicking on a bar shows a chord chart of victories for the selected conference against opponents in other conferences.  Darker blue indicates a greater number of victories.  The bottom two charts show the spread of the point differentials (difference between final game scores) when the selected conference is the home vs. the away team." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/div1aconf.png"/></a>
  <p>NCAA Division 1-A Conference Wins</p>
</td>
</row>
</table>