# MyWay - AI Search Problems

***
in this project , we will find the route with the shortest expected travel time, where travel time at 
A section is estimated by the average velocity in that section. <br>

the application will work with a data file "israel.csv" representing the Israeli road network .<br> We downloaded a map
from [openstreetmap](www.openstreetmap.org) website and conversion to a format that will be convenient to work .<br>
> db/israel.csv
<br>
<img width="450" height="190" alt="1" src="https://user-images.githubusercontent.com/69496372/89975585-cbaf5480-dc6e-11ea-93f5-52cbbfb990ba.png">
<br>

### structure :
israel.csv includes 944800 **rows** , each row describe a singe junction in israel .<br>
**first column** : junction index : [from 0 to 944799] <br>
**second column** : junction's latitude value .<br>
**3rd column** : junction's longitude value  .<br>
each column after that, describe a **Link** By 3 parameters separated by @ : 
* first parameter : Destination junction's index . 
* second parameter : link's length . 
* 3rd parameter : link's type . <br>

where link types defined in **info.py** file : there are 13 types : <br>
<img width="200" alt="Untitled" src="https://user-images.githubusercontent.com/69496372/89976329-d0750800-dc70-11ea-88bd-9e4d4eb38a1e.png">
<br>
## example : (openstreet map) : <br>
we choose a random junction in _Acre_ , marked in red , with coordinates : (32.9233454, 35.0712851). <br>
we see that there are a link between this junction and another 2 junctions : <br>
<img width="350"  height="250" alt="1" src="https://user-images.githubusercontent.com/69496372/89976742-edf6a180-dc71-11ea-9d00-d55de6cb7616.png">

this junction in israel.csv described with 626203 index : <br>
<img width="468" alt="2" src="https://user-images.githubusercontent.com/69496372/89976746-f058fb80-dc71-11ea-819b-59e8c97e75ef.png">
<br>
we see there are a path from this junction to : 626204 and 943029 : <br>
<img width="500" alt="3" src="https://user-images.githubusercontent.com/69496372/89976747-f0f19200-dc71-11ea-9c97-c6e474b496cd.png"><br>
we search about these two junctions (by a coordinates) in map to see if it matches: <br>
<img width="550" height="250" alt="4" src="https://user-images.githubusercontent.com/69496372/89976748-f18a2880-dc71-11ea-931c-b887e15fbdc1.png">



