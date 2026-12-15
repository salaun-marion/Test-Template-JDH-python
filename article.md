::: {.cell .markdown editable="true" slideshow="{\"slide_type\":\"\"}" tags="[\"title\"]"}
# Let\'s push this to the main branch
:::

::: {.cell .markdown tags="[\"contributor\"]"}
\### Contributor1FirstName Contributor1LastName
[![orcid](https://orcid.org/sites/default/files/images/orcid_16x16.png)](https://orcid.org/ORCID_ID)
Institution
:::

::: {.cell .markdown tags="[\"contributor\"]"}
### Contributor2FirstName Contributor2LastName [![orcid](https://orcid.org/sites/default/files/images/orcid_16x16.png)](https://orcid.org/ORCID_ID_IF_EXIST)

Institution
:::

::: {.cell .markdown tags="[\"contributor\"]"}
### Contributor3FirstName Contributor3LastName [![orcid](https://orcid.org/sites/default/files/images/orcid_16x16.png)](https://orcid.org/ORCID_ID_IF_EXIST)

Institution
:::

::: {.cell .markdown tags="[\"copyright\"]"}
[![cc-by](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)
©`<AUTHOR or ORGANIZATION / FUNDER>`{=html}. Published by De Gruyter in
cooperation with the University of Luxembourg Centre for Contemporary
and Digital History. This is an Open Access article distributed under
the terms of the [Creative Commons Attribution License
CC-BY](https://creativecommons.org/licenses/by/4.0/)
:::

::: {.cell .markdown tags="[\"copyright\"]"}
[![cc-by-nc-nd](https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
©`<AUTHOR or ORGANIZATION / FUNDER>`{=html}. Published by De Gruyter in
cooperation with the University of Luxembourg Centre for Contemporary
and Digital History. This is an Open Access article distributed under
the terms of the [Creative Commons Attribution License
CC-BY-NC-ND](https://creativecommons.org/licenses/by-nc-nd/4.0/)
:::

:::: {.cell .code execution_count="6" tags="[\"cover\"]"}
``` python
from IPython.display import Image, display

display(Image("./media/placeholder.png"))
```

::: {.output .display_data}
![](18c1351aa28ce8aafccce02c5e6029f0e3729986.png)
:::
::::

::: {.cell .markdown tags="[\"disclaimer\"]"}
(optional) This article was orginally published (\...)
:::

::: {.cell .markdown tags="[\"keywords\"]"}
FirstKeyword, SecondKeyword, AlwaysSeparatedByAComma
:::

::: {.cell .markdown tags="[\"abstract\"]"}
This is an abstract (\...)
:::

::: {.cell .markdown}
## Introduction
:::

::: {.cell .markdown}
This is the first paragrah of running text with a citation example
:::

::: {.cell .code}
``` python
```
:::

::: {.cell .markdown editable="true" slideshow="{\"slide_type\":\"\"}" tags="[\"hermeneutics\"]"}
This is a hermeneutic paragraph
:::

::: {.cell .markdown editable="true" jdh="{\"module\":\"object\",\"object\":{\"source\":[\"table 1: label table 1\"]}}" slideshow="{\"slide_type\":\"\"}" tags="[\"table-1\"]"}
  Editor   1641   1798   1916
  -------- ------ ------ ------
  Senan    0.55   0.4    0.3
  Henry    0.71   0.5    0.63
:::

::: {.cell .markdown tags="[\"hidden\"]"}
:::

::: {.cell .code editable="true" slideshow="{\"slide_type\":\"\"}" tags="[]"}
``` python
# Check your Python version
from platform import python_version
python_version()

#!python -V
```
:::

::: {.cell .code execution_count="1" editable="true" slideshow="{\"slide_type\":\"\"}" tags="[]"}
``` python
# pandas package needs to be added to the requirements.txt 's file 
import pandas as pd
```
:::

:::: {.cell .code execution_count="2" editable="true" slideshow="{\"slide_type\":\"\"}" tags="[]"}
``` python
df = pd.read_csv("https://raw.githubusercontent.com/lux-org/lux-datasets/master/data/college.csv")
df
```

::: {.output .execute_result execution_count="2"}
<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Name</th>
      <th>PredominantDegree</th>
      <th>HighestDegree</th>
      <th>FundingModel</th>
      <th>Region</th>
      <th>Geography</th>
      <th>AdmissionRate</th>
      <th>ACTMedian</th>
      <th>SATAverage</th>
      <th>AverageCost</th>
      <th>Expenditure</th>
      <th>AverageFacultySalary</th>
      <th>MedianDebt</th>
      <th>AverageAgeofEntry</th>
      <th>MedianFamilyIncome</th>
      <th>MedianEarnings</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Alabama A &amp; M University</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>Southeast</td>
      <td>Mid-size City</td>
      <td>0.8989</td>
      <td>17</td>
      <td>823</td>
      <td>18888</td>
      <td>7459</td>
      <td>7079</td>
      <td>19500.0</td>
      <td>20.629999</td>
      <td>29039.0</td>
      <td>27000</td>
    </tr>
    <tr>
      <th>1</th>
      <td>University of Alabama at Birmingham</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>Southeast</td>
      <td>Mid-size City</td>
      <td>0.8673</td>
      <td>25</td>
      <td>1146</td>
      <td>19990</td>
      <td>17208</td>
      <td>10170</td>
      <td>16250.0</td>
      <td>22.670000</td>
      <td>34909.0</td>
      <td>37200</td>
    </tr>
    <tr>
      <th>2</th>
      <td>University of Alabama in Huntsville</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>Southeast</td>
      <td>Mid-size City</td>
      <td>0.8062</td>
      <td>26</td>
      <td>1180</td>
      <td>20306</td>
      <td>9352</td>
      <td>9341</td>
      <td>16500.0</td>
      <td>23.190001</td>
      <td>39766.0</td>
      <td>41500</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Alabama State University</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>Southeast</td>
      <td>Mid-size City</td>
      <td>0.5125</td>
      <td>17</td>
      <td>830</td>
      <td>17400</td>
      <td>7393</td>
      <td>6557</td>
      <td>15854.5</td>
      <td>20.889999</td>
      <td>24029.5</td>
      <td>22400</td>
    </tr>
    <tr>
      <th>4</th>
      <td>The University of Alabama</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>Southeast</td>
      <td>Small City</td>
      <td>0.5655</td>
      <td>26</td>
      <td>1171</td>
      <td>26717</td>
      <td>9817</td>
      <td>9605</td>
      <td>17750.0</td>
      <td>20.770000</td>
      <td>58976.0</td>
      <td>39200</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>1289</th>
      <td>University of Connecticut-Avery Point</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>New England</td>
      <td>Mid-size Suburb</td>
      <td>0.5940</td>
      <td>24</td>
      <td>1020</td>
      <td>12946</td>
      <td>11730</td>
      <td>14803</td>
      <td>18983.0</td>
      <td>20.120001</td>
      <td>86510.0</td>
      <td>49700</td>
    </tr>
    <tr>
      <th>1290</th>
      <td>University of Connecticut-Stamford</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>New England</td>
      <td>Mid-size City</td>
      <td>0.4107</td>
      <td>21</td>
      <td>1017</td>
      <td>13028</td>
      <td>4958</td>
      <td>14803</td>
      <td>18983.0</td>
      <td>20.120001</td>
      <td>86510.0</td>
      <td>49700</td>
    </tr>
    <tr>
      <th>1291</th>
      <td>California State University-Channel Islands</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Public</td>
      <td>Far West</td>
      <td>Mid-size Suburb</td>
      <td>0.6443</td>
      <td>20</td>
      <td>954</td>
      <td>22570</td>
      <td>12026</td>
      <td>8434</td>
      <td>12500.0</td>
      <td>24.850000</td>
      <td>32103.0</td>
      <td>35800</td>
    </tr>
    <tr>
      <th>1292</th>
      <td>DigiPen Institute of Technology</td>
      <td>Bachelor's</td>
      <td>Graduate</td>
      <td>Private For-Profit</td>
      <td>Far West</td>
      <td>Small City</td>
      <td>0.6635</td>
      <td>28</td>
      <td>1225</td>
      <td>37848</td>
      <td>5998</td>
      <td>7659</td>
      <td>19000.0</td>
      <td>21.209999</td>
      <td>68233.0</td>
      <td>72800</td>
    </tr>
    <tr>
      <th>1293</th>
      <td>Neumont University</td>
      <td>Bachelor's</td>
      <td>Bachelor's</td>
      <td>Private For-Profit</td>
      <td>Rocky Mountains</td>
      <td>Mid-size City</td>
      <td>0.7997</td>
      <td>25</td>
      <td>1104</td>
      <td>37379</td>
      <td>3298</td>
      <td>6991</td>
      <td>22313.0</td>
      <td>24.750000</td>
      <td>39241.0</td>
      <td>37300</td>
    </tr>
  </tbody>
</table>
<p>1294 rows × 16 columns</p>
</div>
:::
::::

::: {.cell .code}
``` python
```
:::
