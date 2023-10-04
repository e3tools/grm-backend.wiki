## Create Administrative Levels (Rwanda)

### Create Administrative Levels
Create a CSV file Separated by `;` then use the following command

The CSV should have headers (For Rwanda):
---------
Latitude |	Longitude |	District |	Sector	Cell|
-------

`python3.10 manage.py load_administrative_levels ~/adm_levels.csv `

### Create Administrative levels in CouchDB (For Rwanda)
Run `python3.10 manage.py shell`
Run `from grm.utils import create_facilitators_per_administrative_level`
Run `create_facilitators_per_administrative_level()`

### Create Goverment Workers (For Rwanda)
Run `python3.10 manage.py shell`
Run `from authentication.utils import create_government_workers`
Run `create_government_workers()`


### Download full list of App User with Activation Code
Ru  `python3.10 manage.py shell`
Run `from authentication.utils import get_facilitators_with_code`
RUn `get_facilitators_with_code()`