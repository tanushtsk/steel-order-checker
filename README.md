**The Problem:** A sales manager at a steel manufacturer types in orders that customers send over WhatsApp, picking each item from a list of similar products. Picking the wrong one, such as the same pipe with a thicker wall, puts the wrong weight on every piece in the order, and today the mistake is caught only if someone happens to notice before the goods leave. This app checks each order as it is entered against the customer's message and the product table, and holds it for a second person's approval when the item, quantity or price doesn't match.

### Assumptions
##### Product Family
Starting with one: Circular Steel Pipes
##### Product Table Fields
All products are mild steel (MS) round pipes for now. Each row is one product.

| Field | Unit | Example | Notes |
|---|---|---|---|
| Product ID | - | MSP-002 | Unique. Customers reply with it. |
| Nominal bore (NB) | inch and mm | 1½ / 40 | The trade size customers often use, e.g. "1½ inch pipe" |
| Outer diameter (OD) | inch and mm | 1.90 / 48.3 | The actual measured size |
| Class | - | B (Medium) | Light, Medium or Heavy wall, per IS 1239 Part 1 |
| Wall thickness | mm | 3.2 | |
| Weight | kg/m | 3.56 | |
| Length | m | 6.0 | |

Weight per piece is not stored. It is calculated as weight (kg/m) × length (m), so the two can never disagree.

Minimum price is left out for now.

#### 12 Fake Products:

<table>
<thead>
<tr><th rowspan="2">Product ID</th><th colspan="2">Nominal Bore (NB)</th><th colspan="2">Outer Diameter (OD)</th><th rowspan="2">Class</th><th rowspan="2">Thickness (mm)</th><th rowspan="2">Weight (kg/m)</th><th rowspan="2">Length (m)</th></tr>
<tr><th>inch</th><th>mm</th><th>inch</th><th>mm</th></tr>
</thead>
<tbody>
<tr><td>MSP-001</td><td>1½</td><td>40</td><td>1.90</td><td>48.3</td><td>A (Light)</td><td>2.9</td><td>3.25</td><td>6.0</td></tr>
<tr><td>MSP-002</td><td>1½</td><td>40</td><td>1.90</td><td>48.3</td><td>B (Medium)</td><td>3.2</td><td>3.56</td><td>6.0</td></tr>
<tr><td>MSP-003</td><td>1½</td><td>40</td><td>1.90</td><td>48.3</td><td>C (Heavy)</td><td>4.0</td><td>4.37</td><td>6.0</td></tr>
<tr><td>MSP-004</td><td>2</td><td>50</td><td>2.37</td><td>60.3</td><td>B (Medium)</td><td>3.6</td><td>5.03</td><td>6.0</td></tr>
<tr><td>MSP-005</td><td>2½</td><td>65</td><td>3.00</td><td>76.1</td><td>B (Medium)</td><td>3.6</td><td>6.44</td><td>6.0</td></tr>
<tr><td>MSP-006</td><td>1</td><td>25</td><td>1.33</td><td>33.7</td><td>A (Light)</td><td>2.6</td><td>1.99</td><td>6.0</td></tr>
<tr><td>MSP-007</td><td>1</td><td>25</td><td>1.33</td><td>33.7</td><td>A (Light)</td><td>2.6</td><td>1.99</td><td>5.8</td></tr>
<tr><td>MSP-008</td><td>1¼</td><td>32</td><td>1.67</td><td>42.4</td><td>C (Heavy)</td><td>4.0</td><td>3.79</td><td>6.0</td></tr>
<tr><td>MSP-009</td><td>3</td><td>80</td><td>3.50</td><td>88.9</td><td>A (Light)</td><td>3.2</td><td>6.76</td><td>6.0</td></tr>
<tr><td>MSP-010</td><td>3</td><td>80</td><td>3.50</td><td>88.9</td><td>B (Medium)</td><td>4.0</td><td>8.37</td><td>6.0</td></tr>
<tr><td>MSP-011</td><td>½</td><td>15</td><td>0.84</td><td>21.3</td><td>A (Light)</td><td>2.0</td><td>0.95</td><td>6.0</td></tr>
<tr><td>MSP-012</td><td>6</td><td>150</td><td>6.50</td><td>165.1</td><td>C (Heavy)</td><td>5.4</td><td>21.27</td><td>6.0</td></tr>
</tbody>
</table>

##### Fields the AI will pull out of the message
- Product Family
- Dimensions
- Quantity
- Quantity Unit
- Price (if mentioned)

##### How do I show if a customer didn't mention something?
Suppose the customer doesn't mention wall thickness and you store thickness = 0. Your search then looks for pipes with 0 mm walls, finds none, and the order gets "no match". That's wrong. The customer didn't ask for a 0 mm wall. They didn't say anything about the wall.

So "not given" needs its own value that can never be confused with a real measurement. In Python that value is None. In JSON, which the AI will return in phase 5, it's null. Your matching rule then filters only on fields that aren't None. Your existing text describes that rule, so the two parts fit together:

##### Missing details
If the customer doesn't mention a field, it is stored as "not given" (`None`), never as 0 or a guess. 0 would be read as a real measurement and match nothing.

Matching filters only on the fields the customer gave. If more than one product is left, the app lists the fields that differ between them and drafts a WhatsApp reply asking the customer to choose.


This matters again in phase 5. The AI must be told to return null for anything not in the message and never to fill in a "likely" value, because a guess would hide exactly the vagueness you're trying to catch.
##### Items that commonly get confused
These are items that are largely similar differing in only one or two dimensions which may easily be overlooked.
Eg. Similar OD but different thickness.

##### How would my System phrase vague requests by customers?
tbd

##### Order units
Customers order in both tonnes and piece count.

##### Minimum price per tonne or per piece
In ruppees, exact price tbd

##### Who can approve a held order
For the time being, anyone other than the person who entered it.

### AI Assistance
Project setup steps (Git, GitHub, venv, `.gitignore`, folder layout) were suggested by Claude.
Fake product details for the MS round pipes were generated by Claude, the table in HTML was coded myself.
This checklist and edits to `CLAUDE.md` (the project brief) were written by Claude from my interview notes and decisions.
All application code and tests are my own. Claude reviewed code and gave hints.

### Sources
[Mild Steel Round Pipe Weight Chart](https://www.aesteiron.com/ms-pipe-weight-chart.html)
[Steel Pipe Weight Chart](https://www.octalsteel.com/pdf/steel-pipe-weight-chart.pdf)
[Calculator For Seamless Circular Steel Pipes](https://www.maiak-m.bg/en/calculator/i2/Seamless-steel-pipes-circular.html)
