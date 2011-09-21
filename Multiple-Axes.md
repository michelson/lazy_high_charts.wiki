If you are trying to figure out how to use multiple axes, [[like this Highcharts example|http://www.highcharts.com/demo/?example=combo-multi-axes&theme=default]], the trick is to set your yAxes as an Array with all the options you need. Like so:

(It is recommended that you click "Edit Page" before copying and pasting this text, some browsers do not display the text properly.)

Controller:
<pre>
  @h = HighChart.new('graph') do |f|
    f.title(:text => "Population vs GDP For 5 Big Countries [2009]")
    f.x_axis(:categories => ["United States", "Japan", "China", "Germany", "France"])
    f.series(:name => "GDP in Billions", :yAxis => 0, :data => [14119, 5068, 4985, 3339, 2656])
    f.series(:name => "Population in Millions", :yAxis => 1, :data => [310, 127, 1340, 81, 65])

    yAxes = Array.new
    yAxes << {:title => {:text => "GDP in Billions", :margin => 70} ,}
    yAxes << {:title => {:text => "Population in Millions"}, :opposite => true}
    f.options[:y_axis] = yAxes

    f.legend(:align => 'right', :verticalAlign => 'top', :y => 75, :x => -50, :layout => 'vertical',)
    f.chart({:defaultSeriesType=>"column"})
  end
</pre>