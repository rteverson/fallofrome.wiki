## How to organize your csv data collections\
[(Shawn Hill's talk slides on this)](https://docs.google.com/presentation/d/1COLhUwmg57cayIbF__4e5RfH5JhtJNlbxIyOKIoRKv6Q/edit?usp=sharing)\

We will use a common 'core' set of columns for all our data, which will be the same across all your projects. Alongside those, you will each use the topic-specific headings you have come up with.\

A commented csv file is available here. What follows is a list of the core columns, and notes explaining their use.\

* __NameModern__\
Either the commonly-known name/title in English, or, if not previously named, the name you assign\
* __NameAncient__\
If not known, null if known, name in antiquity\
* __LocationAncient1__
* __LocationAncient2__
* __LocationAncient3__
Use these three to give ancient location if known from most specific to least, nul if not, or if not needed. \

* __LocationModern1__\ Use these three to give modern location if known from most specific to least, nul if not, or if not needed. 
* __LocationModern2__
* __LocationModern3__
* __Lat__ \
Decimal latitude (no degree symbols º)
* __Long__\
Decimal longitude (no degree symbols º)
* __GeolocationSource__ How do we know the location? Use the following terms:
    - Extant (still standing)

    - Archaeological excavation (scientific excavation)

    - modern discovery (found, by a looter, lucky farmer, Renaissance collector, etc)

    - Documentary evidence (a primary source or sources describe the location)

    - Hypothesis (a published scholar has plausible thesis)

    - Conjecture (a reasonable guess by you, or by another)

* __GeolocationCitation__\ (where did you get the coordinated from; eg. google maps, wikipedia, etc.
* __GeolocationCertainty__\ (% certainty that the location on the map is the original location of the item)
* __Date__\
(date as given in your research source, eg 4th century, 1152, etc.)
* __DateLow__\
lowest likely date
* __DateHigh__\
highest likely date
* __DateDecision__\
a plausible point in this range. You can either calculate this as the mathematical mean, or cheat the number if that is more accurate.

* __...subject-specific columns go here...__

* __Notes1__\
Any notes on the above, eg on the dating decision, or how the location can be argued for
* __Notes2__\
Any notes on the above, eg on the dating decision, or how the location can be argued for
* __Notes3__\
Any notes on the above, eg on the dating decision, or how the location can be argued for
* __Citation1__\
Scholarly source where you found the information here
* __Citation2__\
Scholarly source where you found the information here

