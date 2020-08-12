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
* first parameter : target junction
