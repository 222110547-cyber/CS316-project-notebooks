# PM10 & Weather

How much does weather actually shape the air we breathe? This project looks at the relationship between PM10 concentrations and three meteorological variables (temperature, relative humidity, and wind speed) first in Riyadh, then across five US states with very different climates.

It started as a course project (CS316), but the results were consistent enough that it felt worth cleaning up and presenting it properly.

**The short version: humidity is the story.** In every dataset (Riyadh, Texas, Arizona, Oregon, Pennsylvania, Colorado) relative humidity was negatively correlated with PM10. And when I merged the US data and trained a Random Forest to predict PM10 from weather alone, humidity carried nearly 50% of the predictive power by itself.

## Why PM10?

Particulate matter (PM) is the catch-all term for the microscopic solid and liquid particles suspended in the air. PM10 means everything under 10 microns across (dust, pollen, mold) which makes it a reasonable single proxy for air pollution, especially in a place like Riyadh where dust does most of the damage. It's not the full picture (PM2.5, NO₂, and SO₂ all behave differently under the same weather), but sticking to one indicator kept the scope sane.

## Data

- Weather: [NASA POWER](https://power.larc.nasa.gov/)
- PM10, Riyadh: [KAPSARC Data Portal](https://datasource.kapsarc.org/)
- PM10, US states: [EPA](https://www.epa.gov/outdoor-air-quality-data)

## What I found

**Riyadh (2020).** Humidity and PM10 move in opposite directions, and the cooler winter months had the cleanest air. Both findings line up with Abdulqader et al. (2025), who studied the same question for Riyadh, our exact correlation values differ, but the directions agree. One big caveat: the Riyadh dataset only covers seven months of 2020, so the numbers deserve some skepticism even where the trends look right.

**Five US states.** Reliable, complete Gulf-region data turned out to be hard to get, so I widened the lens to the US, which has standardized and well-maintained environmental datasets. Texas, Arizona, Oregon, Pennsylvania, and Colorado were picked deliberately, they're about as meteorologically different from each other as you can get. The pattern held everywhere: humidity negatively correlated with PM10 in all five states, temperature generally positive, wind speed inconsistent.

**Random Forest.** After merging the state datasets into one dataframe, I trained a Random Forest Regressor to rank the three variables. Relative humidity came out on top with close to half the model's total feature importance.

<img width="790" height="490" alt="Image" src="https://github.com/user-attachments/assets/08d1ee70-99d7-4e86-b2b8-a56177232bb6" />

The physical intuition is simple enough: moisture helps pull coarse particles out of the air, while heat dries everything out and kicks dust back up.

## Repo layout

```
notebooks/    the analysis, numbered in order
report/       final write-up (PDF)
```


## Limitations

Worth being upfront about. PM10 is the only pollutant considered, and it can't tell a dust storm apart from traffic or industry, so attributing trends to specific causes is off the table. The Riyadh series is short. And because the weather–PM10 relationship varies a lot from region to region, none of this should be read as universal, it describes these six places over these time windows, nothing more.

## Reference

Abdulqader et al. (2025), *Evaluation of Meteorological Variables' Effects on PM10 Concentrations in Riyadh, Saudi Arabia.*
