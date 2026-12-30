# CampusFix

A simple website to report college problems (electricity, water, internet and more) and track whether they are fixed. Complaint data is analysed in Databricks.

**Live demo:** https://atharvabhakare2-hub.github.io/CampusFix/

## Problem

College problems are often reported by word of mouth and then forgotten. CampusFix keeps a list with a clear status, and the analysis shows which type of problem happens most.

## Features

- Report a problem with type, location and description
- Mark a problem as resolved or reopen it
- See pending and resolved counts
- Download all complaints as a CSV file

## Technology

- HTML, CSS and JavaScript
- Browser localStorage for saving complaints
- Databricks Free Edition for data analysis
- GitHub Pages for hosting

## How to use

1. Open the live demo.
2. Fill in the form and click **Report problem**.
3. Click **Mark resolved** when a problem is fixed.
4. Click **Download CSV** to export the data.

## Databricks implementation

1. Downloaded `campusfix_issues.csv` from the website.
2. Uploaded it to Databricks and created the table `workspace.default.campusfix_issues`.
3. Ran this query in the SQL Editor:

```sql
SELECT category, COUNT(*) AS total_issues
FROM workspace.default.campusfix_issues
GROUP BY category
ORDER BY total_issues DESC;
```

4. Created a bar chart from the result. In the sample data, Electricity had the most problems (2 of 4).

### Proof

![Databricks table](databricks-table.png)

![Databricks query result](databricks-query.png)

![Databricks chart](databricks-chart.png)

## Current limitations

- Complaints are saved only in the user's own browser, so they are not shared between users.
- Data is moved to Databricks manually using the CSV file.
- The data shown is sample test data.

## Future work

- A shared online database
- Automatic data transfer to Databricks
- Login for students and staff

## Credits

Built by Atharva Bhakare, with help from an AI assistant (Claude) for the code and documentation.

## License

MIT License. See the [LICENSE](LICENSE) file.
