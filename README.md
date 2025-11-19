<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>2026 Luxury, Yachting, Motorsport & Fashion Events</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
        sans-serif;
      color-scheme: dark light;
    }

    body {
      margin: 0;
      padding: 1.5rem;
      background: #05060a;
      color: #f5f5f7;
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .card {
      background: radial-gradient(circle at top, #1b1f3b 0, #05060a 60%);
      border-radius: 1.4rem;
      padding: 1.5rem;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.6);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    h1 {
      font-size: 1.8rem;
      margin: 0 0 0.35rem 0;
    }

    h2 {
      font-size: 1.2rem;
      margin: 1.5rem 0 0.5rem;
    }

    p {
      margin: 0.25rem 0;
      color: #d2d2dc;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 0.25rem;
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      padding: 0.25rem 0.6rem;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: rgba(255, 255, 255, 0.05);
      color: #f5f5f7;
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem 1rem;
      align-items: center;
      margin-top: 0.5rem;
    }

    .filters-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem 0.75rem;
      align-items: center;
    }

    label {
      font-size: 0.85rem;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      cursor: pointer;
      color: #e2e2ec;
    }

    input[type="checkbox"] {
      width: 0.9rem;
      height: 0.9rem;
      accent-color: #f9c74f;
    }

    select,
    input[type="text"] {
      background: rgba(8, 10, 24, 0.9);
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      padding: 0.4rem 0.85rem;
      color: #f5f5f7;
      font-size: 0.85rem;
      outline: none;
      min-width: 150px;
    }

    input[type="text"] {
      min-width: 210px;
    }

    select:focus,
    input[type="text"]:focus {
      border-color: #f9c74f;
      box-shadow: 0 0 0 1px rgba(249, 199, 79, 0.35);
    }

    button {
      background: linear-gradient(135deg, #f9c74f, #ff6b6b);
      border-radius: 999px;
      border: none;
      padding: 0.45rem 0.95rem;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
      color: #1b1f3b;
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      box-shadow: 0 12px 24px rgba(0, 0, 0, 0.4);
    }

    button span.icon {
      font-size: 0.9rem;
    }

    button:hover {
      filter: brightness(1.05);
      transform: translateY(-0.5px);
    }

    #summary {
      font-size: 0.85rem;
      color: #c3c3d0;
      margin-top: 0.25rem;
    }

    .month-section {
      margin-top: 1.5rem;
    }

    .month-title {
      font-size: 1rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: #f5f5f7;
      margin-bottom: 0.55rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .month-title::before {
      content: "";
      width: 26px;
      height: 2px;
      border-radius: 999px;
      background: linear-gradient(90deg, #f9c74f, transparent);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.85rem;
      background: rgba(8, 10, 24, 0.7);
      border-radius: 1rem;
      overflow: hidden;
    }

    th,
    td {
      padding: 0.55rem 0.75rem;
      text-align: left;
      vertical-align: top;
    }

    th {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      background: rgba(255, 255, 255, 0.06);
      color: #d3d3dd;
    }

    tr:nth-child(even) td {
      background: rgba(255, 255, 255, 0.02);
    }

    tr:nth-child(odd) td {
      background: transparent;
    }

    .event-name {
      font-weight: 600;
      color: #f5f5f7;
    }

    .event-cats {
      display: flex;
      flex-wrap: wrap;
      gap: 0.3rem;
      margin-top: 0.25rem;
    }

    .event-cat-pill {
      font-size: 0.7rem;
      padding: 0.1rem 0.45rem;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.2);
      text-transform: uppercase;
      letter-spacing: 0.08em;
    }

    .event-notes {
      font-size: 0.78rem;
      color: #b6b6c5;
    }

    .link {
      color: #f9c74f;
      text-decoration: none;
      font-size: 0.78rem;
    }

    .link:hover {
      text-decoration: underline;
    }

    #no-results {
      margin-top: 1.2rem;
      font-size: 0.9rem;
      color: #c3c3d0;
    }

    @media (max-width: 768px) {
      body {
        padding: 1rem;
      }
      table {
        font-size: 0.78rem;
      }
      th,
      td {
        padding: 0.45rem 0.55rem;
      }
      .filters {
        flex-direction: column;
        align-items: flex-start;
      }
      input[type="text"],
      select {
        width: 100%;
      }
    }
  </style>
</head>
<body>
  <section class="card">
    <div style="display:flex;justify-content:space-between;gap:1rem;align-items:flex-start;flex-wrap:wrap;">
      <div>
        <h1>2026 Global Events Calendar</h1>
        <p>
          Curated <span class="badge">Luxury · Yachting · Motorsport · Fashion</span>
        </p>
        <p style="font-size:0.8rem;margin-top:0.3rem;">
          Filter by category, month or keyword — and extend the dataset by editing
          the <code>events</code> array in the source.
        </p>
      </div>
    </div>

    <div class="filters" style="margin-top:1rem;">
      <div class="filters-group">
        <span style="font-size:0.8rem;text-transform:uppercase;letter-spacing:0.08em;color:#9fa0b8;">
          Categories
        </span>
        <label>
          <input type="checkbox" data-category-filter value="yachting" checked />
          Yachting
        </label>
        <label>
          <input type="checkbox" data-category-filter value="motorsport" checked />
          Motorsport
        </label>
        <label>
          <input type="checkbox" data-category-filter value="fashion" checked />
          Fashion
        </label>
        <label>
          <input type="checkbox" data-category-filter value="luxury" checked />
          Luxury
        </label>
      </div>

      <div class="filters-group">
        <select id="monthFilter">
          <option value="">All months</option>
          <option value="01">January</option>
          <option value="02">February</option>
          <option value="03">March</option>
          <option value="04">April</option>
          <option value="05">May</option>
          <option value="06">June</option>
          <option value="07">July</option>
          <option value="08">August</option>
          <option value="09">September</option>
          <option value="10">October</option>
          <option value="11">November</option>
          <option value="12">December</option>
        </select>
      </div>

      <div class="filters-group" style="flex:1;min-width:180px;">
        <input
          type="text"
          id="searchInput"
          placeholder="Search by event, city, country…"
        />
      </div>

      <div class="filters-group">
        <button type="button" id="resetBtn">
          <span class="icon">↺</span>
          Reset filters
        </button>
      </div>
    </div>

    <div id="summary"></div>
  </section>

  <section class="card" id="resultsCard">
    <div id="eventsContainer"></div>
    <div id="no-results" style="display:none;">
      No events match your filters. Try selecting more categories or clearing the
      search.
    </div>
  </section>

  <script>
    // --- DATA: curated 2026 events (extend as needed) ---

    const events = [
      // ---------------- YACHTING / BOAT SHOWS ----------------
      {
        name: "Boot Düsseldorf 2026",
        startDate: "2026-01-17",
        endDate: "2026-01-25",
        location: "Düsseldorf, Germany",
        categories: ["yachting"],
        source: "YachtBuyer – European Boat Shows 2026",
        url: "https://www.yachtbuyer.com/en/boat-shows/europe/2026",
        notes: "Europe’s largest indoor boat show."
      },
      {
        name: "Palma International Boat Show 2026",
        startDate: "2026-04-29",
        endDate: "2026-05-02",
        location: "Palma de Mallorca, Spain",
        categories: ["yachting"],
        source: "YachtBuyer – European Boat Shows 2026",
        url: "https://www.yachtbuyer.com/en/boat-shows/europe/2026",
        notes: "Mediterranean season opener with strong sailing and refit focus."
      },
      {
        name: "South Coast & Green Tech Boat Show 2026",
        startDate: "2026-05-08",
        endDate: "2026-05-10",
        location: "Ocean Village Marina, Southampton, UK",
        categories: ["yachting"],
        source: "YachtBuyer – European Boat Shows 2026",
        url: "https://www.yachtbuyer.com/en/boat-shows/europe/2026",
        notes: "Sustainability and tech-focused regional show."
      },
      {
        name: "British Motor Yacht Show 2026",
        startDate: "2026-05-14",
        endDate: "2026-05-17",
        location: "Swanwick Marina, Southampton, UK",
        categories: ["yachting"],
        source: "YachtBuyer – European Boat Shows 2026",
        url: "https://www.yachtbuyer.com/en/boat-shows/europe/2026",
        notes: "Premium motor yacht showcase by leading British builders."
      },
      {
        name: "Venice Boat Show 2026",
        startDate: "2026-05-27",
        endDate: "2026-05-31",
        location: "Arsenale, Venice, Italy",
        categories: ["yachting", "luxury"],
        source: "YachtBuyer – European Boat Shows 2026",
        url: "https://www.yachtbuyer.com/en/boat-shows/europe/2026",
        notes: "Design-forward show in a unique historical setting."
      },
      {
        name: "Palm Beach International Boat Show 2026",
        startDate: "2026-03-25",
        endDate: "2026-03-29",
        location: "Palm Beach, Florida, USA",
        categories: ["yachting", "luxury"],
        source: "MICE & Tourism Around the World – March 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "Major US in-water yacht show with strong superyacht presence."
      },
      {
        name: "Cannes Yachting Festival 2026",
        startDate: "2026-09-08",
        endDate: "2026-09-13",
        location: "Cannes, France",
        categories: ["yachting", "luxury"],
        source: "YachtBuyer – European Boat Shows 2026",
        url: "https://www.yachtbuyer.com/en/boat-shows/europe/2026",
        notes: "Europe’s largest in-water yacht show."
      },
      {
        name: "Monaco Yacht Show 2026",
        startDate: "2026-09-23",
        endDate: "2026-09-26",
        location: "Port Hercule, Monaco",
        categories: ["yachting", "luxury"],
        source: "YachtBuyer – European Boat Shows 2026",
        url: "https://www.yachtbuyer.com/en/boat-shows/europe/2026",
        notes: "Flagship superyacht event with global UHNW attendance."
      },

      // ---------------- MOTORSPORT (sample of F1 2026) ----------------
      {
        name: "F1 – Australian Grand Prix 2026",
        startDate: "2026-03-06",
        endDate: "2026-03-08",
        location: "Melbourne, Australia",
        categories: ["motorsport", "luxury"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Season opener for the 2026 F1 World Championship."
      },
      {
        name: "F1 – Chinese Grand Prix 2026",
        startDate: "2026-03-13",
        endDate: "2026-03-15",
        location: "Shanghai, China",
        categories: ["motorsport"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Round 2 of the 2026 F1 season."
      },
      {
        name: "F1 – Japanese Grand Prix 2026",
        startDate: "2026-03-27",
        endDate: "2026-03-29",
        location: "Suzuka, Japan",
        categories: ["motorsport"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Iconic Suzuka circuit under the new 2026 regs."
      },
      {
        name: "F1 – Miami Grand Prix 2026",
        startDate: "2026-05-01",
        endDate: "2026-05-03",
        location: "Miami, Florida, USA",
        categories: ["motorsport", "luxury"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Lifestyle-heavy US race with strong brand activations."
      },
      {
        name: "F1 – Monaco Grand Prix 2026",
        startDate: "2026-06-05",
        endDate: "2026-06-07",
        location: "Monte Carlo, Monaco",
        categories: ["motorsport", "luxury"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Signature street race and a key luxury brand weekend."
      },
      {
        name: "F1 – British Grand Prix 2026",
        startDate: "2026-07-03",
        endDate: "2026-07-05",
        location: "Silverstone, UK",
        categories: ["motorsport"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Historic Silverstone weekend."
      },
      {
        name: "F1 – Las Vegas Grand Prix 2026",
        startDate: "2026-11-19",
        endDate: "2026-11-21",
        location: "Las Vegas, USA",
        categories: ["motorsport", "luxury"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Night race on the Las Vegas Strip, high experiential focus."
      },
      {
        name: "F1 – Abu Dhabi Grand Prix 2026",
        startDate: "2026-12-04",
        endDate: "2026-12-06",
        location: "Abu Dhabi, UAE",
        categories: ["motorsport", "luxury"],
        source: "Formula 1 – 2026 calendar",
        url: "https://www.formula1.com/en/racing/2026",
        notes: "Season finale at Yas Marina Circuit."
      },

      // ---------------- FASHION WEEKS ----------------
      {
        name: "Pitti Immagine Uomo 2026",
        startDate: "2026-01-13",
        endDate: "2026-01-16",
        location: "Florence, Italy",
        categories: ["fashion", "luxury"],
        source: "International Fashion Week Calendar – Fashion Council Germany",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "Key menswear trade fair."
      },
      {
        name: "Milan Men’s Fashion Week FW 26/27",
        startDate: "2026-01-16",
        endDate: "2026-01-20",
        location: "Milan, Italy",
        categories: ["fashion", "luxury"],
        source: "Modemonline – Fashion Weeks FW 26-27",
        url: "https://www.modemonline.com/fashion/fashion-weeks/fall-winter-2026",
        notes: "Menswear runway week."
      },
      {
        name: "Paris Men’s Fashion Week FW 26/27",
        startDate: "2026-01-20",
        endDate: "2026-01-25",
        location: "Paris, France",
        categories: ["fashion", "luxury"],
        source: "Fashion Council Germany & Modemonline",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "Men’s collections from major French and global houses."
      },
      {
        name: "Paris Haute Couture (Jan 2026)",
        startDate: "2026-01-26",
        endDate: "2026-01-29",
        location: "Paris, France",
        categories: ["fashion", "luxury"],
        source: "Fashion Council Germany & Modemonline",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "Couture and haute couture shows."
      },
      {
        name: "Copenhagen Fashion Week FW 26/27",
        startDate: "2026-01-27",
        endDate: "2026-01-30",
        location: "Copenhagen, Denmark",
        categories: ["fashion"],
        source: "Modemonline – Fashion Weeks FW 26-27",
        url: "https://www.modemonline.com/fashion/fashion-weeks/fall-winter-2026",
        notes: "Scandinavian fashion and sustainability-led brands."
      },
      {
        name: "Berlin Fashion Week FW 26/27",
        startDate: "2026-01-30",
        endDate: "2026-02-02",
        location: "Berlin, Germany",
        categories: ["fashion"],
        source: "Fashion Council Germany & Modemonline",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "German and international designers."
      },
      {
        name: "New York Fashion Week FW 26/27",
        startDate: "2026-02-11",
        endDate: "2026-02-16",
        location: "New York, USA",
        categories: ["fashion", "luxury"],
        source: "Fashion Council Germany & Modemonline",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "Key US ready-to-wear week."
      },
      {
        name: "London Fashion Week FW 26/27",
        startDate: "2026-02-19",
        endDate: "2026-02-23",
        location: "London, UK",
        categories: ["fashion", "luxury"],
        source: "Fashion Council Germany & Modemonline",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "UK fashion week with strong emerging talent."
      },
      {
        name: "Milan Women’s Fashion Week FW 26/27",
        startDate: "2026-02-24",
        endDate: "2026-03-02",
        location: "Milan, Italy",
        categories: ["fashion", "luxury"],
        source: "Modemonline – Fashion Weeks FW 26-27",
        url: "https://www.modemonline.com/fashion/fashion-weeks/fall-winter-2026",
        notes: "Women’s ready-to-wear collections."
      },
      {
        name: "Paris Women’s Fashion Week FW 26/27",
        startDate: "2026-03-02",
        endDate: "2026-03-10",
        location: "Paris, France",
        categories: ["fashion", "luxury"],
        source: "Fashion Council Germany & Modemonline",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "Flagship women’s fashion week."
      },
      {
        name: "Rakuten Tokyo Fashion Week",
        startDate: "2026-03-16",
        endDate: "2026-03-21",
        location: "Tokyo, Japan",
        categories: ["fashion"],
        source: "Modemonline – Fashion Weeks FW 26-27",
        url: "https://www.modemonline.com/fashion/fashion-weeks/fall-winter-2026",
        notes: "Japanese and Asian designers."
      },
      {
        name: "Vogue World Milan 2026",
        startDate: "2026-09-22",
        endDate: "2026-09-22",
        location: "Milan, Italy",
        categories: ["fashion", "luxury"],
        source: "Vogue – Vogue World Milan 2026 announcement",
        url: "https://www.vogue.com/article/vogue-world-milan-2026-announcement",
        notes: "One-night live show at the start of Milan Fashion Week."
      },
      {
        name: "Milan Fashion Week SS 2026",
        startDate: "2026-09-23",
        endDate: "2026-09-29",
        location: "Milan, Italy",
        categories: ["fashion", "luxury"],
        source: "Vogue Business – Milan Fashion Week SS 2026 schedule",
        url: "https://www.voguebusiness.com",
        notes: "Spring/Summer 2026 women’s collections."
      },
      {
        name: "London Fashion Week SS 2027",
        startDate: "2026-09-17",
        endDate: "2026-09-21",
        location: "London, UK",
        categories: ["fashion", "luxury"],
        source: "Fashion Council Germany – International Fashion Week Calendar",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "Spring/Summer 2027 collections shown in Sept 2026."
      },
      {
        name: "Paris Fashion Week SS 2027",
        startDate: "2026-09-28",
        endDate: "2026-10-06",
        location: "Paris, France",
        categories: ["fashion", "luxury"],
        source: "Fashion Council Germany – International Fashion Week Calendar",
        url: "https://www.fashion-council-germany.org/international-fashion-week-calendar",
        notes: "Spring/Summer 2027 women’s shows."
      },

      // ---------------- LUXURY TRAVEL / TRADE EVENTS ----------------
      {
        name: "Private Luxury Dubai 2026",
        startDate: "2026-03-29",
        endDate: "2026-04-02",
        location: "Dubai, UAE",
        categories: ["luxury"],
        source: "MICE & Tourism Around the World – March 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "High-end private luxury travel event."
      },
      {
        name: "ILTM Latin America 2026",
        startDate: "2026-05-04",
        endDate: "2026-05-07",
        location: "São Paulo, Brazil",
        categories: ["luxury"],
        source: "MICE & Tourism Around the World – May 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "International Luxury Travel Market for Latin America."
      },
      {
        name: "We Are Africa 2026",
        startDate: "2026-05-04",
        endDate: "2026-05-08",
        location: "Cape Town, South Africa",
        categories: ["luxury"],
        source: "MICE & Tourism Around the World – May 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "High-end African travel and experience trade event."
      },
      {
        name: "MEET the BIDDER Luxury & MICE – Summer Edition 2026",
        startDate: "2026-06-17",
        endDate: "2026-06-17",
        location: "Warsaw, Poland",
        categories: ["luxury"],
        source: "MICE & Tourism Around the World – June 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "Luxury & MICE-focused buyer–supplier marketplace."
      },
      {
        name: "PCMA – Convening EMEA 2026",
        startDate: "2026-09-13",
        endDate: "2026-09-15",
        location: "Lisbon, Portugal",
        categories: ["luxury"],
        source: "MICE & Tourism Around the World – September 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "EMEA meetings & events industry conference with premium travel focus."
      },
      {
        name: "ALTS UK & EU (Access Luxury Travel Show) 2026",
        startDate: "2026-09-28",
        endDate: "2026-09-30",
        location: "Lisbon, Portugal",
        categories: ["luxury"],
        source: "MICE & Tourism Around the World – September 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "Luxury travel show for UK & EU markets."
      },
      {
        name: "TFest Chapter VII – Private Luxury Events 2026",
        startDate: "2026-10-25",
        endDate: "2026-10-28",
        location: "Fairmont Mayakoba, Mexico",
        categories: ["luxury"],
        source: "MICE & Tourism Around the World – October 2026 calendar",
        url: "https://www.miceandtourismaroundtheworld.com/calendar-of-events",
        notes: "Invite-only global luxury travel festival."
      }
    ];

    // --- LOGIC ---

    const monthNames = [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June",
      "July",
      "August",
      "September",
      "October",
      "November",
      "December"
    ];

    function parseDate(dateStr) {
      return new Date(dateStr + "T00:00:00");
    }

    function formatDateRange(startStr, endStr) {
      if (!startStr) return "";
      const start = parseDate(startStr);
      const end = endStr ? parseDate(endStr) : start;

      const sameDay = start.getTime() === end.getTime();

      const startDay = String(start.getDate()).padStart(2, "0");
      const startMonth = monthNames[start.getMonth()].slice(0, 3);
      const endDay = String(end.getDate()).padStart(2, "0");
      const endMonth = monthNames[end.getMonth()].slice(0, 3);

      if (sameDay) {
        return `${startDay} ${startMonth} 2026`;
      }

      if (start.getMonth() === end.getMonth()) {
        return `${startDay}–${endDay} ${startMonth} 2026`;
      }

      return `${startDay} ${startMonth} – ${endDay} ${endMonth} 2026`;
    }

    function getMonthKey(dateStr) {
      if (!dateStr) return "unknown";
      return dateStr.slice(0, 7); // "YYYY-MM"
    }

    function getMonthLabel(monthKey) {
      if (monthKey === "unknown") return "No date";
      const [year, month] = monthKey.split("-");
      const idx = parseInt(month, 10) - 1;
      return `${monthNames[idx]} ${year}`;
    }

    function getActiveCategories() {
      const boxes = Array.from(
        document.querySelectorAll("[data-category-filter]")
      );
      return boxes.filter((b) => b.checked).map((b) => b.value);
    }

    function filterEvents() {
      const activeCats = getActiveCategories();
      const monthFilter = document.getElementById("monthFilter").value;
      const query = document
        .getElementById("searchInput")
        .value.trim()
        .toLowerCase();

      return events.filter((evt) => {
        // Category filter
        if (
          activeCats.length &&
          !evt.categories.some((c) => activeCats.includes(c))
        ) {
          return false;
        }

        // Month filter (by startDate)
        if (monthFilter) {
          if (!evt.startDate || evt.startDate.slice(5, 7) !== monthFilter) {
            return false;
          }
        }

        // Search filter
        if (query) {
          const haystack = `${evt.name} ${evt.location || ""} ${
            evt.notes || ""
          }`
            .toLowerCase()
            .trim();
          if (!haystack.includes(query)) {
            return false;
          }
        }

        return true;
      });
    }

    function renderSummary(filtered) {
      const summaryEl = document.getElementById("summary");
      const total = events.length;
      const count = filtered.length;
      const activeCats = getActiveCategories();

      const catLabel =
        activeCats.length === 0 || activeCats.length === 4
          ? "all categories"
          : activeCats.join(", ");

      const monthFilter = document.getElementById("monthFilter").value;
      const monthLabel = monthFilter
        ? monthNames[parseInt(monthFilter, 10) - 1]
        : "all months";

      summaryEl.textContent = `${count} of ${total} events shown · Filters: ${catLabel} · ${monthLabel}`;
    }

    function renderEvents() {
      const filtered = filterEvents();
      const container = document.getElementById("eventsContainer");
      const noResults = document.getElementById("no-results");

      // Sort by start date
      const sorted = [...filtered].sort((a, b) => {
        if (!a.startDate) return 1;
        if (!b.startDate) return -1;
        return a.startDate.localeCompare(b.startDate);
      });

      renderSummary(sorted);

      if (!sorted.length) {
        container.innerHTML = "";
        noResults.style.display = "block";
        return;
      }

      noResults.style.display = "none";

      // Group by month
      const groups = {};
      for (const evt of sorted) {
        const key = getMonthKey(evt.startDate);
        if (!groups[key]) groups[key] = [];
        groups[key].push(evt);
      }

      const monthKeys = Object.keys(groups).sort();

      let html = "";

      for (const key of monthKeys) {
        const eventsInMonth = groups[key];
        html += `<div class="month-section">`;
        html += `<div class="month-title">${getMonthLabel(key)}</div>`;
        html += `<table><thead><tr>
          <th style="width:18%;">Dates</th>
          <th style="width:30%;">Event</th>
          <th style="width:25%;">Location</th>
          <th style="width:18%;">Categories</th>
          <th style="width:9%;">Info</th>
        </tr></thead><tbody>`;

        for (const evt of eventsInMonth) {
          const dateRange = formatDateRange(evt.startDate, evt.endDate);
          const cats = evt.categories || [];
          html += `<tr>
            <td>${dateRange || ""}</td>
            <td>
              <div class="event-name">${evt.name}</div>
              ${
                evt.notes
                  ? `<div class="event-notes">${evt.notes}</div>`
                  : ""
              }
            </td>
            <td>${evt.location || ""}</td>
            <td>
              <div class="event-cats">
                ${cats
                  .map(
                    (c) =>
                      `<span class="event-cat-pill">${c.toUpperCase()}</span>`
                  )
                  .join("")}
              </div>
            </td>
            <td>
              ${
                evt.url
                  ? `<a class="link" href="${evt.url}" target="_blank" rel="noopener noreferrer">Link</a>`
                  : ""
              }
            </td>
          </tr>`;
        }

        html += `</tbody></table></div>`;
      }

      container.innerHTML = html;
    }

    function resetFilters() {
      document
        .querySelectorAll("[data-category-filter]")
        .forEach((box) => (box.checked = true));
      document.getElementById("monthFilter").value = "";
      document.getElementById("searchInput").value = "";
      renderEvents();
    }

    // --- EVENT LISTENERS ---

    document
      .querySelectorAll("[data-category-filter]")
      .forEach((box) => box.addEventListener("change", renderEvents));

    document
      .getElementById("monthFilter")
      .addEventListener("change", renderEvents);

    document
      .getElementById("searchInput")
      .addEventListener("input", renderEvents);

    document
      .getElementById("resetBtn")
      .addEventListener("click", resetFilters);

    // Initial render
    renderEvents();
  </script>
</body>
</html>
