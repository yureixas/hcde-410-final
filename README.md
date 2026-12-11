# hcde-410-final

## License:
Creative Commons License and MIT License

## Datasets used:

- linguameta.tsv: Dataset from [LinguaMeta](https://github.com/google-research/url-nlp/blob/main/linguameta/README.md) from August 1, 2025. This source is used to help show data around the world per language

- wikipedia_stats_site_2025.tsv: Dataset from [List of Wikipedia statistics](https://meta.wikimedia.org/wiki/List_of_Wikipedias), specifically [this dataset](https://commons.wikimedia.org/w/index.php?title=Data:Wikipedia_statistics/data.tab&oldid=1064593110) from 21:47, August 1, 2025. This source is the main dataset being used to show representation of Wikipedia language editions

- [Wikipedia Diversity Observatory](https://github.com/marcmiquel/WDO/)
This source is used as a reference and to make comparisons on data.


## A4.ipynb

This notebook contains information on my project plan for HCDE 410. My project is focused on learning how much access someone has to information online based on the language they speak, specifically for Wikipedia.

My overview contains information on my motivation & problem, research questions, and hypothesis. The background section provides context for the project and shows related work and sources I will be incorporating in my project. The methodology section shows the datasets I will use, the data analysis plan, and limitations. 

## A7.ipynb

This notebook contains my discussion and data visualization. It is currently a work-in-progress.

### AI Usage:

I did use AI to help me find resources for related work, specifically for the Wikipedia Diversity Observatory information and repository. I double-checked that the information was accurate by looking at the official Wikipedia Diversity Observatory site. I also had AI helped me pull the Wikipedia dataset version from August 1 2025. This was so I could make it more accurately match the LinguaMeta data that is from August 1 2025 too.


**My input**: I want to group all sites with corresponding bcp_47_code from wikipedia, then also add another key(?) for the estimated_number_of_speakers and english_name from lingua meta but also if the macrolanguage column has a vlaue it should overwrite the bcp_47_code. Here are the reference keys: Wikipedia: dict_keys(['bcp_47_code', 'site', 'activeusers', 'admins', 'articles', 'edits', 'files', 'pages', 'users', 'note'])
LinguaMeta: dict_keys(['bcp_47_code', 'iso_639_3_code', 'english_name', 'endonym', 'estimated_number_of_speakers', 'writing_systems', 'locales', 'cldr_official_status', 'endangerment_status', 'is_macrolanguage', 'macrolanguage_bcp_47_code', 'individual_language_bcp_47_code', 'iso_639_2b_code', 'deprecated_bcp_47_code', 'glottocode', 'wikidata_id', 'wikidata_description'])

**AI output:**

```

wiki_grouped = {}

for row in wikipedia_data:
    language = row["bcp_47_code"]

    if language not in wiki_grouped:
        wiki_grouped[language] = {
            "sites": []
        }

    wiki_grouped[language]["sites"].append(row)

    for row in linguameta_data:
    language = row["bcp_47_code"]

    if row["macrolanguage_bcp_47_code"]:
        language = row["macrolanguage_bcp_47_code"]

    if language not in wiki_grouped:
        wiki_grouped[language] = {
            "sites": []
        }

    wiki_grouped[language]["english_name"] = row["english_name"]

    wiki_grouped[language]["estimated_number_of_speakers"] = row["estimated_number_of_speakers"]

    language = row["bcp_47_code"]

if row["macrolanguage_bcp_47_code"]:
    language = row["macrolanguage_bcp_47_code"]


``` 

**What I changed:** I changed the variables to match what I wrote and then verified it worked by cross-referencing with the datasets.


**My input:** How can I create a visual pie chart of languages in Wikipedia that are found in LinguaMeta?

AI Output:
```
# Find matching and unmatched language codes
matched_languages = wikipedia_languages.intersection(lingua_languages)
unmatched_languages = wikipedia_languages.difference(lingua_languages)

# Calculate counts
matched_count = len(matched_languages)
unmatched_count = len(unmatched_languages)

print("Languages in LinguaMeta:", matched_count)
print("Languages not in LinguaMeta:", unmatched_count)
print("Total Wikipedia languages:", len(wikipedia_languages))

# Create pie chart
labels = ["Found in LinguaMeta", "Not found in LinguaMeta"]
values = [matched_count, unmatched_count]

plt.figure(figsize=(8, 8))

plt.pie(
    values,
    labels=labels,
    autopct="%1.1f%%",
    startangle=90
)

plt.title("Wikipedia Language Editions Found in LinguaMeta")
plt.show()

```

**What I changed** I rewrote the variables and labels to better fit what was being reflected in the chart

**My input** Currently, Mandarin Chinese is not counted in Chinese speakers, and it also doesn't have its own corresponding Wikipedia dataset. Help me figure out how I could include it into the count

**AI Input**:
```
if "cmn" in wiki_grouped and "zh" in wiki_grouped:

    wiki_grouped["zh"]["estimated_number_of_speakers"] = (
        wiki_grouped["cmn"]["estimated_number_of_speakers"]
    )

    # Remove Mandarin Chinese so it isn't counted separately
    del wiki_grouped["cmn"]
```

**What I changed** I didn't change anything from this output since it was correct.


**My input** I need help creating a scatterplot that shows a line of best fit for language speakers to articles and another scatterplot for active users too

**AI Input**
```

# Create DataFrame AFTER aggregation


df = pd.DataFrame.from_dict(wiki_grouped, orient="index")

df["estimated_number_of_speakers"] = pd.to_numeric(
    df["estimated_number_of_speakers"],
    errors="coerce"
)

df["articles"] = pd.to_numeric(
    df["articles"],
    errors="coerce"
)

df["activeusers"] = pd.to_numeric(
    df["activeusers"],
    errors="coerce"
)

def create_scatterplot(df, y_column, y_label, title):

    plot_df = df[
        (df["estimated_number_of_speakers"] > 0) &
        (df[y_column] > 0)
    ].copy()

    x = plot_df["estimated_number_of_speakers"]
    y = plot_df[y_column]

    # Calculate line of best fit in log space
    slope, intercept = np.polyfit(
        np.log10(x),
        np.log10(y),
        1
    )

    # Calculate predicted values
    predicted_log_y = intercept + slope * np.log10(x)

    # Calculate residuals
    plot_df["residual"] = np.log10(y) - predicted_log_y

    # Calculate predicted values in original units
    plot_df["predicted"] = 10 ** predicted_log_y

    # Plot
    x_line = np.logspace(
        np.log10(x.min()),
        np.log10(x.max()),
        100
    )

    

    y_line = 10 ** (intercept + slope * np.log10(x_line))
    

    plt.figure(figsize=(10, 6))
    plt.scatter(x, y, alpha=0.5)
    plt.plot(x_line, y_line, color="red")

    plt.xscale("log")
    plt.yscale("log")

    plt.xlabel("Estimated Number of Speakers")
    plt.ylabel(y_label)
    plt.title(title)

    plt.show()



create_scatterplot(
    df,
    "articles",
    "Wikipedia Articles",
    "Language Speakers vs. Wikipedia Articles"
)

create_scatterplot(
    df,
    "activeusers",
    "Wikipedia Active Users",
    "Language Speakers vs. Wikipedia Active Users"
)

```

**My Changes** I originally changed the scale to not be log but decided that the original output worked best to showcase


**My input** I need help figuring out how to showcase a bar chart that shows the proportions of speakers to articles and the top 20 underrepresented and overrepresented from it.

**AI Input**
```

# Keep languages with valid speaker counts
representation_df = df[
    (df["estimated_number_of_speakers"] > 0) &
    (df["articles"] >= 0)
].copy()

# Calculate total speakers and articles
total_speakers = representation_df[
    "estimated_number_of_speakers"
].sum()

total_articles = representation_df["articles"].sum()

# Calculate each language's percentage of speakers
representation_df["speaker_share"] = (
    representation_df["estimated_number_of_speakers"] /
    total_speakers
)



# Calculate each language's percentage of Wikipedia articles
representation_df["article_share"] = (
    representation_df["articles"] /
    total_articles
)

# Calculate representation ratio
representation_df["representation_ratio"] = (
    representation_df["article_share"] /
    representation_df["speaker_share"]
)

top_20 = representation_df.nlargest( 20, "estimated_number_of_speakers")

overrepresented = top_20.nlargest( 10, "representation_ratio")

underrepresented = top_20.nsmallest( 10, "representation_ratio")



plt.figure(figsize=(10, 6))

plt.barh(
    overrepresented["english_name"],
    overrepresented["representation_ratio"]
)


```

**What I changed** This code currently have bugs, so I am going to be changing it to better represent the top 20 


## References
- Johnson, I., Lescak, E. "Considerations for multilingual Wikipedia research." arXiv (2022). https://arxiv.org/abs/2204.02483 
- Miquel-Ribé, M., Laniado, D. The Wikipedia Diversity Observatory: helping communities to bridge content gaps through interactive interfaces. J Internet Serv Appl 12, 10 (2021). https://doi.org/10.1186/s13174-021-00141-y
- Sandy Ritchie, Daan van Esch, Uche Okonkwo, Shikhar Vashishth, and Emily Drummond. 2024. LinguaMeta: Unified Metadata for Thousands of Languages. In Proceedings of the 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024), pages 10530–10538, Torino, Italia. ELRA and ICCL. https://aclanthology.org/2024.lrec-main.921/  


comments: Maybe add some instructions like: which file open first, how to use the dataset. Overall, I think it's on a great track for moving to A7(Eva) (for github readme )