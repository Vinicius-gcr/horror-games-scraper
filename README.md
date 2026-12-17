# Horror Games Data Scraper

Automated collection of public data about horror video games, done with [Browse AI](https://www.browse.ai/). The robot walks through the horror games category of the Portuguese Wikipedia and exports the title and the link of every entry to CSV.

The dataset can be used as context for a chatbot about games or for analysis of the genre catalog.

![Chart of the franchises that repeat in the collected dataset](docs/dataset-overview.png)

Counts taken straight from `jogos-de-terror.csv`: 100 rows, 74 distinct franchises, 12 of them appearing more than once. Titles were grouped by the part before the parenthesis or the colon, so sequels fall under the same franchise.

## Repository contents

| File | Description |
|---|---|
| `jogos-de-terror.csv` | Collected dataset: 100 records with the columns `Position`, `Game Title` and `Game Link` |
| `relatorio.pdf` | Work report: robot configuration, execution, screenshots, difficulties, ethical aspects and conclusion |

## How the data was collected

- **Source:** the horror video games category on the Portuguese Wikipedia.
- **Tool:** Browse AI.
- **Robot:** trained to recognize the repeated list of items on the page and to capture the title and the link of each game.
- **Result:** 100 records exported to CSV.

The link to the robot in the Browse AI panel is at the end of the report.

## Ethical aspects

Only public Wikipedia data was used. The project respects the site terms of use and avoids abusive collection that would overload the origin server.
