<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OutliersAnalytics/outliersanalytics.github.io/main/assets/images/logo-dark.png" />
    <img src="https://raw.githubusercontent.com/OutliersAnalytics/outliersanalytics.github.io/main/assets/images/logo-light.png" alt="Outliers Analytics" width="420" />
  </picture>
</p>

---

**Outliers Analytics** is electoral intelligence with statistical rigor. We turn Brazilian public data from the TSE (the electoral court) and the IBGE (the census bureau) into answers a campaign can act on, and we say how sure each answer is.

> *An outlier is the one who stands out from the crowd.*

## 🗳️ What the platform answers

**Voters**
- **Who is my voter?** Which slices of the electorate (gender, age, race, schooling, income) go with a candidate's or party's vote, polling place by polling place.
- **Who didn't vote?** Abstention, blank and null votes, and the profile of the places where people stayed home.

**Candidates**
- **Who won?** Winners by municipality or polling place, in a whole election, a head-to-head or a chosen group.
- **Who should share my ticket?** Running mates who are strong where you are weak, from how two candidates' votes move together across polling places.
- **Where are the strongholds?** Each candidate's or party's vote share on the map, down to the polling place.
- **Where is the race tightest?** Effective number of candidates and parties (Laakso–Taagepera).
- **Where did a party grow or shrink?** Vote-share change between two elections for the same office.

**Simulators**
- **Vote simulator:** a hypothetical scenario built from the real size of each group of voters.
- **Regression model:** multiple linear regression of the vote on census, GDP, population and religion data, at the finest geography with enough sample, with a warning when residuals show spatial autocorrelation (Moran's I).
- **Social media relevance:** compare profiles from the numbers you enter.

## 📐 How we work

- **Public data only:** official TSE and IBGE datasets, joined at the polling place level. Each polling place is matched to its census tract by its coordinates.
- **Honest about inference:** the vote is secret, so "a candidate does well among women" means "does well where there are more women voters". That is an ecological correlation, and the platform says "probably", not "certainly".
- **Methods in the open:** every page lists its data, its method and its references. See [sources and methods](https://outliers.app.br/ajuda.html) (in Portuguese).

**Coverage today:** votes and electorate profile for the state of São Paulo, from 2014 to 2026, plus the presidential vote for the whole country (2014, 2018, 2022 and 2026).

The platform is not open to the public yet. More at [outliers.app.br](https://outliers.app.br).

## 📫 Contact

Got questions or want to know more?  
Write to [contato@outliers.app.br](mailto:contato@outliers.app.br) or find us on [LinkedIn](https://www.linkedin.com/company/outliersanalytics).
