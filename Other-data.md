### Datasets

There are three other datasets containing potentially relevant data taken from the web.

| Name      | Description                                                                                                                |
|-----------|----------------------------------------------------------------------------------------------------------------------------|
| `events`  | The number of events listed on [bath.co.uk/events](https://www.bath.co.uk/events/) for each day in October 2014 through to December 2016              |
| `rugby`   | Dates, kick-off times and outcomes for Bath Rugby's home matches from September 2014 to December 2016, and the outcome of each match |
| `weather` | Daily weather records for Bath from [wunderground.com](https://wunderground.com) for 2014-10-17 to 2016-12-27                                        |

---

### Data import

Some of this data has been obtained by web scraping. The web-scraping functions are included in the package.

| Name         | Description                                                             |
|--------------|-------------------------------------------------------------------------|
| `get_events` | Count events advertised as taking place in Bath                         |
| `get_rugby`  | Find match dates, kick-off times and outcomes for Bath Rugby home games |