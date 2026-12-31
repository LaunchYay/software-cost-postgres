# software_cost

What online software costs a team, as a table inside PostgreSQL. Each price comes with the page of the maker that shows it and the day it was seen there.

```sql
CREATE EXTENSION software_cost;

-- What does one tool cost ten people?
SELECT plan, cost_a_month, currency, source_page, source_seen_on
FROM software_cost('Calendly', 10);

-- Which tools have a free plan that covers 25 people?
SELECT tool, plan FROM software_prices WHERE people = 25 AND answer = 'free';

-- And a whole list
SELECT * FROM software_total(ARRAY['Calendly', 'Clockify', 'Zapier'], 50);
```

Do you keep a list of your subscriptions? Put it beside what the makers ask:

```sql
SELECT s.name, s.we_pay, c.cost_a_month, c.plan, c.source_page
FROM subscriptions AS s
LEFT JOIN LATERAL software_cost(s.name, s.seats) AS c ON true;
```

The data is one dated file: 184 tools for teams of 1, 5, 10, 25 and 50 people, prices read between 24 and 29 December 2026. Nothing goes online, so a query gives the same answer next year. The prices of today are at [skiptherest.com/guides/free-plans](https://skiptherest.com/guides/free-plans).

## Install

It is plain SQL, for PostgreSQL 12 or newer.

```sh
make install
make installcheck   # needs a running server
```

Without `make`: `pgxn install software_cost`, or copy `software_cost.control` and `sql/software_cost--0.1.0.sql` to the `extension` folder that `pg_config --sharedir` names. The extension can live in any schema that `search_path` names.

## What is in it

**`software_prices`**, a table with `tool`, `people`, `answer`, `cost_a_month`, `currency`, `plan`, `source_page`, `source_seen_on` and `maker_site`. `answer` is one of these:

- `sum`: the cheapest plan that covers that many people, paid by the month. For a few tools only a price for a year at once was found, and then it is a twelfth of that
- `at most`: the sum is right, but a cheaper plan of the same maker may do as well
- `free`: a plan that costs nothing covers that many people. A trial doesn't count
- `by use`, `on request`, `not known`, `not sold`: there is no sum, and `cost_a_month` is null

**`software_cost(tool, people)`** gives the row of one tool. Capitals don't matter. A size between those in the data gets the row of the next size up, and its `people` says which one that is. No row comes back for a tool that isn't in the data, or for more than 50 people.

**`software_total(tools, people)`** adds up a list, with one row for each currency, because dollars and euros are never converted. `without_a_sum` names the tools without a price and those that aren't in the data. Free ones add nothing and aren't named there.

A sum covers people only: no extra use, add-ons, taxes or discounts. [How the prices are read and checked](https://skiptherest.com/how-we-check).

## License

Copyright (c) 2026, Skip The Rest. The code is under the [PostgreSQL License](LICENSE). The data, `data/team-costs-2026-12.csv` and the same rows in the SQL file, is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): name Skip The Rest when you use it. An AI agent helped to write this extension.
