# Recognized Research in Philosophy (RRIP): how the site is built and updated

The website is the single file `index.html` in the folder above this one. Everything in this `source` folder exists to produce that file. Nothing here needs to be uploaded for the site to work, but keeping it in the same GitHub repository means the data and the build travel together.

## Building the site

You need Python 3, which comes with macOS. No packages need installing. Open Terminal in the repository folder and run:

```
python3 source/build.py
```

That writes a new `index.html` in the repository folder. It also prints warnings about anything in the data that looks wrong, such as a misspelled department or a name it doesn’t recognize. Open `index.html` in a browser to check it, then commit and push.

## What lives where

Each fact is stored once. The most important consequence is that a philosopher’s department appears only in `people.csv`, so when someone moves, one cell changes and every page follows.

| File | What it holds |
|---|---|
| `data/people.csv` | Everyone who appears in any source, with their current department. |
| `data/departments.csv` | Every department name the site uses, whether it grants a philosophy PhD, its region, and its website. |
| `data/cyclers.csv` | One row per cycler, in the order their cards appear, with their website. |
| `data/cycle_papers.csv` | Every paper in every cycle. |
| `data/philosophers_annual.csv` | Every *Philosopher’s Annual* selection. |
| `data/sanders_prizes.csv` | Every Sanders Prize winner, runner-up, and honorable mention. |
| `data/book_prizes.csv` | Every book prize winner and honorable mention. |
| `data/book_prize_info.csv` | The six book prizes and their descriptions. |
| `data/citations.csv` | Every article on Weatherson’s most-cited lists. |
| `data/pgr.csv` | The *Philosophical Gourmet Report* top 50. |
| `data/apda.csv` | APDA’s ordered list of programs above the average placement rate. |
| `settings.json` | Dates and figures that appear in the prose. |
| `template.html` | The page itself, with all of its prose, styling, and code. |
| `build.py` | Combines the above into `index.html`. |
| `review/affiliations.csv` | Written by each build: everyone who earns credit, with their department and sources. |

The CSV files open in Excel, Numbers, or Google Sheets. Save them as CSV with UTF-8 encoding so that accented names survive.

### people.csv

- **name**: the person’s name as the site should show it on the *Philosopher’s Annual* page.
- **also_known_as**: other spellings used by other sources, separated by semicolons. For example, Jacob Nebel is listed as “Jake Nebel” here because that’s how his cycle card reads. Every source row must match either the name or one of these.
- **department**: the department that earns credit, spelled exactly as in `departments.csv`. Leave it blank for anyone who shouldn’t earn credit, such as emeriti or people at places without a philosophy PhD program.
- **note**: shown in place of a department when the person earns no credit, for example “Reed College (no PhD program)” or “Emeritus.”

A person whose department is listed in `departments.csv` with `phd` set to `no` earns no credit, and the site shows “(Department) (no PhD program)” unless the note says otherwise.

### departments.csv

- **phd**: `yes` or `no`.
- **region**: needed only for departments with a cycler. It feeds the demographics on the Cycle page. Use `US`, `UK`, `Canada`, `Continental Europe`, `Asia`, or `Australasia`.
- **website**: needed only for departments with a cycler.

## The yearly update

1. **Check affiliations.** Open `review/affiliations.csv`, which lists everyone who earns credit along with their department. Look for moves, retirements, and deaths, and then make the changes in `people.csv`. This is the slowest step. It’s also easy to hand off: give the file to Claude and ask it to check each person’s current department page and list the changes.
2. **Add the new year’s records.**
   - *Philosopher’s Annual*: add one row per selected article to `philosophers_annual.csv`, with the volume, the year of the literature, and the authors as printed, separated by commas. The page’s volume range and counts update on their own.
   - *Essay and Article Prizes* (`sanders_prizes.csv`): add one row per recognized essay or article, and one row per co-author. The prize column takes a Sanders area (such as Metaethics) or one of APA Article Prize, Berger Prize, Danto/ASA Prize, Stephen J. White Prize.
   - *Book prizes*: add one row per winner or honorable mention, and one row per co-author. Update `book_window_note` in `settings.json`, which explains missing years.
   - *Citations*: if Weatherson has published a new list, add the new year to `on_lists` for each article already in the file and add rows for articles new to the lists. Separate authors and list years with semicolons.
   - *The Cycle*: when someone completes a cycle, add their five papers to `cycle_papers.csv`. If they’re new, add a row to `cyclers.csv`, with `woman` set to `yes` where it applies.
   - Add anyone new to `people.csv`. The build warns about every name it can’t find, so the easiest way is to add the records first, run the build, and then add a row for each person it names.
3. **Update the comparisons when new editions appear.** Replace `pgr.csv` with the new *Gourmet* top 50 and update `pgr_edition`. Replace `apda.csv` with APDA’s new ordering and update the `apda_` entries. In `apda.csv`, the **department** column should give the site’s name for the program wherever the program has one.
4. **Update `settings.json`.** At minimum, change `as_of`.
5. **Build, check, and publish.** Run `python3 source/build.py`, deal with the warnings, look over `index.html` in a browser, and push.

## What still needs a hand

A few things are prose or judgment calls rather than data, so they live in `template.html` and need editing there:

- the topic breakdown and “Notably absent” line under Fun with the Data on the Cycle page;
- the Cycle + list of cyclers who have also published in a specialty journal;
- the descriptions of each source’s window and rules in the criteria boxes, apart from the dates, which update on their own;
- the prose on the Overview, Why?, and other pages.

Search `template.html` for the text you want to change. Leave anything inside double braces, like `{{as_of}}`, as it is, since the build fills those in.
