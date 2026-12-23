China now has as much meat per person as Germany: about 71 kg a year each in 2024. In 1961 it was 3 kg in China and 64 kg in Germany. This dataset gives the meat available per person in 180 countries, year by year since 1961, split into beef, pork, poultry, mutton and goat, and other meat.

## What stands out

- **Germany met China coming down.** Germans had 90 kg of meat each in 2010, and almost 100 kg at the peak in 1987. China drew level in 2023.
- **The United States is near the top.** It has 124 kg a person, more than anywhere except Tonga and Macao. Spain, at 108 kg, has five times what it had in 1961.
- **Chicken did most of the growing.** Poultry went from 3 kg per person worldwide in 1961 to 17 kg in 2024, and passed pork in 2017. Beef is where it was, at about 9 kg.
- **India still eats little.** It has 8 kg a person. The Democratic Republic of the Congo has the least, 3 kg.

## Data

`data/meat-per-person.csv` has one row per country or region, year and series, in kilograms per person per year.

- `all_meat_kg`: all meat. The kinds are in `beef_kg`, `pork_kg`, `poultry_kg`, `mutton_and_goat_kg` and `other_meat_kg`. Fish and offal are not included.
- `area_type`: `country`, or `group` for the world, regions and FAO's other groups.
- `series`: `2010 onwards` is FAO's current series. `1961 to 2013` is its older one. We keep both, and they overlap from 2010 to 2013.

"China" is mainland China. Hong Kong, Macao and Taiwan have their own rows, and there is a group row for all four.

## Caveats

- **This is meat available, not meat eaten.** FAO takes production, adds imports, subtracts exports and other uses, and divides by population. It is weighed before boning and cooking, and includes what shops and homes throw away, so people eat well under these amounts.
- **Don't join the two series without checking.** For China, Germany and the world they agree closely. For some countries they do not: in 2012 the old series gives Peru 22 kg and the current one 43 kg.
- **Small places can mislead.** Tourists eat some of the meat in places such as Macao and the Bahamas.
- Many figures are FAO's own estimates, mostly for poorer countries, and FAO revises recent years.
- The Soviet Union, Yugoslavia and Czechoslovakia have rows until they broke up.

## Source and licence

Food and Agriculture Organization of the United Nations (FAO), FAOSTAT, [Food Balances (2010-)](https://www.fao.org/faostat/en/#data/FBS) and [Food Balances (-2013)](https://www.fao.org/faostat/en/#data/FBSH), licensed under [Creative Commons Attribution 4.0](https://www.fao.org/contact-us/terms/db-terms-of-use/en/). We shortened some country names. FAO does not endorse this dataset.

## Upkeep

Updated annually, when FAO revises its food balances. A GitHub Actions job looks every quarter, runs `python3 scripts/build.py` and a data check, and commits if the figures changed. The figures above are from FAO's release of 21 December 2026.
