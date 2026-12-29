# StatCite

**StatCite: A Large-scale Citation Network Dataset for Statistics and Data Science**

StatCite is a large-scale bibliographic and citation-network dataset designed to support research on the intellectual structure, knowledge diffusion, and evolution of statistics and data science. The current release covers publications from 1981 to 2025 and contains metadata for 189,101 papers, including their complete reference lists.

In addition to paper-level metadata, StatCite provides paper citation, bibliographic-coupling, co-citation, and journal citation networks. Time-resolved versions of the paper citation, co-citation, and journal citation networks are also included.

## Authors

- **Tianang Deng** — Central University of Finance and Economics
- **Tianchen Gao** — Peking University
- **Rui Pan** — Central University of Finance and Economics  
  Corresponding author: [ruipan@cufe.edu.cn](mailto:ruipan@cufe.edu.cn)
- **Yan Zhang** — Shanghai University of International Business and Economics

## Download


Each logical dataset is provided in both Apache Parquet (`.parquet`) and CSV (`.csv`) formats:

- **Parquet is recommended** for most analyses because it is substantially smaller and supports efficient, selective reading.
- **CSV is provided for compatibility** with software that does not support Parquet.

The Parquet files in the current release total approximately 434 MB, whereas the equivalent CSV files total approximately 2.7 GB. Because several files are too large for ordinary GitHub repository storage, the data should be downloaded from GitHub Releases rather than through a standard repository clone.

Links to paper_info and bib_coupling_network_edgelist (StatCite)
Link: https://pan.baidu.com/s/17j9tfoP8rbP3SMRW-2yNIA?pwd=Stat Extraction Code: Stat

## Dataset Summary

| Dataset                                      |       Rows | Main fields                                                  | Description                                                  |
| -------------------------------------------- | ---------: | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `paper_info`                                 |    189,101 | `paper_ID`, `title`, `author`, `publisher`, `published_year`, `abstract`, `keywords`, `reference_list` | Paper metadata and complete reference lists                  |
| `citation_network_edgelist`                  |  1,022,238 | `citing_paper`, `cited_paper`                                | Directed paper citation network                              |
| `citation_network_edgelist_withyear`         |  1,022,238 | `citing_paper`, `cited_paper`, `year`                        | Directed paper citation network with the citing paper's publication year |
| `bib_coupling_network_edgelist`              | 42,198,754 | `Paper1`, `Paper2`, `weight`                                 | Undirected bibliographic-coupling network                    |
| `cocitation_network_edgelist`                |  4,431,138 | `Paper1`, `Paper2`, `weight`                                 | Undirected co-citation network aggregated across years       |
| `cocitation_network_edgelist_withyear`       |  6,157,232 | `Paper1`, `Paper2`, `year`, `weight`                         | Annual co-citation network                                   |
| `journal_citation_network_edgelist`          |      3,700 | `citing_journal`, `cited_journal`, `weight`                  | Directed journal citation network aggregated across years    |
| `journal_citation_network_edgelist_withyear` |     62,270 | `citing_journal`, `cited_journal`, `year`, `weight`          | Annual directed journal citation network                     |

Row counts exclude the header row in the CSV files.

## Data Description

### Paper metadata

The `paper_info` table contains the following fields:

| Field            | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| `paper_ID`       | Internal identifier assigned to a paper                      |
| `title`          | Paper title                                                  |
| `author`         | Author information as recorded in the source data            |
| `publisher`      | Publisher or publication venue as recorded in the source data |
| `published_year` | Publication year                                             |
| `abstract`       | Paper abstract                                               |
| `keywords`       | Serialized list of keywords                                  |
| `reference_list` | Serialized list containing the complete bibliographic references cited by the paper |

The `reference_list` field contains the available bibliographic descriptions of all references associated with a paper, rather than only the internal identifiers of references that can be matched within StatCite.

### Paper citation network

The `citation_network_edgelist` table represents a directed paper citation network. Each row defines an edge from `citing_paper` to `cited_paper`.

The corresponding `citation_network_edgelist_withyear` table includes one additional `year` field. This field records the publication year of the citing paper. It does not represent the publication years of both papers connected by the edge.

### Bibliographic-coupling network

The `bib_coupling_network_edgelist` table represents an undirected bibliographic-coupling network. `Paper1` and `Paper2` identify a pair of papers, and `weight` is the number of references shared by the two papers.

A separate time-resolved bibliographic-coupling table is not provided. Users can obtain the publication year of each endpoint by matching `Paper1` and `Paper2` separately to `paper_ID` in `paper_info`.

### Co-citation network

The `cocitation_network_edgelist` table represents an undirected co-citation network. `Paper1` and `Paper2` identify a pair of papers, and `weight` records the number of times the two papers are cited together across the full study period.

The `cocitation_network_edgelist_withyear` table provides annual co-citation counts. Its `year` field indicates the year in which the co-citation occurred; it should not be interpreted as the publication year of either paper in the pair.

### Journal citation network

The `journal_citation_network_edgelist` table represents a directed journal citation network. Each edge runs from `citing_journal` to `cited_journal`, and `weight` records the number of citations between the two journals across the full study period.

The `journal_citation_network_edgelist_withyear` table provides annual journal citation counts. Its `year` field corresponds to the publication year of the citing paper.

## Linking Tables and Adding Publication Years

`paper_ID` is the primary identifier linking `paper_info` to the paper-level network tables. Paper identifiers are internal dataset identifiers and should be treated as character strings rather than numeric values.

Users who require the publication years of individual papers can match `citing_paper`, `cited_paper`, `Paper1`, or `Paper2` to `paper_ID` and retrieve the corresponding `published_year`. For pairwise networks, the years of the two endpoint papers should be obtained through two separate matching operations.

## Usage Notes

- Use the Parquet files when working with large tables, especially the bibliographic-coupling network, which contains more than 42 million edges.
- The `keywords` and `reference_list` fields are serialized lists and may require parsing before element-level analysis.
- The network CSV files contain an unnamed first column representing the exported row index. This column has no analytical meaning and may be discarded after import.
- The files without the `_withyear` suffix aggregate relationships across all available years.
- Each `_withyear` table contains a single `year` variable. Publication years for other paper nodes can be obtained from `paper_info`.
- Before analysis, users should check for missing metadata, duplicate edges, self-loops, and isolated nodes according to the requirements of their methods.
- Any filtering, sampling, or edge-weight threshold should be reported because it may materially affect the resulting network structure.

## License

Copyright © 2026 Tianchen Gao.

This work is licensed under the
[Creative Commons Attribution-NonCommercial 4.0 International License
(CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

You are free to share and adapt this work for non-commercial purposes,
provided that appropriate credit is given, a link to the license is
provided, and any changes are indicated.

For commercial use, please contact the authors for permission.
