# primaries - design document
This is a web app for conducting primary elections. It is built on the `comsocwebapp` python package, available here: `https://github.com/ariel-research/comsocwebapp`. 

It supports a single ballot type: approval ballots (each voter can approve any number of candidates). It supports two voting rules:

* **Approval voting** - The list of candidates is ordered by descending order of votes, from the candidate with the most votes to the candidate with the least votes. This is a very simple rule, but it is unfair towards minorities.
* **Phragmen's sequential rule** - A rule that guarantees fair representation to both minority and majority groups, without having to define them in advance.

Both rules'  implementations use the `abcvoting` library.

The app can be run either in English or in Hebrew, based on a configuration variable.

It should allow login via Gmail or Github.