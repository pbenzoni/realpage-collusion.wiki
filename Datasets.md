# Datasets

This is the master list of raw data which we are considering for the project. Follow the links below to explore documentation, citations and sources for the data.

## Federal Reserve Data

The Federal Reserve cultivates a wide variety of datasets. Over 6,000 datasets exist with the "Rent" tag (available at [https://fred.stlouisfed.org/tags/series?t=rent](https://fred.stlouisfed.org/tags/series?t=rent)), most of which are monthly, annual, or semiannual time series for rent levels or vacancy rates for either the US city average or individual cities / regions.

## Zillow Housing Data

Zillow makes aggregate data available for research at [https://www.zillow.com/research/data/](https://www.zillow.com/research/data/). These are generally Zillow-defined indices represented as time series or panel data, with separate cuts for geography (US / Metro / ZIP / City / County) and different types of residences (Single Family / Multifamily / Condos / Etc). Zillow no longer makes data on individual listings readily available.

## RealPage Data

RealPage issued an official statement denying allegations at [https://www.realpagepublicpolicy.com/realpagestatement](https://www.realpagepublicpolicy.com/realpagestatement). This statement includes some relevant data, such as RealPage's penetration rate in select metro areas as of May 2023. These penetration rates were used in some existing research, such as the [Biden-Harris White House Analysis](https://web.archive.org/web/20250116070912/https://www.whitehouse.gov/cea/written-materials/2024/12/17/the-cost-of-anticompetitive-pricing-algorithms-in-rental-housing/). Other researchers performed their own calculations of RealPage's penetration rate, such as in the [Washington Post Analysis](https://web.archive.org/web/20250116070912/https://www.whitehouse.gov/cea/written-materials/2024/12/17/the-cost-of-anticompetitive-pricing-algorithms-in-rental-housing/) (see more below). RealPage also provides a searchable map of listings at [RealPage Explore](https://www.realpage.com/explore/main), with a disclaimer that not all of these listings are managed by RealPage.

## Census Data

The US Census Bureau discloses information on the total housing inventory, primarily through the American Community Survey (ACS) and American Housing Survey (AHS). See [https://data.census.gov/table?t=Housing%20Units](https://data.census.gov/table?t=Housing%20Units) and [https://www.census.gov/programs-surveys/ahs/data/interactive/ahstablecreator.html?s_areas=00000&s_year=2023&s_tablename=TABLE1&s_bygroup1=1&s_bygroup2=1&s_filtergroup1=1&s_filtergroup2=1](https://www.census.gov/programs-surveys/ahs/data/interactive/ahstablecreator.html?s_areas=00000&s_year=2023&s_tablename=TABLE1&s_bygroup1=1&s_bygroup2=1&s_filtergroup1=1&s_filtergroup2=1)

## IPUMS Data

IPUMS makes anonymized microdata underlying the U.S. Census publicly available. Hundreds of variables collected in the Census and ACS across decades, including annually from 2020-2023, are available. Relevant variables include data on the number of units in a responder's dwelling, dwelling characteristics like square footage and utilities, the average annual cost for owner-occupied units, and the rent level for rented units. This data does not include information on the owner of the units or whether they might use RealPage. See https://www.ipums.org/.

## Washington Post Data

The Washington Post conducted [its own analysis](https://www.washingtonpost.com/business/interactive/2025/realpage-lawsuit-rent-map/?next_url=https://www.washingtonpost.com/business/interactive/2025/realpage-lawsuit-rent-map/&tid=usw_paywall) of RealPage's algorithmic software. This included their own dataset of RealPage's penetration rate by metro area, which they created manually by identifying the number of units managed by companies named in lawsuits against RealPage, then comparing to the total multifamily housing inventory according to the 2023 American Community Survey. They also provide a searchable map which flags buildings managed by the named companies. This article is paywalled.

## Moody's CRE / Moody's REIS

This is a panel dataset with detailed information about individual buildings and rental listings throughout the U.S. and over time. It was used by Calder-Wang and Heung Kim (2024) in their analysis. Moody's does not offer individual licenses and can only be licensed through an organization.

## Dewey RentHub

Dewey is a subscription service which allows access to datasets for academic use. One such dataset is RentHub, which provides ad-hoc scraped information over time at the level of individual listings. Access to Dewey datasets for an individual research team costs $3,600 per year (list price). See https://app.deweydata.io/products/b91bcce8-9c2e-4d56-8ee0-19f24837738b/package.