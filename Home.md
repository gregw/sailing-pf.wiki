The Historical Performance Factor (**HPF**) project provides an online database of elapsed times and
Time Corrected Factors (**TCF**s) for Australian sail racing, with statistical analysis and graphical
presentation. 
It is primarily for keel boats in the Australian fleet, but other nationalities, OTB and multihulls may 
also be included (accidentally or otherwise).

A **HPF** is a back-calculated Time Correction Factor (**TCF**) a boat would have needed, averaged across
all its recorded racing history, to have been near equal corrected time with a hypothetical 1.000 reference
boat.  The algorithms use [weighted factors](Factor-Design) to propagate quality and probability through 
the calculations. 

<h2 id="not-phs">Not a PHS Handicap</h2>
The **HPF** is not **PHS** handicaps. Whilst a **PHS** handicap can also be a
time correction factor (**TCF**), there are significant differences including:

- **HPF**s are calculated for the full Australian fleet. Races that a boat does not participate in may affect
  the **HPF**s allocated.
- The **HPF** is influenced by all the races a boat participates in, not just a single series or season.
- The **HPF** is non-deterministic. It results from an optimisation process that may produce different
  solutions for the same data, which are not guaranteed to converge to a single solution.
- The algorithms work on bulk data and cannot be applied week by week as a season progresses.
- There is no punitive element, which some handicap systems have.
- No attempt has been made to normalise the values with **PHS** handicaps allocated by clubs. The values are roughly
  normalised with IRC values.
- It is experimental, probably wrong and subject to change.

The **HPF** could be used as a handicap system, but not as a replacement for traditional **PHS** club handicaps.
It can be used to inform initial **PHS** handicap allocation.

<h2 id="algorithm-overview">Algorithm Overview</h2>
The **HPF** calculation uses any known measurement handicaps (ORC, AMS, IRC) to establish Reference Factors (**RF**s) for most boats
and designs. Boats are assigned an **RF** based on either their own measurement handicaps or their historic median
performance against boats already assigned an RF.  A design's **RF** is the weighted aggregation of all initial **RF**s
assigned to boats of that design. A boat's final **RF** is a weighted combination with the design **RF**.

Boat **RF**s are then used to calculate a reference time (**RT**) for every race for a hypothetical 1.000 reference
boat.  An optimisation process then allocates and refines **HPF**s for each boat by minimizing their corrected time
differences with the RT of all races they finished in.

The result is each boat is assigned a single number time correction factor for spinnaker,
non-spinnaker and 2-handed.  There are no separate factors for inshore, offshore, windward-leeward,
strong/medium/soft conditions etc.

Note that **TCFs are ALWAYS WRONG**, because if they were correct then every race would end in a tie.
At best, they are an approximate model of a possible reality — a poor substitute for One Design racing.

Measurement handicap for ORC and AMS data is taken from the corresponding official websites. IRC handicap
values are taken from public entry pages of IRC races.  Elapsed times are also taken from the
public results pages of clubs. There are data importers for BWPS, TopYacht and Sailsys results formats.
No personal details (owners, skippers etc.) are loaded, nor are any PHS allocated handicaps loaded or
considered. The **HPF** values and other analytical outputs are published under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Note also that this project is in early development and almost certainly contains errors, omissions and
accidental inclusions in both the data loaded and the analysis performed. Feedback, comments, requests,
and contributions are welcome via [GitHub](https://github.com/gregw/sailing-hpf).

<h2 id="the-problem">The Problem with Elapsed-Time Analysis</h2>

Rating yacht performance from elapsed times sounds straightforward, but the data is deeply
ambiguous. For any single race result, we do not know:

- **Race length** — the distance sailed varies with course set, tidal current, and the actual
  wind shifts encountered. Two races on the "same course" can differ significantly in
  effective length.
- **Weather conditions** — wind strength and direction, sea state, and tidal set affect
  different designs very differently. A light-air race favours some boats; a rough beat with
  strong tide favours others. The same boat can look fast or slow depending purely on conditions.
- **Course type** — a windward-leeward course tests upwind and downwind performance; a harbour
  race tests tacking angles in chop; a coastal race is dominated by navigation and current
  management. No single factor applies equally to all.
- **Extraordinary events** — a boat that breaks a halyard, fouls a mooring, or is becalmed in
  a localised hole looks poor against its history. Weather and tide gates can split a fleet so
  that half the boats experience entirely different conditions from the other half.
- **Crew and configuration** — a boat racing short-handed, with a pickup crew, with the sails
  from the wrong season, or with an owner learning the boat will look different from the same
  hull sailed by a skilled regular crew. We cannot distinguish boat speed from crew speed from
  elapsed times alone.
- **Luck** — starting position, tactical choices, and plain fortune introduce noise that no
  amount of statistical sophistication can fully remove.
- **Poor data quality** — competitors enter much of the data, so that there are many typos,
  abbreviations, sponsors names, punctuation differences, duplicate entries, etc. This makes it
  difficult to identify what is actually the same boat, or just a similar boat with a similar
  name (only so many names starting with J or X). There are also some extraordinarily wrong
  times entered.

Even if every one of those factors were stable, **sample sizes are tiny**. Most boats in a club
fleet do perhaps 20–50 races per year, often split across multiple series with changing competition.
A typical boat in this database may have 50–200 recorded finishes spanning several years. In the
context of statistical inference, where each observation is contaminated by all the unknowns
above, this is a very thin basis for a reliable estimate of anything. The HPF for a boat with
fewer than about 20 finishes should be treated as highly tentative.

The optimiser mitigates these problems — outlier down-weighting suppresses individual bad results;
the asymmetry principle discounts apparently extraordinary fast finishes; the weighted median
reference time reduces the influence of large-fleet outliers — but it cannot eliminate the
underlying uncertainty. The confidence weights and per-race residual charts are the honest
acknowledgement of this: a low-weight HPF and a wide residual scatter mean we genuinely do not
know what this boat should be handicapped at from its history alone.

**Measurement certificates help, but not primarily by providing accurate individual factors.**
Their main value is as a *common reference*: IRC, ORC, and AMS are all widely used, and a boat's
certificate value in any of those systems gives us a plausible starting point that is roughly
comparable across the fleet, across clubs, and across years. By anchoring the HPF optimisation
to certificate-derived Reference Factors, we ensure that the resulting factors are at least
expressed in a scale similar to other systems — so an HPF of 0.950 means roughly what IRC 0.950
means, which is something other clubs and handicappers can interpret. Without that anchor, HPF
values would be identified only up to an arbitrary global scale factor and would be meaningless
outside the specific fleet used to compute them.

<h2>Further reading:</h2>

- [Project Description](Project-Description) — data sources, standard candles, optimisation.
- [Processing Pipeline](Processing-Pipeline) — the pipeline from data ingestion to HPF
- [Factor Design](Factor-Design) — detailed design of the **HPF** optimisation algorithm
- [Performance Rank](Performance-Profile) — How to rate a boats performance
- [Presentation Layer](Presentation-Layer) - How the web UI is implemented
- [Data Sources and Formats](Data-Sources-And-Formats) and [Object Model](Object-Model-Architecture) - How the database is implemented.
- [Error Bars](Error-Bars) - How the error bars displayed are (poorly) calculated.
- [ID Strategy](Id-Strategy) - The strategy for creating unique IDs for boats, designs and clubs 

<h2 id="technology">Technology</h2>

- **Backend:** Java 21, Jetty 12.1 embedded (plain Jakarta servlets — no Spring)
- **Data store:** Jackson JSON/YAML files (file-per-entity persistence)
- **HTTP client:** Jetty HttpClient (API calls, web scraping)
- **HTML parsing:** JSoup (TopYacht scraping)
- **Fuzzy matching:** Apache Commons Text (Jaro-Winkler similarity)
- **Frontend:** Plain JavaScript, Plotly.js for interactive charts
- **Deployment:** Cloud Run or Fly.io (scale-to-zero)

The implementation and documentation for this project were largely created using AI, so
significant human review is required.

<h2 id="status">Status</h2>

**Phase 1 complete.** Data ingestion (six importers: SailSys boats/races, TopYacht, ORC, AMS,
BWPS), reference network construction (empirical conversion graph, DFS-based reference factor
computation), and an admin webapp (data browser, analysis charts, import scheduling) are all
operational.

**Phase 2 (HPF optimisation) is not yet implemented.** The alternating least squares HPF
optimisation described in the [Processing Pipeline](Processing-Pipeline) steps 13–19
remains to be built.

<h2 id="licence">Licence</h2>

- **Source code:** Apache License 2.0
- **Derived data (HPF values etc.):** CC BY-SA 4.0
- **Raw race results:** No claim — public record

<h2 id="contacts">Contacts</h2>

The source code for this project is available on
[GitHub](https://github.com/gregw/sailing-hpf). Please use the
[Issue system](https://github.com/gregw/sailing-hpf/issues) there for questions, comments, or
suggestions.
