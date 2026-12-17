# AstroStay | Stargazing near Acadia

[🔭 Try the Interactive Demo](https://huggingface.co/spaces/saloni-singh4/AstroStay)

Explore a sample Saturn viewing scenario using saved forecast data and compare two properties across different viewing hours.

A clear forecast doesn’t help if a tree blocks your telescope. On a trip to Acadia National Park, trees and a nearby building blocked my view from our accommodation. That experience led me to ask a question I couldn’t answer from a typical rental listing. **Which property gives me the most chances to see a particular planet during my stay?**

I built AstroStay as a Python prototype for my MS in Business Analytics at UMass Amherst. It compares five fictional stays near Acadia and explains why a target may be visible from one location but blocked at another.

![AstroStay recommends Ocean View Cottage for three hourly checks of Saturn](screenshots/overview.webp)

## Example search

For Saturn on December 17, 2026, I searched from 7 p.m. through 5 a.m. the following morning. Ocean View Cottage had three suitable checks at 7, 8 and 9 p.m. At 9 p.m., Forest Retreat had slightly less cloud cover (6%) than Ocean View Cottage (7%). A simulated obstruction blocked the view at Forest Retreat, giving Ocean View Cottage the advantage.

![Hourly viewing conditions for Forest Retreat and Ocean View Cottage](screenshots/hourly.webp)

This example reflects the forecast available during testing. A fresh search for a historical date will not reproduce that forecast.

## Run the notebook

1. Download [AstroStay.ipynb](./AstroStay.ipynb) and upload it to [Google Colab](https://colab.research.google.com/).
2. Choose **Runtime → Run all**. The notebook installs Gradio, Skyfield and Requests, writes a Python module to the Colab runtime and downloads astronomy data. Internet access is required.
3. In **Find a Stargazing Stay**, choose Saturn and today’s date. Set the start hour to 19 and the end hour to 5. Times are local to Maine. End hours 0–5 refer to the next morning.
4. Read the recommendation and compare the hourly tables. If no stay qualifies, check the status column for the reason.

Colab may create a temporary public Gradio link. Use fictional feedback only. The review CSV includes **all submissions in the same runtime**. Keep the CSV out of the repository and disconnect the runtime after testing.

## How a stay qualifies

AstroStay checks each property once per hour, including both endpoints. A 7 p.m. to 5 a.m. search on a normal night gives 11 checks per property.

- **Sky position** · Skyfield calculates the target’s altitude and direction. The target must be above the horizon.
- **Line of sight** · The target must clear both the simulated local obstacles and the estimated terrain in that direction.
- **Weather** · Forecast cloud cover must be 20% or less. Missing weather or terrain data prevents confirmation.

The property with the most qualifying checks is recommended. If none qualify, the app withholds a recommendation. The count measures individual opportunities and cannot guarantee continuous visibility.

## Data and limitations

| Input | Source or assumption |
| --- | --- |
| Target positions | [Skyfield](https://rhodesmill.org/skyfield/) with the DE421 ephemeris |
| Cloud cover | [Open-Meteo forecast](https://open-meteo.com/en/docs), requested for seven days |
| Terrain | [Open-Meteo elevation](https://open-meteo.com/en/docs/elevation-api) sampled along the viewing direction |
| Lodging | Real geographic coordinates paired with fictional property names, setup spots and obstruction measurements |

The app reports darkness at the start time using Bar Harbor as a reference. Darkness is not part of the hourly ranking. Each constellation uses one representative star. Guest reviews do not influence the ranking.

## Guest feedback

The sample review below illustrates how guests can report outdoor lighting, a factor the current ranking does not measure.

![Example review of Ocean View Cottage with outdoor lighting selected](screenshots/review.webp)

## Checks performed

| Scenario | Observed behavior |
| --- | --- |
| Saturn, overnight search | Recommended Ocean View Cottage and displayed the hourly results |
| Jupiter, same night | Reported no confirmed viewing opportunities |
| Date outside the forecast window | Marked cloud cover unavailable and withheld the recommendation |
| February 30 | Displayed a date validation message |
| Sample review | Displayed a confirmation and offered a CSV download |

## Project background

I chose the problem, explored ways to combine weather and astronomy data, and tested the Gradio interface. I used AI assistance for implementation, debugging and test design. A next step would be to compare simulated obstacles with verified observations from specific telescope setup spots.
