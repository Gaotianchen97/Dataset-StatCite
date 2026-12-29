# StatCite

**StatCite: A Large-scale Citation Network Dataset for Statistics and Data Science**

StatCite is a large-scale bibliographic and citation-network dataset designed to support research on the intellectual structure, knowledge diffusion, and evolution of statistics and data science. StatCite covers 189,101 research articles published in 62 journals from 1981 to 2025. The public metadata table provides a paper identifier, article title, journal name, and publication year for each article.

In addition to paper-level metadata, StatCite provides paper citation, bibliographic-coupling, co-citation, and journal citation networks. Time-resolved versions of the paper citation, co-citation, and journal citation networks are also included.

## Authors

- **Tianang Deng** — Central University of Finance and Economics
- **Tianchen Gao** — Peking University
- **Rui Pan** — Central University of Finance and Economics\
  Corresponding author: [ruipan\@cufe.edu.cn](mailto:ruipan@cufe.edu.cn)
- **Yan Zhang** — Shanghai University of International Business and Economics

## Download

The release contains eight tables in two formats. The eight Parquet files total approximately 194 MB and the eight CSV files total approximately 2.38 GB before ZIP compression. Text fields use UTF-8. We recommend Parquet for selective reading of large tables.

- [StatCite repository](https://github.com/Gaotianchen97/Dataset-StatCite)

## Dataset Summary

| Dataset | Rows | Fields | Description |
|-----------------|--------------------:|-----------------|-----------------|
| `paper_info` | 189,101 | `paper_ID`, `title`, `publisher`, `published_year` | Paper metadata |
| `citation_network_edgelist` | 1,259,444 | `citing_paper`, `cited_paper` | Directed paper citations |
| `citation_network_edgelist_withyear` | 1,259,444 | `citing_paper`, `cited_paper`, `year` | Paper citations with citing year |
| `bib_coupling_network_edgelist` | 58,405,436 | `Paper1`, `Paper2`, `weight` | Shared references within StatCite |
| `cocitation_network_edgelist` | 5,693,830 | `Paper1`, `Paper2`, `weight` | Co-citation counts across all years |
| `cocitation_network_edgelist_withyear` | 8,120,946 | `Paper1`, `Paper2`, `year`, `weight` | Annual co-citation counts |
| `journal_citation_network_edgelist` | 3,753 | `citing_journal`, `cited_journal`, `weight` | Directed journal citation counts across all years |
| `journal_citation_network_edgelist_withyear` | 68,896 | `citing_journal`, `cited_journal`, `year`, `weight` | Annual directed journal citation counts |

Row counts exclude the header row in the CSV files.

## Data Description

### Paper metadata

The `paper_info` table contains the following fields:

| Field            | Description                      |
|------------------|----------------------------------|
| `paper_ID`       | Unique StatCite paper identifier |
| `title`          | Article title                    |
| `publisher`      | Journal name                     |
| `published_year` | Publication year                 |

Users can match titles and journal names to records in Web of Science or AMiner for additional metadata, subject to each platform's access permissions and terms of use.

### Paper citation network

The `citation_network_edgelist` table represents a directed paper citation network. Each row defines an edge from `citing_paper` to `cited_paper`.

The corresponding `citation_network_edgelist_withyear` table includes one additional `year` field. This field records the publication year of the citing paper. It does not represent the publication years of both papers connected by the edge.

### Bibliographic-coupling network

The `bib_coupling_network_edgelist` table represents an undirected bibliographic-coupling network. `Paper1` and `Paper2` identify a pair of papers, and `weight` is the number of distinct StatCite papers cited by both papers.

A separate time-resolved bibliographic-coupling table is not provided. Users can obtain the publication year of each endpoint by matching `Paper1` and `Paper2` separately to `paper_ID` in `paper_info`.

### Co-citation network

The `cocitation_network_edgelist` table represents an undirected co-citation network. `Paper1` and `Paper2` identify a pair of papers, and `weight` records the number of distinct StatCite papers that cite both papers across the full study period.

The `cocitation_network_edgelist_withyear` table provides annual co-citation counts. Its `year` field indicates the publication year of the paper citing both members of the pair.

### Journal citation network

The `journal_citation_network_edgelist` table represents a directed journal citation network. Each edge runs from `citing_journal` to `cited_journal`, and `weight` records the number of citations between the two journals across the full study period.

The `journal_citation_network_edgelist_withyear` table provides annual journal citation counts. Its `year` field corresponds to the publication year of the citing paper.

## Linking Tables and Adding Publication Years

`paper_ID` is the primary identifier linking `paper_info` to the paper-level network tables. Paper identifiers are internal dataset identifiers and should be treated as character strings rather than numeric values.

Users who require the publication years of individual papers can match `citing_paper`, `cited_paper`, `Paper1`, or `Paper2` to `paper_ID` and retrieve the corresponding `published_year`. For pairwise networks, the years of the two endpoint papers should be obtained through two separate matching operations.

## Usage Notes

- Use the Parquet files when working with large tables, especially the bibliographic-coupling network, which contains more than 58 million edges.

- All four networks use matched citations between StatCite papers. References to works outside StatCite do not contribute to bibliographic coupling.

- Papers with missing or empty reference lists can receive citations. Interpret outgoing citation counts for 2025 with caution because 7,907 of the 8,009 papers published that year lack reference lists or have empty lists.

- The files without the `_withyear` suffix aggregate relationships across all available years.

- Each `_withyear` table contains a single `year` variable. Publication years for other paper nodes can be obtained from `paper_info`.

- Any filtering, sampling, or edge-weight threshold should be reported because it may materially affect the resulting network structure.

## License

Copyright © 2026 Tianchen Gao.

This work is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

The license applies to material that the authors own or are authorized to license. Third-party material remains subject to the applicable terms of the data providers.

You are free to share and adapt this work for non-commercial purposes, provided that appropriate credit is given, a link to the license is provided, and any changes are indicated.

For commercial use, please contact the authors for permission.
