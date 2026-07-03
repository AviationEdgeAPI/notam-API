# NOTAM-API

Aviation Edge [NOTAM API](https://aviation-edge.com/notam-api/) provides real-time and historical NOTAM data for both airports and FIRs. The API updates when new NOTAMs are released, making it useful for aviation platforms that need access to current airport NOTAMs, FIR NOTAMs, historical airport NOTAM data, and historical FIR NOTAM records through a simple REST API.

NOTAMs include notices related to airport operations, airspace restrictions, runway work, temporary procedures, obstacles, prohibited or restricted areas and other operational conditions that may affect aviation activity. The API is particularly useful for flight planning tools, airport monitoring dashboards, aviation data platforms, dispatch systems and applications that need machine-readable NOTAM data.

### Documentation

You may find input parameters, output examples with explanations for each item, filter list, FIR NOTAM request options, and more in the [documentation](https://aviation-edge.com/developers/#notams).

### Example Fields of Use

* Airport operations dashboards displaying current NOTAMs for a selected airport
* Flight planning, dispatch, and aviation monitoring tools using airport NOTAM data
* FIR NOTAM monitoring for Flight Information Region related restrictions and notices
* Historical NOTAM analysis based on airport, FIR, location, or validity period
* Aviation data platforms tracking newly released NOTAMs in real time
* Travel, mobility, or aviation applications that need structured NOTAM information
* Internal tools for reviewing airport restrictions, runway works, temporary prohibited areas, obstacles, or airspace activity

### Request

For NOTAMs related to a certain airport by IATA code.

**GET** `https://aviation-edge.com/v2/public/notams?key=[API_KEY]&iata=ORY`

For NOTAMs related to a certain airport by ICAO code.

**GET** `https://aviation-edge.com/v2/public/notams?key=[API_KEY]&icao=LFPO`

For FIR NOTAM data by location, use the FIR request format (use the "&location" parameter instead of airport IATA/ICAO codes).

**GET** `https://aviation-edge.com/v2/public/notams?key=[API_KEY]&location=ZNY&date_from=2026-06-06&date_to=2026-07-03`

### Filters

```
&iata=          Airport IATA code
&icao=          Airport ICAO code
&location=      Location code for FIR NOTAMs

&date_from=     Date filter for historical NOTAM data
&date_to=       Date filter for historical NOTAM data
```

### Useful Code Examples

1. Fetching airport NOTAM data with JavaScript using the Axios library

```
const axios = require("axios");

const API_ENDPOINT = "https://aviation-edge.com/v2/public/notams?key=api-key&iata=ORY";

async function fetchNotams() {
    try {
        const response = await axios.get(API_ENDPOINT);
        return response.data;
    } catch (error) {
        console.error("Error fetching NOTAM data:", error);
        return null;
    }
}

// Test fetching the data
fetchNotams().then(data => {
    if (data) {
        console.log("Received NOTAM Data:", data);
    }
});
```

2. Display selected NOTAM details

```
function displayNotamDetails(notam) {
    console.log("NOTAM Number:", notam.number);
    console.log("Location:", notam.location);
    console.log("Class:", notam.class);
    console.log("Valid From:", notam.startdateutc);
    console.log("Valid Until:", notam.enddateutc);
    console.log("Condition:", notam.condition);
}

// Test display function with the first NOTAM from fetched data
fetchNotams().then(data => {
    if (data && data.length > 0) {
        displayNotamDetails(data[0]);
    }
});
```

3. Filter currently active NOTAMs based on UTC validity dates

```
function filterActiveNotams(data) {
    const now = new Date();

    return data.filter(notam => {
        const startDate = new Date(notam.startdateutc);
        const endDate = new Date(notam.enddateutc);

        return startDate <= now && endDate >= now;
    });
}

// Test active NOTAM filter with the fetched data
fetchNotams().then(data => {
    if (data) {
        const activeNotams = filterActiveNotams(data);
        console.log("Active NOTAMs:", activeNotams);
    }
});
```

### Response

```
[
  {
    "location": "lfpo",
    "number": "a4247/26",
    "class": "international",
    "startdateutc": "2026-08-06t22:00:00",
    "enddateutc": "2027-06-10t22:00:00",
    "condition": "a4247/26 notamnq) lfff/qfatt/iv/bo /a /000/999/4843n00223e005a) lfpo b) 2608062200 c) 2706102200e) trigger notam - airac aip sup 147/26.restriction of use of ad lfpo due to repair work on runway 06/24.works phases will be activated by notam.this aip sup is avbl at www.sia.aviation-civile.gouv.fr"
  },
  {
    "location": "lfpo",
    "number": "a4023/26",
    "class": "international",
    "startdateutc": "2026-07-09t10:00:00",
    "enddateutc": "2026-07-14t15:00:00",
    "condition": "a4023/26 notamnq) lfff/qfatt/iv/bo /a /000/999/4843n00223e005a) lfpo b) 2607091000 c) 2607141500e) trigger notam - aip sup 142/26.creation of one temporary prohibited area (zit) and five temporary restricted areas (zrt) for aviation security and the flypast related to the july 14, 2026 ceremonies in paris, and one zrt for related parachuting activities.the activation or cancellation of the areas will be announced via notam with 72 hours notice for the zrt para, and 24 hours notice for all other areas.this aip sup is avbl at www.sia.aviation-civile.gouv.fr"
  },
  {
    "location": "lfpo",
    "number": "p2481/26",
    "class": "international",
    "startdateutc": "2026-07-08t05:00:00",
    "enddateutc": "2026-07-09t16:00:00",
    "condition": "p2481/26 notamnq) lfff/qobce/iv/m  /ae/000/005/4845n00223e001a) lfpo b) 2607080500 c) 2607091600d) 0500-1600e) telescopic mobile crane opr nearby &apos;paris-orly&apos; ad rdl000/1.73nm arppsn : 484508n 0022247eheight : 175ftelev : 455ftlighting : day."
  }
]
```

### Developer Notes

The NOTAM API can be used for both real-time NOTAM monitoring and historical NOTAM analysis. It supports airport NOTAM data as well as FIR NOTAM data, which makes it useful for applications that need to track notices affecting a specific airport, airspace, or Flight Information Region.

The `condition` field includes the original NOTAM message text. NOTAM text often contains aviation abbreviations, operational codes, coordinates, validity periods, affected areas, and official notice formatting. Fields such as `location`, `number`, `class`, `startdateutc`, and `enddateutc` make it easier to identify, display, filter, store, or analyze NOTAM records in an application.

Dates are returned in UTC format. Developers can use the start and end date fields to determine whether a NOTAM is currently active, upcoming, or expired.

For operational or regulatory decisions, users should always verify requirements with the relevant aviation authority or official source.

### Access & Support

[Contact us](https://aviation-edge.com/contact/) via email for any questions, support requests, custom requirements, or sample data requests.

[Get your API key](https://aviation-edge.com/premium-api/) in a minute and start testing the data right away. The API is provided through API subscriptions. All plans grant access to the NOTAM API and other APIs with a difference of the monthly API call limit. Choose the best plan for you and upgrade, downgrade or cancel your plan anytime without commitments.

### License

The use of the API is subject to Aviation Edge [Terms and Conditions](https://aviation-edge.com/api-terms-of-service/).
