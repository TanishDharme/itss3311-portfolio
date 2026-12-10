A6 Hero builder Part 2

What it does: This one builds on my Hero Builder from A5 by doing input validation and saving the hero to a file. It starts by looking for a saved hero file and offers to load it. If there isn't one, it creates a new hero and checks each input with regex, asking again until it's valid

How to run it: Run it once to create a hero, then run it again to load the saved hero. Try a bad ID (ex abc12) to see the validation. 

<img width="400" height="350" alt="Screenshot 2026-12-09 at 10 45 28 PM" src="https://github.com/user-attachments/assets/a821bc38-f039-4207-9d4d-65b722ae2e4d" />


What is an ETL pipeline and how is it different from an ELT pipeline?
ETL is Extract, Transform and Load. You extract the data from the source, you clean and validate it and then you load it into the data warehouse. ELT is the reverse of that, with the load happening first and the transformation happening in the warehouse.  My Hero Builder is essentially a tiny ETL step in that it does the regex checks to block bad names, bad IDs and bad emails before anything gets written to the file.
