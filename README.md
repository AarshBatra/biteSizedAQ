
<!-- README.md is generated from README.Rmd. Please edit that file -->

# biteSizedAQ

<!-- badges: start -->
<!-- badges: end -->

![](16.bite.sized.aq.turns.one.year.old/images/biteSizedAQ_transparent_logo.png)

## Background

Air pollution can feel like a giant, overwhelming issue, but the goal of
this project is to make air quality (AQ) information accessible and
understandable for everyone. The name ‘biteSizedAQ’ serves as a reminder
that even the largest problems can be tackled with small, manageable
steps. Instead of feeling overwhelmed, we can break down the air
pollution challenge into smaller tasks, taking each one step at a time.
By consistently taking these bite-sized, smart steps, we can
collectively make significant progress in managing air pollution.

All projects under this repository are free and open, provided under the
CC BY 4.0 International License. This ensures that anyone can use,
share, and build upon the work, making air quality information more open
and accessible for all.

This repository will continue to grow with new projects as and when I
find time. To kick things off, check out the first few projects below!

## Dream Tenets

![](images/9.png)

## General structure and how to navigate projects in this repo

- The number prefix at the start of every project folder/Rmd name is the
  project id under this repo.

- The latest project will show up top.

- E.g. Project 1 has the id 1. It corresponds to a project folder named
  `1.ind.block.pm2.5.sat.data.processing` which contains the project’s
  README file. In case of a project involving code and data an
  additional Rmd (with the same name as the project folder name)
  containing code can be found at the root of the biteSizedAQ repo.

- The corresponding helper R script(s) for different projects can be
  found under `R/` subfolder. These scripts will be grouped in broad
  themes. E.g. all satellited derived data processing functions will be
  in the sat data helper script and the names are descriptive enough for
  it to be easily identifiable.  

------------------------------------------------------------------------

## Project 32: **How Carbon Became a Commodity — and Why a Credit Is Only as Real as the Proof Behind It**

- Full blog post:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/32.carbon.markets.primer).

- ***Summary:*** If you’ve ever seen a flight offer to “offset” your
  seat, a product stamped “carbon neutral,” or a company promising “net
  zero,” you’ve already brushed up against carbon markets — usually
  without knowing what sits underneath. This piece builds the whole
  picture from scratch: what a carbon credit really is, the two things
  any credit can do (avoid a new emission, or remove carbon already in
  the air), and the two very different kinds of market — voluntary
  offsets bought by choice, and government cap-and-trade and taxes
  backed by law. From a farmer in India turning crop waste into biochar
  to a government capping a power plant, it follows who runs these
  markets, who actually gets paid, and why so many credits turn out to
  be worthless. The thread through all of it is trust: a credit is only
  as good as the proof that the tonne behind it was really saved, which
  is why verification — not the trees or the biochar — is the real
  battleground. Along the way: how both voluntary and government markets
  get gamed, the politics and lobbying that shape the rules, the new
  strain AI data centres are putting on corporate climate pledges, and
  why carbon pricing is only one of two levers, with cheap clean
  technology and, ultimately, human will deciding whether any of it
  works.

## Project 31: biteSizedVisual \#7: Reading Between the Rankings: India’s EV Shift, State by State in 6 Plots

- Full blog post:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/31.bite.sized.vis.7.elec.mob.2025.report.analysis)

- ***Summary***: India wants 30% of vehicle sales to be electric by
  2030, and the report behind this post says much of that transition
  rests with the states. NITI Aayog and WRI India’s India Electric
  Mobility Index (IEMI) 2025 scores all 36 states and union territories
  from 0 to 100 on how far along they are. Delhi comes first with 84 and
  Dadra & Nagar Haveli and Daman & Diu last with 10. The score combines
  16 indicators into three themes: Transport Electrification (weighted
  50%), Charging Infrastructure (30%) and EV Research & Innovation
  (20%). This post starts with those official rankings and theme scores,
  then looks at the raw numbers behind them: who is actually buying
  electric, whether more chargers go with more EVs, and how clean the
  electricity charging them is. The ranking is a good quick reference,
  and the data underneath tells a richer story. It also covers what the
  index doesn’t measure, such as battery disposal and recycling, and
  what has changed in the states since the data was published.

- Raw data cleaning code can be found
  [here](https://github.com/AarshBatra/biteSizedAQ/blob/main/31.bite.sized.vis.7.elec.mob.2025.report.analysis.Rmd).

- ***Note:*** Read the License and Reuse section of the post to learn
  about the underlying raw data and policies regarding its
  dissemination.

## Project 30: biteSizedVisual \#6: Which pollutant sets India’s air quality index, month by month

- Full blog post:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/30.bite.sized.vis.6.india.aq.pollutants.season.trends)

- ***Summary:*** India’s CPCB publishes daily AQI bulletins, which
  UrbanEmissions.info compiled into a single 2015–2025 table
  ([Link](https://github.com/urbanemissionsinfo/AQI_bulletins/blob/main/data/Processed/AllIndiaBulletinsMaster2025_openrefined.csv)).
  Across ~470,000 city-day readings from 297 cities, it tracks each
  day’s “prominent pollutant” — the one that set the AQI — and finds
  that across 11 years from 2015 to 2025, PM10 (coarse dust) leads on
  about 49% of city-days and PM2.5 on about 32%, shifting by season:
  PM2.5 in winter, PM10 summer through monsoon, ozone in the pre-monsoon
  heat, CO in the rains. Throughout, “prominent” means worst against
  that pollutant’s own limit that day — not most abundant or most
  harmful.

  Two season-grouped charts made by biteSizedAQ show the monthly mix and
  possible explanations behind the patterns. Read the full blog above to
  learn more.

- Raw data cleaning code can be [found
  here](https://github.com/AarshBatra/biteSizedAQ/blob/main/30.bite.sized.vis.6.india.aq.pollutants.season.trends.Rmd).

- High Resolution plots from the blog can be [found
  here](https://github.com/AarshBatra/biteSizedAQ/tree/main/30.bite.sized.vis.6.india.aq.pollutants.season.trends/images).

## Project 29: PIB India Environmental Press Releases Log - Tracker

- Full blog post:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/29.pib.pol.env.themes.log)

- PIB India Environmental Press Releases Log Tracker Google Sheet:
  [Link](https://docs.google.com/spreadsheets/d/17l3TV2HKd0WfQz5OvB-bbIqGohB4Cs3LulZtjMYD3tU/edit?gid=1737040458#gid=1737040458)

- ***Summary:*** An automated, public tracker that logs India’s
  pollution-, environment-, and climate-related press releases from the
  Press Information Bureau (PIB) to a live Google Sheet. Built in R and
  running on a GitHub Actions schedule, it reads PIB’s RSS feed every
  couple of hours, scans each release’s full text against a
  configurable, multi-layered keyword filter (with contextual and
  co-occurrence rules to catch genuine environmental content while
  screening out incidental mentions), tags each match with a rough topic
  category, and appends it to the sheet — deduplicated, so the log grows
  cleanly into a searchable, linkable archive. The entire scope is
  driven by a single keyword config file, so anyone can fork the project
  and repoint it at a different topic without touching the code.

## Project 28: 🎉 biteSizedAQ Turns Two!: Coming Clean About the Planet

*Two years writing about air pollution, and what it taught me about why
we keep solving ourselves into new problems*

Link to the full blog post:
[Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/28.coming.clean.about.the.planet)

## Project 27: The Same Number on Your Air Quality App Could Be Four Different Kinds of Bad — Based on Where You Are

- Introduction: Air quality apps give you a number. That number - PM2.5,
  tells you the weight of tiny particles floating in the air around you.
  Governments regulate it, doctors cite it, and millions of people check
  it every morning. But weight turns out to be a surprisingly poor guide
  to how harmful those particles actually are. The same reading in
  Delhi, London, Beijing, and Los Angeles can represent four completely
  different chemical realities — different particle counts, different
  surface areas, different chemical coatings, different health
  consequences. This piece explains why, using those four cities as
  entry points into a problem that affects the air most of the world
  breathes.

- Link to the full blog post:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/27.same.number.four.diff.kinds.of.bad)

## Project 26: A Metadata Gap in Global Air Quality Monitoring — and One Paper’s Attempt to Fix It

- Introduction: Governments around the world have spent decades building
  networks of air quality monitors — devices that sit beside highways,
  in city parks, and near factory fences, quietly measuring the air we
  breathe. But for a surprising share of these monitors, two basic
  questions went unanswered in official records: what kind of air is
  this station measuring, and what kind of place is it sitting in?

  A new paper by Renna et al. (2026), published in Scientific Data, set
  out to fix that. The result is METAIR — the first global harmonized
  dataset of governmental air quality station metadata for particulate
  matter, covering roughly 15,000 stations across 106 countries. This
  post walks through what the dataset reveals, how the researchers
  filled in the missing labels, and what it means for anyone trying to
  make sense of air quality data at scale.

- Link to the full blog post:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/26.bite.sized.vis.6.aq.metadata.gap.filled)

- Link to the underlying paper’s (Renna et al) data file used to
  generate maps:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/26.bite.sized.vis.6.aq.metadata.gap.filled/global_aq_mon_metadata/dataset)

- Link to the full paper by Renna et al:
  [Link](https://www.nature.com/articles/s41597-026-06797-0)

- Link to the my Rmd code for reproducing maps:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/26.bite.sized.vis.6.aq.metadata.gap.filled.Rmd)

- Share this visual with others!

## **Project 25: The First-Responder Sensor: Why Your Body is Your Most Localized Air Quality Tool**

- **Introduction:** Air quality apps and sensors have transformed how we
  monitor pollution — but they work best when paired with something you
  already carry: your own biology. A monitoring station kilometres away
  gives you valuable trend data, but your body is streaming something
  different — a live, hyper-local read of the air hitting your face
  right now.

  Your eyes sting at a particular junction every morning. The skyline
  loses its crispness before you’ve checked your phone. A metallic taste
  appears at the back of your throat on a hot afternoon. These aren’t
  random discomforts — they are signals, and learning to read them is
  the point of this piece.

  What follows maps six everyday biological responses to the specific
  pollutants behind them, explains the science in plain language, and
  shows you what to do when each signal appears. Not to replace your
  digital tools — but to help you use both together.  

- Read the full blog post:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/25.first.resp.sensor.human.body.aq.toolkit)

## **Project 24: The Human Ledger: 13 Ways the Air is Currently Deleting the Moments That Make You Human**

- **Introduction:** Air pollution is often discussed in the
  abstract—parts per million or atmospheric chemistry. It is typically
  treated as an environmental problem when, in reality, it is a
  biological heist. Every day spent breathing toxic air, a specific
  portion of vitality and the future is being liquidated.

  This isn’t just about “getting sick.” It is about the systemic erosion
  of the moments that make a life worth living — from the first breath
  to the last. I am introducing a suite of Human-Centric Metrics that
  translate air quality data into the actual units of human life: time,
  capacity, and development. By moving beyond chemical concentrations,
  we can finally quantify the silent theft of our most precious
  resource.

- **Read the full blog post:**
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/24.human.centric.aq.metrics)

## Project 23: biteSizedVisual \#5: 27 years of PM₂.₅ compliance across Indian states — and how the standard you choose changes the story

- Read the full blog here:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/23.bite.sized.vis.5.aq.st.mth.yr.blk.compliance.chart)

- The underlying data that powers the visualizations in this blog were
  processed and shared in biteSizedAQ - Project 22. Here is a [link to
  that
  project](https://github.com/AarshBatra/biteSizedAQ/tree/main/22.ind.block.mth.pm2.5.sat.data.processing.1998.2024).

- Link to high res plots and animations:
  [Link](https://github.com/AarshBatra/biteSizedAQ/tree/main/23.bite.sized.vis.5.aq.st.mth.yr.blk.compliance.chart/images).
  Please feel free to share. But, if you do just link back and give
  credit to this original source (see License and Reuse section in the
  blog).

## Project 22: Block level Satellite derived population weighted Monthly PM2.5 dataset for India from 1998-2024

- Read the blog post on [this
  link](https://github.com/AarshBatra/biteSizedAQ/tree/main/22.ind.block.mth.pm2.5.sat.data.processing.1998.2024).

- Specifically explore the Northern Plains of India data in this
  [interactive data
  explorer](https://india-northern-plains-aq-explorer.lovable.app).

- Download long and wide version of the processed monthly population
  weighted average pm2.5 India block level data from [this
  link](https://drive.google.com/drive/folders/12k87ckqgXW6A8B6OHNd9TtAmCndKLXE1?usp=sharing).

- Data Dictionary for both long and wide version of the dataset can be
  found in 2 separated tabs of this [Google
  Sheet](https://docs.google.com/spreadsheets/d/1lOgxsfelqSX0SyIUICVwLmrHziW45pl5E8D6UQ5AYB8/edit?usp=sharing).

- High resolution snapshots for all years, similar to the ones shown in
  the blog post can be found [in this folder of the
  repo](https://github.com/AarshBatra/biteSizedAQ/tree/main/22.ind.block.mth.pm2.5.sat.data.processing.1998.2024/monthly.india.pm2.5.snapshot.all.yrs).
  Feel free to share this further for outreach or awareness purposes.

- Data Processing pipeline Rmd file for this project can be found at the
  root of the biteSizedAQ repo. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/22.ind.block.mth.pm2.5.sat.data.processing.1998.2024.Rmd)
  to access the pipeline.

- Animations of pollution race charts and other experimental resources:
  state wise, geographical region wise and airshed wise: [Link to
  Folder](https://github.com/AarshBatra/biteSizedAQ/tree/main/22.ind.block.mth.pm2.5.sat.data.processing.1998.2024/experimental.plots)

- Subdistrict Level Monthly Compliance from 1998 to 2024 Plot: [Link to
  Folder](https://github.com/AarshBatra/biteSizedAQ/tree/main/22.ind.block.mth.pm2.5.sat.data.processing.1998.2024/experimental.plots).

## Project 21: 💔 The Air is Burning Our Futures: Why Our Fight for Clean Air is Drowning in Silence

- Read the full blog post here: [Link to
  Blog](https://github.com/AarshBatra/biteSizedAQ/tree/main/21.air.pol.comms.failing.rectification).
- After reading the blog please visit and explore the [Community
  Solutions Repository (The Google
  Doc)](https://docs.google.com/document/d/1oe6AMwiSRmhZHvvU_88P34nT4EbBW6CCmzEjMEbZ028/edit?tab=t.0#heading=h.9agtkc3b30lh)**.**

## Project 20: The Often Overlooked Air Pollutant: Understanding Pollen and Its Impact

- Read the full blog post here: [Link to
  Blog](https://github.com/AarshBatra/biteSizedAQ/tree/main/20.pollen.primer)

## Project 19: How to Unlock Earth’s Climate and Pollution Diary: From Million Year Old Sediment Cores to Modern Tree Rings

- Read the full blog post here: [Link to
  Blog](https://github.com/AarshBatra/biteSizedAQ/tree/main/19.aq.hist.paleo.climatology)

## Project 18: biteSizedVisual \#4: Air Quality Standards National Coverage for Criterial Pollutants Across the World

- Read the full blog post here and read about the stories of all those
  who applied and also find about the winners of the give away: [Link to
  Blog](https://github.com/AarshBatra/biteSizedAQ/tree/main/18.bite.sized.vis.4.who.nat.aq.st.database.2025)

- Link to raw WHO/Swiss TPH compiled national air quality standards
  database:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/18.bite.sized.vis.4.who.nat.aq.st.database.2025/raw.data.csv).
  Source: [Link](https://www.who.int/tools/air-quality-standards).

- Data Processing and Visualization pipeline Rmd file for this project
  is present at the root of the biteSizedAQ repo. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/18.bite.sized.vis.4.who.nat.aq.st.database.2025.Rmd)
  to access the pipeline.

- Link to high res final plot for sharing:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/18.bite.sized.vis.4.who.nat.aq.st.database.2025/high_res_plot.png)

## Project 17: 🎉 biteSizedAQ x AirGradient Monitors Giveaway Results!

- Read the full blog post here and read about the stories of all those
  who applied and also find about the winners of the give away: [Link to
  Blog](https://github.com/AarshBatra/biteSizedAQ/tree/main/17.bite.sized.aq.monitor.give.away.results)

- Thank you everyone who applied!

## Project 16: 🎉 biteSizedAQ Turns One! Celebrating with AirGradient Monitors Giveaway + New Logo Reveal

- Read the full blog post here and checkout biteSizedAQ’s new logo:
  [Link to
  Blog](https://github.com/AarshBatra/biteSizedAQ/tree/main/16.bite.sized.aq.turns.one.year.old)

- Fill in the Survey for a chance to win an outdoor AirGradient AQ
  monitor: [Link to Survey](https://forms.gle/PMf3dH2iwoq7ebrBA)

  - ***Deadline:*** June 22 (Sunday), 11:59 pm IST (Indian Standard
    Time, GMT+5:30)

  - Winners will be announced soon after the deadline

## Project 15: Block level Satellite derived population weighted Monthly PM2.5 dataset for India from 1998-2023

- Read the blog post on [this
  link](https://github.com/AarshBatra/biteSizedAQ/tree/main/15.ind.block.mth.pm2.5.sat.data.processing.1998.2023).

- Download processed data from [this
  link](https://drive.google.com/drive/folders/1OPraUtyrL-WOhdfa_972D3l3RUFtalgy?usp=drive_link).

- Data Dictionary for both long and wide version of the dataset can be
  found in 2 separated tabs of [this Google
  Sheet](https://docs.google.com/spreadsheets/d/1YyGe_gtmKB-FyWhD7XKY7cDpFcS23lcVWnQpbca2jr0/edit?gid=912722240#gid=912722240).

- High resolution snapshots for all years, similar to the ones shown in
  the blog post can be found in [this folder of the
  repo](https://github.com/AarshBatra/biteSizedAQ/tree/main/15.ind.block.mth.pm2.5.sat.data.processing.1998.2023/monthly.india.pm2.5.snapshot.all.yrs).
  Feel free to share this further for outreach or awareness purposes.

- Data Processing pipeline Rmd file for this project: Also, present at
  the root of the biteSizedAQ repo. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/15.ind.block.mth.pm2.5.sat.data.processing.1998.2023.Rmd)
  to access the pipeline.

## Project 14: Local Government Unit level Satellite derived population weighted PM2.5 dataset for Nepal from 1998-2023

- Read the blog post on [this
  link](https://github.com/AarshBatra/biteSizedAQ/tree/main/14.nep.lgu.pm2.5.sat.data.processing.1998.2023).

- Download processed data [from this
  link](https://drive.google.com/drive/folders/1zD2V5aGkY-YyRZMlVcPPNQMMMX7Ml2po?usp=drive_link).

- Data Processing pipeline Rmd file for this project: Also, present at
  the root of the biteSizedAQ repo. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/14.nep.lgu.pm2.5.sat.data.processing.1998.2023.Rmd)
  to access the pipeline.

## Project 13: Block level satellite derived population weighted PM2.5 dataset for India from 1998-2023

- Read the blog post on [this
  link](https://github.com/AarshBatra/biteSizedAQ/tree/main/13.ind.block.pm2.5.sat.data.processing.1998.2023).

- Download processed data from [this
  link](https://drive.google.com/file/d/1F2fQZwvqDuQGWUDR7CbISQVN4GvPgzMW/view?usp=drive_link).

- Data Processing pipeline Rmd file for this project: Also, present at
  the root of the biteSizedAQ repo. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/13.ind.block.pm2.5.sat.data.processing.1998.2023.Rmd)
  to access the pipeline.

## Project 12: Super Pollutants: The Deadly Link Between Air Pollution and Climate Change

- Read the blog
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/12.super.pollutants).

- Rmd for the blog can be found in the project’s respective folder
  number. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/12.super.pollutants/README.Rmd)
  to access it.

## Project 11: Different Approaches, Consistent Findings: How Researchers Measure Air Pollution’s Toll on Life

- Read the blog
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/11.air.pol.life.exp.calc.apte.other.methods).

- Rmd for the blog can be found in the project’s respective folder
  number. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/11.air.pol.life.exp.calc.apte.other.methods/README.Rmd)
  to access it.

## Project 10: biteSizedVisual \#3 - Air Quality Data Deficit: 45% of Nations Either Don’t Monitor or Monitor but Don’t Share Any Data

- See the Visual and blog
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/10.bite.sized.vis.3.openaq.gl.2024.report.summary).

- Underlying README Rmd file with R code used to generate the visual can
  be found
  [here](https://github.com/AarshBatra/biteSizedAQ/blob/main/10.bite.sized.vis.3.openaq.gl.2024.report.summary.Rmd).

- Rmd for the blog can be found in the project’s respective folder
  number. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/10.bite.sized.vis.3.openaq.gl.2024.report.summary/README.Rmd)
  to access it.

- Final processed data used to generate the visual:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/10.bite.sized.vis.3.openaq.gl.2024.report.summary/final.plot.data.csv).
  This is the same as the 2024 [Open AQ Global Landscape Report
  Worksheet](https://docs.google.com/spreadsheets/d/1SVd5ODK2cCEmV0eIS7gn6gmWMvUufxIOfaCOX8Ukb2w/edit?gid=0#gid=0)
  with countries and their tags, with an added data_sharing_status
  column for plotting purposes.

- Data Dictionary:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/10.bite.sized.vis.3.openaq.gl.2024.report.summary/data_dictionary.txt)

- High resolution PNG file for the Visual for quick sharing:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/10.bite.sized.vis.3.openaq.gl.2024.report.summary/final.plt.png)

## Project 9: biteSizedVisual \#2 - **India’s PM2.5 Pollution: A 25 year Story of Crisis and Contrast**

- See the Visual and blog
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/9.bite.sized.vis.2.ind.st.pol.time.series).

- Underlying README Rmd file with R code used to generate the visual can
  be found
  [here](https://github.com/AarshBatra/biteSizedAQ/blob/main/9.bite.sized.vis.2.ind.st.pol.time.series.Rmd).

- Rmd for the blog can be found in the project’s respective folder
  number. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/9.bite.sized.vis.2.ind.st.pol.time.series/README.Rmd)
  to access it.

- Final processed data used to generate the visual:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/9.bite.sized.vis.2.ind.st.pol.time.series/ind_st_lev_pol_1998_2020_final.csv)

- Data Dictionary:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/9.bite.sized.vis.2.ind.st.pol.time.series/data.dictionary.txt)

- High resolution PNG file for the Visual for quick sharing:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/9.bite.sized.vis.2.ind.st.pol.time.series/final.plt.png)

## Project 8: biteSizedAQ is excited to present a virtual poster at the American Geophysical Union (AGU) 2024 Meeting!

- Read all details about the presentation, how to attend and more
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/8.bite.sized.aq.agu.2024).

- View the Interactive Poster in AGU 2024 i poster gallery
  [here](https://agu24.ipostersessions.com/?s=44-C2-EF-00-5E-C4-D9-49-C9-F1-E2-DD-3B-B0-99-E9).

## Project 7: Introducing biteSizedVisuals Series: Tackling Air Pollution One Plot at a Time!

### biteSizedVisual \#1: When the Air Chokes: Can India Break Free from Pollution’s Grip?

- See the Visual and blog
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/7.bite.sized.vis.1.ind_bl_pol_dist).

- Underlying README Rmd file with R code used to generate the visual can
  be found
  [here](https://github.com/AarshBatra/biteSizedAQ/blob/main/7.bite.sized.vis.1.ind_bl_pol_dist.Rmd).

- Rmd for the blog can be found in the project’s respective folder
  number. Here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/7.bite.sized.vis.1.ind_bl_pol_dist/README.Rmd)
  to access it.

- Final processed data used to generate the visual:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/7.bite.sized.vis.1.ind_bl_pol_dist/final_data.csv)

- Data Dictionary:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/7.bite.sized.vis.1.ind_bl_pol_dist/data.dictionary.txt)

- PNG file for the Visual for quick sharing:
  [Link](https://github.com/AarshBatra/biteSizedAQ/blob/main/7.bite.sized.vis.1.ind_bl_pol_dist/final.plot.png)

## Project 6: Computing with Conscience: Evolving from Carbon Aware to Grid Aware for Truly Sustainable Computing

- Read the blog
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/6.carbon.aware.computing).

- Underlying README Rmd file can be found in the project’s respective
  folder number and here is a [quick
  link](https://github.com/AarshBatra/biteSizedAQ/blob/main/6.carbon.aware.computing/README.Rmd)
  to access it.

## Project 5: Facing Two Fronts: The Intersection of Air Pollution and Climate Change

- Read the blog
  [here.](https://github.com/AarshBatra/biteSizedAQ/tree/main/5.aq.climate.change)

- Underlying README Rmd file can be found in the project’s respective
  folder number and here is a [quick link to access
  it.](https://github.com/AarshBatra/biteSizedAQ/blob/main/5.aq.climate.change/README.Rmd)

## Project 4: Monitoring Air Quality: The Power of Satellite Based Remote Sensing

- Read the blog
  [here.](https://github.com/AarshBatra/biteSizedAQ/tree/main/4.aq.remote.sensing)

- Underlying README Rmd file can be found in the project’s respective
  folder number and here is a [quick link to access
  it.](https://github.com/AarshBatra/biteSizedAQ/blob/main/4.aq.remote.sensing/README.Rmd)

## Project 3: Air Quality Data Management Systems Landscape: Navigating Challenges and Opportunities

- Read the blog
  [here.](https://github.com/AarshBatra/biteSizedAQ/tree/main/3.aq.dms)

- Underlying README Rmd file can be found in the project’s respective
  folder number and here is a [quick link to access
  it.](https://github.com/AarshBatra/biteSizedAQ/blob/main/3.aq.dms/README.Rmd)

## Project 2: Deciphering Air Pollution Units: Essential Insights for Informed Action

- Read the blog
  [here.](https://github.com/AarshBatra/biteSizedAQ/tree/main/2.air.pol.units.explainer)

- Underlying README Rmd file can be found in the project’s respective
  folder number and here is a [quick link to access
  it.](https://github.com/AarshBatra/biteSizedAQ/blob/main/2.air.pol.units.explainer/README.Rmd)

## Project 1: Block level satellite derived population weighted air pollution dataset for India from 1998-2022

- Read more about this project and download processed data from
  [here](https://github.com/AarshBatra/biteSizedAQ/tree/main/1.ind.block.pm2.5.sat.data.processing).
  This folder is present at the root of the repo.

- Data Processing pipeline Rmd file for this project: Also, present at
  the root of the biteSizedAQ repo. Here is a [quick link to access the
  pipeline.](https://github.com/AarshBatra/biteSizedAQ/blob/main/1.ind.block.pm2.5.sat.data.processing.Rmd)
