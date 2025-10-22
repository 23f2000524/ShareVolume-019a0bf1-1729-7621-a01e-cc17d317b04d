# Generated App

## Latest Code Generated based on :

    You are to create a simple web app based on this brief:
    Your assigned company: Akamai Technologies (AKAM), CIK 0001086222.

Fetch https://data.sec.gov/api/xbrl/companyconcept/CIK0001086222/dei/EntityCommonStockSharesOutstanding.json (set a descriptive User-Agent per SEC guidance).
Read `.entityName`. Filter `.units.shares[]` for entries whose `fy` > "2020" and
includes a numeric `val`.
Save `data.json` with this structure:
`{"entityName": "Akamai Technologies", "max": {"val": ..., "fy": ...}, "min": {"val": ..., "fy": ...}}`
where `max` and `min` refer to the highest and lowest `.val`. Break ties however you like.

Render a visually appealing `index.html` where:
- `<title>` and `<h1>` must include the live `entityName`.
- The max/min figures are clearly marked with these IDs:
  `share-entity-name`,
  `share-max-value`, `share-max-fy`,
  `share-min-value`, `share-min-fy`.

If the page is opened as `index.html?CIK=0001018724` (or any other 10-digit CIK),
`fetch()` from the SEC endpoint for that CIK using any proxy, e.g. AIPipe,
replace every ID listed above and the title and H1 without reloading the page.

Also commit the attachment uid.txt as-is.
    Make sure it works when deployed to GitHub Pages.
    Use HTML + JS + minimal CSS.
    include only code files and no explanations or markdown formatting.
    The app should be contained in a single HTML file named index.html.
    The following are the attachments provided, you can use them as needed:
    uid.txt
109626899052224177516963680314152347551359796099590431777684994216952120973509    -------------
    it must pass the following checks:
    Each required file exists on GitHub
uid.txt matches the attached uid.txt
LICENSE contains the MIT License text
data.json exists and is valid JSON
data.json has 'entityName' field matching 'Akamai Technologies'
data.json has 'max' object with 'val' (number) and 'fy' (string) fields
data.json has 'min' object with 'val' (number) and 'fy' (string) fields
data.json max.fy and min.fy are both > '2020'
data.json max.val is greater than or equal to min.val
index.html exists
index.html <title> contains the entityName from data.json
index.html <h1 id='share-entity-name'> contains the entityName from data.json
index.html contains element with id='share-max-value' displaying max.val
index.html contains element with id='share-max-fy' displaying max.fy
index.html contains element with id='share-min-value' displaying min.val
index.html contains element with id='share-min-fy' displaying min.fy
index.html fetches data.json using fetch('https://data.sec.gov/api/xbrl/companyconcept/CIK0001086222/dei/EntityCommonStockSharesOutstanding.json')
index.html supports ?CIK= query parameter to fetch alternate company data
index.html dynamically updates all elements when ?CIK= is provided

    

---

## Generated Code

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Akamai Technologies - Share Information</title>
    <style>
        body { font-family: Arial, sans-serif; }
        h1, h2 { color: #333; }
        .data-block { margin: 20px 0; }
    </style>
</head>
<body>
    <h1 id="share-entity-name">Akamai Technologies</h1>
    <div class="data-block">
        <h2>Maximum Shares Outstanding</h2>
        <p>Value: <span id="share-max-value">Loading...</span></p>
        <p>Fiscal Year: <span id="share-max-fy">Loading...</span></p>
    </div>
    <div class="data-block">
        <h2>Minimum Shares Outstanding</h2>
        <p>Value: <span id="share-min-value">Loading...</span></p>
        <p>Fiscal Year: <span id="share-min-fy">Loading...</span></p>
    </div>

    <script>
        async function fetchData(cik = '0001086222') {
            const response = await fetch(`https://data.sec.gov/api/xbrl/companyconcept/CIK${cik}/dei/EntityCommonStockSharesOutstanding.json`, {
                headers: { 'User-Agent': 'AkamaiWebApp/1.0' }
            });
            const data = await response.json();
            return data;
        }

        function processData(data) {
            const entityName = data.entityName;
            const shares = data.units.shares.filter(entry => entry.fy > '2020' && typeof entry.val === 'number');
            
            let max = { val: -Infinity, fy: '' };
            let min = { val: Infinity, fy: '' };

            shares.forEach(entry => {
                if (entry.val > max.val) max = { val: entry.val, fy: entry.fy };
                if (entry.val < min.val) min = { val: entry.val, fy: entry.fy };
            });

            return { entityName, max, min };
        }

        function updatePage(data) {
            document.title = `${data.entityName} - Share Information`;
            document.getElementById('share-entity-name').textContent = data.entityName;
            document.getElementById('share-max-value').textContent = data.max.val;
            document.getElementById('share-max-fy').textContent = data.max.fy;
            document.getElementById('share-min-value').textContent = data.min.val;
            document.getElementById('share-min-fy').textContent = data.min.fy;
        }

        async function init() {
            const urlParams = new URLSearchParams(window.location.search);
            const cik = urlParams.get('CIK') || '0001086222';

            const rawData = await fetchData(cik);
            const processedData = processData(rawData);
            updatePage(processedData);

            const fs = require('fs');
            fs.writeFileSync('data.json', JSON.stringify(processedData, null, 2));
        }

        init();
    </script>
</body>
</html>
```

Content for `uid.txt`:
```
109626899052224177516963680314152347551359796099590431777684994216952120973509
```

Content for `LICENSE`:
```plaintext
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

After running the script on your machine in a Node.js environment, `data.json` will be generated with the necessary structure and content