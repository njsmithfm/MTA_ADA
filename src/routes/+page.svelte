<script>
  import { onMount } from "svelte";
  import SiteShell from "#lib/components/SiteShell.svelte";
  const title = "MTA Accessibility";
  onMount(() => {
    const script = document.createElement("script");
    script.src = "https://datawrapper.dwcdn.net/9oGDF/embed.js";
    script.defer = true;
    script.dataset.target = "#datawrapper-vis-9oGDF";
    document.head.appendChild(script);
  });
</script>

<svelte:head>
  <title>{title} | NJ Smith</title>
</svelte:head>
<SiteShell {title}>
  <div class="mta">
    <h1>Assessing MTA Accessibility</h1>

    <p>
      <strong class="intro-emphasis">My dad's in a wheelchair.</strong>
      Which means that if he were ever to visit me in NYC, I'd have to think through
      ways for us to get around easily. Knowing that MTA data is often publicly avaialable,
      I took the opportunity to build a data-dashboard-story summarizing the day-to-day
      operability the ADA equipment in New York's MTA subway stations.
    </p>
    <p>
      I live in Brooklyn, and in my first exploration of the MTA's accessible
      stations, I was happy to find that Brooklyn's ADA stations are arguably
      the most reliable, and come closest to 100% operability on average over
      the last 7 years.
    </p>
    <div id="hero-chart" class="top-chart">
      <iframe
        title="Is Brooklyn the MTA's Most Reliably ADA-Friendly Borough?"
        aria-label="Scatter Plot"
        id="datawrapper-chart-SmHQc"
        src="https://datawrapper.dwcdn.net/SmHQc/6/"
        scrolling="no"
        data-external="1"
      ></iframe>
    </div>

    <p>
      However, there is split opinion on these figures. Proportionally, all
      boroughs do perform consistently above 90% in the above graph, with an
      upward trend since around 2020.<sup>
        <a class="footnote-ref" href="#fn-1">1</a>
      </sup>
      This is promising, sure, but many still
      <a
        href="https://www.newschoolfreepress.com/2024/04/15/the-new-york-city-subway-remains-largely-inaccessible-to-the-disabled-community/"
        target="_blank"
      >
        complain
      </a>
      that the MTA leaves much to be desired for the disabled community.
    </p>
    <p>
      Where I live, the nearest ADA-compliant station is a half mile away, and
      the next two nearest options are each roughly a mile away. It presents an
      obvious and significant challenge for mobility-limited riders, and despite
      the upward trend in operability shown up top, many commuters remain left
      out. And while 90% reliability systemwide can
      <i>seem</i> good, it does also suggest a one-in-ten chance that someone in
      a wheelchair won't be able to get to their train.
    </p>

    <div class="layout">
      <div class="top-chart">
        <div id="datawrapper-vis-9oGDF">
          <noscript>
            <img
              src="https://datawrapper.dwcdn.net/9oGDF/full.png"
              alt="ADA‑Approved Subway Stations (Symbol map)"
            />
          </noscript>
        </div>
      </div>

      <div class="small-multiples">
        <h2 class="trends-title">12-Month Operability Trends</h2>

        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: The Bronx"
            src="https://datawrapper.dwcdn.net/IJXO5/"
            loading="lazy"
          ></iframe>
        </div>
        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: Manhattan"
            src="https://datawrapper.dwcdn.net/3wJkX/"
            loading="lazy"
          ></iframe>
        </div>

        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: Queens"
            src="https://datawrapper.dwcdn.net/cec6j/"
            loading="lazy"
          ></iframe>
        </div>
        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: Brooklyn"
            src="https://datawrapper.dwcdn.net/gcDaE/"
            loading="lazy"
          ></iframe>
        </div>
        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: Systemwide"
            src="https://datawrapper.dwcdn.net/aveGu/"
            loading="lazy"
          ></iframe>
        </div>
      </div>
    </div>

    <p>
      The borough sparklines next to the map above show how often on average
      (calculated by minutes of operability in a 24-hour-day) the ADA-equipped
      stations in that borough are functioning, expressed as a percentage.
      Lawsuits against the MTA
      <a
        href="https://www.nycourts.gov/REPORTER/3dseries/2020/2020_03203.htm"
        target="_blank"
      >
        have alleged that
      </a>
      "nearly 80% of New York City's subway stations (360 out of 472) are not equipped
      with any vertical accessibility, other than stairs."<sup>
        <a class="footnote-ref" href="#fn-2">2</a>
      </sup>
    </p>

    <p>
      The 2022 dip in citywide operability (the notable anomaly in an otherwise
      upward trend) could also indicate that the MTA's reporting contains blind
      spots. The equipment documentation itself lists omissions from their
      availability estimates: elevators out for capital rehabilitation, and
      "most third-party elevators" are simply excluded from the count. This
      means the numbers shown may already be inflated on first impression.
    </p>
    <div class="side-by-side">
      <div class="top-chart">
        <iframe
          title="Cumulative ADA Equipment Outages 2019‑Present (Timeline)"
          aria-label="Area Chart"
          src="https://datawrapper.dwcdn.net/26ViL/1/?embed=yes"
          scrolling="no"
          data-external="1"
        >
        </iframe>
      </div>

      <div class="top-chart">
        <iframe
          title="ADA Equipment Outages 2019‑Present (Boroughs)"
          aria-label="Grouped column chart"
          src="https://datawrapper.dwcdn.net/sREHy/4/?embed=yes"
          scrolling="no"
          data-external="1"
        >
        </iframe>
      </div>
    </div>
    <p>
      Then there's the outage data. Unscheduled failures run nearly double the
      scheduled ones across most boroughs (except The Bronx, unscheduled
      equipment outages number only around two thousand more than scheduled
      outages since 2019). The 2022 dip might not reflect actual deterioration;
      it might simply reflect a year when the agency reported differently, or
      when maintenance schedules shifted in ways that changed what got counted
      as "operability."
    </p>

    <p>
      To sum up, the upward trend, the borough-by-borough breakdown, the daily
      operability figures are all encouraging, but still limited. For
      straphangers who depend on ADA equipment, there's still plenty of room for
      improvement.
    </p>

    <div class="footnotes">
      <sup id="fn-1">
        <strong>1.</strong> It is important to note that Staten Island doesn't appear
        in these figures. The Staten Island Railway is separate from the New York
        City subway, and so the MTA does not include it in their equipment operability
        data.
      </sup>

      <sup id="fn-2"><strong>2.</strong> From a 2018 complaint.</sup>
    </div>

    <hr style="margin-top:1.5rem" />

    <div class="colophon">
      <address>
        This project has benefitted from Ben Welsh's many excellent tutorials,
        namely
        <a href="https://palewi.re/docs/first-automated-chart/" target="_blank">
          automating Datawrapper charts
        </a>
        and
        <a
          href="https://palewi.re/docs/go-big-with-github-actions/index.html"
          target="_blank"
        >
          GitHub Actions
        </a>. The small multiples above
        <a href="https://github.com/njsmithfm/MTA_ADA" target="_blank">
          update automatically each Monday
        </a>
        to extract any new data from the NYC Open Data portal using Python, Datawrapper's
        API, and GitHub Actions.
      </address>
    </div>
  </div>
</SiteShell>
