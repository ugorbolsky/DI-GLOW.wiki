#Welcome to the GLOW Project!



This week I took a deeper dive into the base assumptions of the project (more about that in my [Week 1 video](https://www.youtube.com/watch?v=BI3jlIo2hZI)). The heart of the project is the Open PV database - crowd-sourcing platform for collecting data on the size of the PV market. The database is initiated and supported by the National Renewable Energy Library (NREL), and has accumulated over 400k entries from utilities, installer companies and private owners. Let's take a look at how solar PV installations were growing across the country between 2000 and 2015. </p>

[[https://github.com/ugorbolsky/DI-GLOW/blob/master/New_solar_capacity.png]]

There is a certain lag in the reporting of installed capacity, which is why 2015 is showing a decline, so we will focus on 2000-2014 where data are more comprehensive. In monthly installed capacity, we see irregular spikes in installed capacity, and once we look into that in more detail- it turns out they reflect large one-time installations in different states. 

[[https://github.com/ugorbolsky/DI-GLOW/blob/master/Top%2010%20states.png]]
[[https://github.com/ugorbolsky/DI-GLOW/blob/master/New_solar_by_state.png]]

The next two map help us visualize the data. On the  below maps the solar PV capacity growth over the past 15 years. The base layer of the map shows the average energy price for electricity in that states over the same period of time. It is clear that high prices and PV capacity growth is correlated.

Growth of Solar PV capacity 2000 - 2016
[https://ugor03.cartodb.com/viz/da916dda-30fb-11e6-8a53-0e31c9be1b51/public_map](Growth of Solar vs Price)
<iframe width="100%" height="520" frameborder="0" src="https://ugor03.cartodb.com/viz/da916dda-30fb-11e6-8a53-0e31c9be1b51/embed_map" allowfullscreen webkitallowfullscreen mozallowfullscreen oallowfullscreen msallowfullscreen></iframe>

Solar Power Density Map 2016

<iframe width="100%" height="520" frameborder="0" src="https://ugor03.cartodb.com/viz/2dd0aca2-3289-11e6-a380-0ecfd53eb7d3/embed_map" allowfullscreen webkitallowfullscreen mozallowfullscreen oallowfullscreen msallowfullscreen></iframe>

A surprise factor is that the most robust solar markets are only marginally correlated with areas of the highest solar radiation in the USA - see the propensity of solar in states like New York, Connecticut and Illinois! Even more surprising - growth of solar in states with both low solar radiation and low utility prices - such as Montana, Wyoming, Idaho and Washington.

![Solar Radiation Map](http://www.nrel.gov/gis/images/eere_pv/national_photovoltaic_2012-01.jpg)

I hypothesize that there are three domains that determine the variability of solar market growth.

[[https://github.com/ugorbolsky/DI-GLOW/blob/master/Data%20for%20machine%20learning.png]]

<p>Now, the next step is to design and train machine learning models to determine what factors are significant for the spread of solar (supervised learning/linear regression)? What are the main clusters of consumers (unsupervised, k-means clustering)? Can we predict the emergence of new promising markets for solar?</p>
