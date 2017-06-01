### Datasets

The package contains approximately 1.3 million parking records from 8 car parks in Bath. These can also be accessed in more manageable chunks.

| Name                                                                                                                                               | Description                                       |
|----------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| `full_dataset`                                                                                                                                     | All parking records from 2014-10-17 to 2016-12-27 |
| `Avon_Street_CP`, `Charlotte_Street_CP`, `Lansdown_P+R`, `Newbridge_P+R`, `Odd_Down_P+R`, `Podium_CP`, `SouthGate_General_CP`, `SouthGate_Rail_CP` | Parking records by car park                       |
| `2014_10`, `2014_11`, ..., `2016_12`                                                                                                               | Parking records by month from 2014-10 to 2016-12  |

---

### Data import

Functions for importing the parking data from the Bath: Hacked datastore and for keeping records up to date.

| Name                               | Description                                                                    |
|------------------------------------|--------------------------------------------------------------------------------|
| `get_all_crude`, `get_range_crude` | Retrieve the full dataset (or a subset) of records from Bath: Hacked datastore |
| `refuel`, `refuel_crude`           | Update existing data frames with recent records                                |

---

### Data processing

The raw datasets contain many dubious entries. See [here](https://owenjonesuob.github.io/tdtvod-menu) for a detailed investigation into the data and the steps that can be taken to tidy it up.

| Name     | Description                                                                  |
|----------|------------------------------------------------------------------------------|
| `refine` | Process the raw parking records by removing duplicated and erroneous entries |