<p align="center"><img src="http://karakaip.web.elte.hu/EVP%20kepek/LogoW.png" alt="A Gonosz Buszsofőrök"/></p>

# CovidGorbe

## What is this program good for?
This program is able to ask for the current COVID data using Narrativa's API, shows the tendencies, graphs of the current Trend in a selected country.
Due to API limitations, we can only ask for around 63 days in a Hungary sized country, and around a month in an US sized country.
***
## Documents previously created
[Specification(Hungarian)](https://docs.google.com/document/d/1agYjU2qT0dWiGBYkdYsn1uLYd_WobfbxDnZppTq_6M0/edit#heading=h.1y810tw)

[Gantt-Diagrams comparison(Hungarian)](https://docs.google.com/document/d/1q_y0Jen8yrySyItZJ4Ff020WZGTAvdZyLtRcP35mDk0/edit#heading=h.fc4s0ju06we2)

[Presentation(Hungarian)](https://docs.google.com/presentation/d/1tCVRM7kLrMVByNuMZRcI3oHjOFiQOaji5UekDgPCfLs/edit#slide=id.p)

[User-Manual(Hungarian)](https://docs.google.com/document/d/1a-Ajg8N2VTzLQr87ygtUaAKILqfKDGDqborZGGnWOk0)
***
## UML diagram
<a href="http://karakaip.web.elte.hu/EVP%20kepek/CovidGorbe.jpg" target="_blank"><img alt="Uml diagram" src="http://karakaip.web.elte.hu/EVP%20kepek/CovidGorbe.jpg"></a>
***
## The abstract description of the classes

* apiCalling: Class that handles the API requests
* Config: Class reponsible for the config file
* Graph: Calculates and draws out the linear exponential, and running average graphs
* jUnit: For the jUnit test
* drawGraphs: Draws on the graphics panel in a new thread
* loadingPicture: Shows a picture while the drawGrapgh class handles the API request
* mainGUI: Generates the MainGUI
***
## JavaDoc
[The Javadoc is availble from this website](http://karakaip.web.elte.hu/JavaDoc/), or you can download it from the artifact.
***
## jUnit testing
For the testing, the Graph class tests the least squares method on a linear curve.
***
[In case you don't speak English very well, here's a link to this site in Hungarian, translated with Google Translate<sup>TM</sup>](https://github-com.translate.goog/bencusb/covid_trackandpredict/wiki?_x_tr_sl=auto&_x_tr_tl=hu&_x_tr_hl=hu&_x_tr_pto=nui)