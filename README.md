# Height data: average height by country, US height and body percentiles, child growth

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25089759.svg)](https://doi.org/10.5281/zenodo.25089759)

Clean CSV copies of the public height datasets behind [Heights Compared](https://heightscompared.com), a free height comparison site. Each file below says where the numbers come from, which table they were read from, and which page on the site uses them. All heights are in centimetres.

These are the original researchers' numbers, re-typed into CSV for easier use. Nothing is estimated or modelled by us. If you use them, please cite the original source listed for each file.

## Files

### Average height by country (200 countries and territories)

[`data/country-height-2019.csv`](data/country-height-2019.csv): mean height of 19-year-olds in 2019, men and women, with 95% uncertainty intervals.

[`data/region-height-2019.csv`](data/region-height-2019.csv): the same for the world and 9 world regions.

- Source: NCD Risk Factor Collaboration (NCD-RisC). Height and body-mass index trajectories of school-aged children and adolescents from 1985 to 2019 in 200 countries and territories: a pooled analysis of 2181 population-based studies with 65 million participants. *Lancet* 2020;396:1511–1524. [doi:10.1016/S0140-6736(20)31859-6](https://doi.org/10.1016/S0140-6736(20)31859-6)
- Read from the NCD-RisC [country](https://www.ncdrisc.org/downloads/bmi-height-2020/height/all_countries/NCD_RisC_Lancet_2020_height_child_adolescent_country.zip), [regional](https://www.ncdrisc.org/downloads/bmi-height-2020/height/regional/NCD_RisC_Lancet_2020_height_child_adolescent_region.csv) and [global](https://www.ncdrisc.org/downloads/bmi-height-2020/height/global/NCD_RisC_Lancet_2020_height_child_adolescent_global.csv) CSV files, rounded to 0.1 cm.
- Used on: [average height by country](https://heightscompared.com/average-height), [average height for men](https://heightscompared.com/average-height-for-men), [average height for women](https://heightscompared.com/average-height-for-women).

### Height by year of birth, 1896–1996

[`data/country-height-by-birth-year-1896-1996.csv`](data/country-height-by-birth-year-1896-1996.csv): mean adult height at age 18 for people born in 1896, 1916, 1936, 1956, 1976 and 1996, by country.

- Source: NCD Risk Factor Collaboration (NCD-RisC). A century of trends in adult human height. *eLife* 2016;5:e13410. [doi:10.7554/eLife.13410](https://doi.org/10.7554/eLife.13410)
- This is a different study from the 2019 file above (age 18 by birth year, not age 19 in a calendar year), so the two do not match exactly. Don't mix them in one comparison.
- Used on: the century trend section of [average height by country](https://heightscompared.com/average-height).

### US adults: height, weight, BMI and waist percentiles, 2015–2018

[`data/us-adult-height-percentiles-2015-2018.csv`](data/us-adult-height-percentiles-2015-2018.csv),
[`data/us-adult-weight-percentiles-2015-2018.csv`](data/us-adult-weight-percentiles-2015-2018.csv),
[`data/us-adult-bmi-percentiles-2015-2018.csv`](data/us-adult-bmi-percentiles-2015-2018.csv),
[`data/us-adult-waist-percentiles-2015-2018.csv`](data/us-adult-waist-percentiles-2015-2018.csv): number examined, mean and the 5th to 95th percentiles for men and women aged 20 and over, overall and by 10-year age group. All race and Hispanic-origin groups.

- Source: Fryar CD, Carroll MD, Gu Q, Afful J, Ogden CL. Anthropometric Reference Data for Children and Adults: United States, 2015–2018. National Center for Health Statistics. *Vital Health Stat* 3(46). 2021. [PDF](https://www.cdc.gov/nchs/data/series/sr_03/sr03-046-508.pdf)
- Tables: height 9 (women) and 11 (men); weight 3 and 5; BMI 14 and 15; waist 19 and 20.
- Used on: [height percentile calculator](https://heightscompared.com/height-percentile) ([men](https://heightscompared.com/height-percentile/men), [women](https://heightscompared.com/height-percentile/women)), [3D body visualizer](https://heightscompared.com/body-visualizer), [BMI visualizer](https://heightscompared.com/bmi-visualizer), [weight loss simulator](https://heightscompared.com/weight-loss-simulator).

### Children 2–20: CDC stature-for-age LMS parameters

[`data/cdc-stature-for-age-lms-2-20.csv`](data/cdc-stature-for-age-lms-2-20.csv): L, M (median height, cm) and S by sex and age in months (half-month midpoints, e.g. 24.5 = 24.0–24.99 months). Any percentile or z-score can be computed from these with the standard LMS formula.

- Source: Kuczmarski RJ, Ogden CL, Guo SS, et al. 2000 CDC Growth Charts for the United States: Methods and Development. National Center for Health Statistics. *Vital Health Stat* 11(246). 2002. Data file: [statage.csv](https://www.cdc.gov/growthcharts/data/zscore/statage.csv) from [CDC growth chart data files](https://www.cdc.gov/growthcharts/cdc-data-files.htm).
- Used on: [child height percentile](https://heightscompared.com/child-height-percentile), [height predictor](https://heightscompared.com/height-predictor).

### Japan: height by age, 2019

[`data/japan-height-by-age-2019.csv`](data/japan-height-by-age-2019.csv): mean and standard deviation of height by sex, ages 5–17 and adult age groups.

- Ages 5–17 (`source` = `school`): 文部科学省「学校保健統計調査」令和元年度（2019年度）, 都道府県表 6 (全国). [e-Stat](https://www.e-stat.go.jp/dbview?sid=0003146482). Age is as of 1 April of the survey year.
- Adults (`source` = `nhns`): 厚生労働省「国民健康・栄養調査」令和元年（2019年）, 表14. [e-Stat](https://www.e-stat.go.jp/dbview?sid=0003224177)
- Used on: [身長偏差値チェッカー](https://heightscompared.com/ja/height-hensachi).

## Notes

- Means and percentiles come from measured heights in all of these sources, not self-reported ones.
- Country rows are sorted alphabetically, not by height. The region file lists the world first, then the regions in the order NCD-RisC gives them.
- Found a typo against the original table? Open an issue with the table and row.

## How to cite

Cite the original source of each file (listed above). If you also want to cite this CSV collection:

> Hsu, H. (2026). *Height data: average height by country, US height and body percentiles, and child growth (CSV with sources)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25089759

This DOI always points to the latest version. Each release also has its own DOI on [Zenodo](https://doi.org/10.5281/zenodo.25089759) (v1.0.0: [10.5281/zenodo.25089760](https://doi.org/10.5281/zenodo.25089760)).

## License and terms of the sources

- **NCD-RisC** (country, region and birth-year files): both papers are open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Lancet 2020: [PMC7658740](https://pmc.ncbi.nlm.nih.gov/articles/PMC7658740/); eLife 2016: [PMC4961475](https://pmc.ncbi.nlm.nih.gov/articles/PMC4961475/)). Cite the paper and NCD-RisC when you reuse these numbers.
- **CDC / NCHS** (US percentiles, growth chart LMS): works of the US federal government, in the public domain. Citing the report is still good practice.
- **Japan** (e-Stat): free to use, including commercially, under the [e-Stat terms of use](https://www.e-stat.go.jp/terms-of-use), which ask for the source. 出典：文部科学省「学校保健統計調査」、厚生労働省「国民健康・栄養調査」（政府統計の総合窓口(e-Stat)、https://www.e-stat.go.jp/）を加工して作成。
- The CSV layout and this README: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit "Heights Compared (heightscompared.com)".

"Edited" here means only that the numbers were selected and retyped into CSV; no value was changed.
