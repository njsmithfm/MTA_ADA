<script>
  import { onMount } from "svelte";
  import SiteShell from "#lib/components/SiteShell.svelte";
  const title = "MTA Accessibility";
  onMount(() => {
    const script = document.createElement("script");
    script.src = "https://datawrapper.dwcdn.net/9oGDF/embed.js";
    script.defer = true;
    script.charset = "utf-8";
    script.dataset.target = "#datawrapper-vis-9oGDF";
    document.head.appendChild(script);
  });
</script>

<svelte:head>
  <title>{title} | NJ Smith</title>
</svelte:head>
<SiteShell {title}>
  <div class="mta">
    <div style="display: inline-flex; justify-content: space-between">
      <h1>Assessing MTA Accessibility</h1>
    </div>
    <div
      style="font-size: 0.875rem; font-style: italic"
      class="about-text-list-items"
    >
      <strong>Technologies:</strong> Python, Datawrapper, YAML, GitHub Actions
    </div>
    <div class="text" style="margin-left: 1.2rem">
      <address style="margin: 0 0.25rem; font-size: 0.775rem">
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
        </a>. The small multiples below
        <a href="https://github.com/njsmithfm/MTA_ADA" target="_blank">
          update automatically each Monday
        </a>
        to extract any new data from the NYC Open Data portal using Python, Datawrapper's
        API, and GitHub Actions.
      </address>
    </div>

    <p style="margin-top: 1rem">
      <strong style="font-weight: 600">My dad's in a wheelchair.</strong>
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
        frameborder="0"
        style="border: none"
        width="800"
        height="504"
        data-external="1"
      ></iframe>
    </div>

    <p>
      However, there is split opinion on these figures. Proportionally, all
      boroughs do perform consistently above 90% in the above graph, with an
      upward trend since around 2020.<sup>
        <a href="#fn-1" style="text-decoration: none">1</a>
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

    <div class="layout" style="margin: 0">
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
        <h2
          style="
                  margin-top: 0;
                  padding-top: 0;
                  font-size: 1.5rem;
                  font-weight: 600;
                "
        >
          12-Month Operability Trends
        </h2>

        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: Manhattan"
            src="https://datawrapper.dwcdn.net/IJXO5/"
            loading="lazy"
          ></iframe>
        </div>
        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: Brooklyn"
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
            title="12-Month ADA Operability Trend: The Bronx"
            src="https://datawrapper.dwcdn.net/gcDaE/"
            loading="lazy"
          ></iframe>
        </div>
        <div class="chart">
          <iframe
            title="12-Month ADA Operability Trend: Staten Island"
            src="https://datawrapper.dwcdn.net/aveGu/"
            loading="lazy"
          ></iframe>
        </div>
      </div>
    </div>

    <p>
      The sparklines next to the map above show the trends in each borough of
      how often on average (calculated by minutes of operability in a
      24-hour-day) the ADA-equipped stations in that borough are functioning,
      expressed as a percentage. Recent lawsuits against the MTA
      <a
        href="https://www.nycourts.gov/REPORTER/3dseries/2020/2020_03203.htm"
        target="_blank"
      >
        allege that
      </a>
      "over 80% of New York City's subway stations (360 out of 427) are not equipped
      with any vertical accessibility, other than stairs."<sup>
        <a href="#fn-2" style="text-decoration: none">2</a>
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
          frameborder="0"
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
          frameborder="0"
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

      <sup id="fn-2"><strong>2.</strong> Circa 2020.</sup>
    </div>
  </div>
</SiteShell>

<style>
  .mta {
    font-size: 1rem; /* slightly smaller base font */
    line-height: 1.5;
    padding: 0 0 6rem; /* keep full-width navigation and clear the footer */
    margin-top: 5.5rem;
  }
  p,
  a,
  address,
  sup p {
    margin-left: 0;
    margin-right: 0;
  }
  iframe {
    margin: 0;
    display: block;
    border: none;
    box-sizing: border-box;
  }
  a {
    color: inherit;
    text-decoration: underline;
  }
  .layout {
    display: flex;
    gap: 20px;
    margin: 0 auto;
  }
  .top-chart {
    border: black solid 1px;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    padding: 12px;
    height: auto;
    margin: 1.5rem 0;
  }
  #hero-chart {
    width: 100%;
  }
  .small-multiples {
    flex: 0 0 40%;
    display: flex;
    flex-direction: column;
    gap: 15px;

    margin: 1.5rem 0;
  }
  .chart {
    border: black solid 1px;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    overflow: hidden !important;
    padding: 12px;
    height: auto;
  }
  .small-multiples iframe {
    max-height: 120px;
    overflow: hidden;
  }
  p {
    margin-top: 1rem;
    font-size: 1.15rem;
    line-height: 1.65rem;
  }
  .side-by-side {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
    justify-content: center;
  }
  .side-by-side .top-chart {
    height: 450px;
  }
  .side-by-side .top-chart iframe {
    height: 100%;
  }
  .footnotes {
    font-size: 0.65rem;
    opacity: 0.8;
    line-height: 0;
  }
  @media screen and (max-width: 768px) {
    p,
    address,
    .layout,
    .side-by-side {
      flex-direction: column;
      gap: 1rem;
    }
    .top-chart,
    .chart {
      width: 100%;
      height: auto;
      padding: 0.8rem;
    }
    .top-chart iframe,
    .chart iframe {
      width: 100% !important;
      max-height: 500px;
    }
    #hero-chart {
      padding: 0;
    }
    #hero-chart iframe {
      height: 300px;
    }
    .small-multiples {
      flex: 1 1 auto;
      max-width: 100%;
    }
    .small-multiples h2 {
      font-size: 1.3rem;
      margin-bottom: 0.5rem;
    }
    sup {
      font-size: 0.55rem;
      opacity: 80%;
      line-height: 0rem;
    }
  }
</style>
