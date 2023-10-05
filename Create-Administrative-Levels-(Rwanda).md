#### Create Administrative Levels (Rwanda)

You should have your participants in a separated CSV file Separated by `,` 
The CSV should have headers (For Rwanda):

Latitude | Longitude |  Name | District | Sector | Cell | ID No | Telephone
-- | -- | -- | -- | -- | -- | -- | -- 

then use the following command:

`python3.10 manage.py load_administrative_levels ~/adm_levels.csv `

##### Create Administrative levels in CouchDB (For Rwanda)
Run Python shell  `python3.10 manage.py shell`
Inside shell Execute 
```
from grm.utils import create_facilitators_per_administrative_level
Run `create_facilitators_per_administrative_level()
```

##### Create Government Workers (For Rwanda)
Run Python shell  `python3.10 manage.py shell`
Inside shell Execute 
```
from authentication.utils import create_government_workers
Run `create_government_workers()
```


##### Download full list of App User with Activation Code
Run Python shell  `python3.10 manage.py shell`
Inside shell Execute 
```
from authentication.utils import get_facilitators_with_code
Run `get_facilitators_with_code()
```