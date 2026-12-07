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


## References
- Johnson, I., Lescak, E. "Considerations for multilingual Wikipedia research." arXiv (2022). https://arxiv.org/abs/2204.02483 
- Miquel-Ribé, M., Laniado, D. The Wikipedia Diversity Observatory: helping communities to bridge content gaps through interactive interfaces. J Internet Serv Appl 12, 10 (2021). https://doi.org/10.1186/s13174-021-00141-y
- Sandy Ritchie, Daan van Esch, Uche Okonkwo, Shikhar Vashishth, and Emily Drummond. 2024. LinguaMeta: Unified Metadata for Thousands of Languages. In Proceedings of the 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024), pages 10530–10538, Torino, Italia. ELRA and ICCL. https://aclanthology.org/2024.lrec-main.921/  


comments: Maybe add some instructions like: which file open first, how to use the dataset. Overall, I think it's on a great track for moving to A7(Eva) (for github readme )