# Brunel Visualization Language

Welcome to Brunel!

## General Information

Brunel was created by [Graham Wills](mailto:gwills@us.ibm.com) and [Dan Rope](mailto:drope@us.ibm.com) and is intended as a layer on top of low-level visualization technology that does not require programming to design compelling interactive visualizations. It is targeted at the data specialist (data scientist, data journalist) or anyone who wants to see their data in visual form rapidly and simply.

## Resources

* Use the interactive [language tutorial] (http://brunel.jupyter.ninja:9080/brunel-service/docs/)
* [Try it out online](http://brunel.mybluemix.net/gallery_app/renderer?title=Bubble+chart+of+2000+games&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FBGG+Top+2000+Games.csv%27%29+bubble+color%28rating%29+size%28voters%29+sort%28rating%29+label%28title%29+tooltip%28title%2C+%23all%29+legends%28none%29+style%28%27*+%7Bfont-size%3A+7pt%7D%27%29&description=A+simple+bubble+chart+showing+the+top+ranked+games.+The+color+shows+the+BGG+rating+and+the+size+of+each+bubble+represents+the+number+of+voters+for+that+game.+The+data+is+already+sorted+by+rank%2C+so+no+sort+was+needed.+Data+is+from+March+2015)
* Download the [latest build](https://github.com/Brunel-Visualization/Brunel/releases)
* Visit the [Github Home](https://github.com/Brunel-Visualization/Brunel)
* Request [features or raise issues] (https://github.com/Brunel-Visualization/Brunel/issues)


## Samples

Click on any visualization of interest below to open up the online viewer and editor where you can see the results live, edit the chart, and grab some HTML to embed in your system:

<table>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Bubble+chart+of+2000+games&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FBGG+Top+2000+Games.csv%27%29+bubble+color%28rating%29+size%28voters%29+sort%28rating%29+label%28title%29+tooltip%28title%2C+%23all%29+legends%28none%29+style%28%27*+%7Bfont-size%3A+7pt%7D%27%29&description=A+simple+bubble+chart+showing+the+top+ranked+games.+The+color+shows+the+BGG+rating+and+the+size+of+each+bubble+represents+the+number+of+voters+for+that+game.+The+data+is+already+sorted+by+rank%2C+so+no+sort+was+needed.+Data+is+from+March+2015."><img title="A simple bubble chart showing the top ranked games. The color shows the BGG rating and the size of each bubble represents the number of voters for that game. The data is already sorted by rank, so no sort was needed. Data is from March 2015." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggbubble.png"/></a>
  <p>Bubble chart of 2000 games</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Treemap+of+game+designers+and+mechanics&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FBGG+Top+2000+Games.csv%27%29+treemap+x%28designer%2C+mechanics%29+color%28rating%29+size%28voters%29+sort%28%23count%29+label%28published%29+tooltip%28%23all%2C+title%29+sum%28voters%29+mean%28rating%29+min%28published%29+list%28title%3A50%29&description=The+treemap+sizes+are+calculated+by+summing+the+votes+for+each+category%2C+and+the+color+is+the+mean+rating+for+games+in+those+categories.+Tooltips+list+the+titles%2C+and+labels+give+the+earliest+date+for+any+game+in+that+category.+Data+is+from+March+2015."><img title="The treemap sizes are calculated by summing the votes for each category, and the color is the mean rating for games in those categories. Tooltips list the titles, and labels give the earliest date for any game in that category. Data is from March 2015." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggtreemap.png"/></a>
  <p>Treemap of game designers and mechanics</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Chord+chart+for+game+player+age&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FBGG+Top+2000+Games.csv%27%29+chord+x%28categories%29+y%28playerage%29+color%28playerage%29+size%28%23count%29+tooltip%28%23all%29&description=The+chord+chart+shows+which+categories+of+games+are+rated+as+suitable+for+given+ages+of+players.+These+age+ratings+are+given+by+the+BGG+reviewers+and+are+the+median+responses+for+each+game"><img title="The chord chart shows which categories of games are rated as suitable for given ages of players. These age ratings are given by the BGG reviewers and are the median responses for each game" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/bggchord.png"/></a>
  <p>Chord chart for game player age</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=State+temperatures&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FUS+States.csv%27%29+bar+x%28state%29+yrange%28summer%2C+winter%29+color%28population%29+sort%28latitude%29&description=Differences+between+winter+and+summer+temperatures%2C+sorted+by+the+latitude+of+the+state.+Color+encodes+the+state+population."><img title="Differences between winter and summer temperatures, sorted by the latitude of the state. Color encodes the state population." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/statesbar.png"/></a>
  <p>State temperatures</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Text+Scatterplot+of+state+info&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FUS+States.csv%27%29+text+x%28area%29+y%28population%29+color%28dem_rep%3Ared-blue%29+label%28abbr%29+tooltip%28%23all%29+style%28%27font-size%3A36px%3Bfont-family%3Atimes%27%29&description=Areas+and+Populations+for+US+states%2C+colored+by+the+percentage+difference+in+votes+between+democrat+and+republican+in+the+2012+election."><img title="Areas and Populations for US states, colored by the percentage difference in votes between democrat and republican in the 2012 election." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/statestext.png"/></a>
  <p>Text Scatterplot of state info</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Interactive+linked+state+charts&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FUS+States.csv%27%29+x%28Income%29+y%28Violent_Crimes%29+color%28%23count%3Ablue%29+label%28%23selection%29+bin%28violent_crimes%2C+income%29+legends%28none%29+style%28%27.label+%7Bfont-size%3A40px%7D%27%29+interaction%28select%29+%7C+data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FUS+States.csv%27%29+bubble+color%28violent_crimes%3Ared%29+size%28population%29+sort%28population%29+label%28abbr%29+interaction%28filter%29&description=Linking+from+a+heatmap+of+state+data+to+a+bubble+plot+of+the+states+themselves"><img title="Linking from a heatmap of state data to a bubble plot of the states themselves" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/states2plots.gif"/></a>
  <p>Interactive linked state charts</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Airline+delays&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FAirlineDelays.csv%27%29+text+x%28month%29+y%28day%29+color%28count%3Ared%29+size%28count%3A200%29+label%28month%2C+%27%2F%27%2C+day%29+top%28result%3A1%29+sum%28count%29+axes%28none%29&description=Data+from+an+ASA+competition+showing+a+summary+of+which+days+are+the+worst+to+travel+on.+Note+that+the+time+period+9%2F11+-+9%2F15+are+outliers+due+to+the+impact+of+cancellations+in+2001."><img title="Data from an ASA competition showing a summary of which days are the worst to travel on. Note that the time period 9/11 - 9/15 are outliers due to the impact of cancellations in 2001." src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/airlinesDelay.png"/></a>
  <p>Airline delays</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Airline+Overview&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2FAirlineDelays.csv%27%29+area+x%28month%29+y%28Count%29+stack+color%28result%29+percent%28Count%29&description=Data+from+an+ASA+competition+showing+a+summary+of+which+days+are+the+worst+to+travel+on.+This+chart+shows+what+happens+on+a+per-month+basis"><img title="Data from an ASA competition showing a summary of which days are the worst to travel on. This chart shows what happens on a per-month basis" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/airlinesDelay2.png"/></a>
  <p>Airline Overview</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B1%5D&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2Fwhiskey.csv%27%29+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Whiskey+data+as+a+simple+chart"><img title="Whiskey data as a simple chart" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey1.png"/></a>
  <p>Whiskey Categories and Countries [1]</p>
</td>
</tr>
<tr>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B2%5D&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2Fwhiskey.csv%27%29+chord+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27chord%27+to+brunel+--+no+other+changes+needed+to+make+this+a+chord+diagram"><img title="Adding 'chord' to brunel -- no other changes needed to make this a chord diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey2.png"/></a>
  <p>Whiskey Categories and Countries [2]</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B3%5D&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2Fwhiskey.csv%27%29+treemap+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27treemap%27+to+brunel+--+no+other+changes+needed+to+make+this+a+treemap+diagram"><img title="Adding 'treemap' to brunel -- no other changes needed to make this a treemap diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey3.png"/></a>
  <p>Whiskey Categories and Countries [3]</p>
</td>
<td width="33%">
  <a href="http://brunel.mybluemix.net/gallery_app/renderer?title=Whiskey+Categories+and+Countries+%5B4%5D&brunel_src=data%28%27http%3A%2F%2Fwillsfamily.org%2Ffiles%2Fvis%2Fdata%2Fwhiskey.csv%27%29+bubble+x%28country%29+y%28category%29+color%28country%29+size%28%23count%29+sort%28%23count%29+label%28category%29+tooltip%28%23all%29&description=Adding+%27bubble%27+to+brunel+--+no+other+changes+needed+to+make+this+a+bubble+diagram"><img title="Adding 'bubble' to brunel -- no other changes needed to make this a bubble diagram" src="https://raw.github.com/Brunel-Visualization/Brunel/master/etc/src/main/resources/gallery/whiskey4.png"/></a>
  <p>Whiskey Categories and Countries [4]</p>
</td>
</tr>
</table>