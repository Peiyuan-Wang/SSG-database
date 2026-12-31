# Spin space group correspondence tables

These five gzip-compressed CSV files link this database's spin space group catalogue to the results of Jiang et al. and Chen et al. They cover all 230 parent space groups. The Jiang tables use the [SSGReps data snapshot](https://github.com/zine-phy/SSGReps/tree/ddc21b096fcae36ba7f9044f49293df191024814/ssg_data) for [Phys. Rev. X **14**, 031039 (2024)](https://doi.org/10.1103/PhysRevX.14.031039). The Chen tables use the public labels and identification database distributed with [FindSpinGroup 0.16.5](https://pypi.org/project/findspingroup/0.16.5/), the updated catalogue associated with [Chen et al., Phys. Rev. X **14**, 031038 (2024)](https://doi.org/10.1103/PhysRevX.14.031038).

## Files at a glance

| Filename | One row represents | Data rows |
| --- | --- | ---: |
| [jiang_to_database.csv.gz](jiang_to_database.csv.gz) | A Jiang identifier and a set of alternatives that share the reported wavevector and standard parameter solutions. An identifier can occupy several rows. | 191,656 |
| [database_to_jiang.csv.gz](database_to_jiang.csv.gz) | One catalogue entry, either a discrete class or a continuous family. | 67,475 |
| [jiang_complete_enumeration.csv.gz](jiang_complete_enumeration.csv.gz) | One concrete periodic SSG generated within the Jiang cutoffs, with its published Jiang identifiers where available. | 210,036 |
| [chen_to_database.csv.gz](chen_to_database.csv.gz) | A public Chen identifier and a set of source mapping alternatives. An identifier can occupy several rows. | 132,445 |
| [database_to_chen.csv.gz](database_to_chen.csv.gz) | One concrete periodic SSG with translation index $I_k \le 8$, including specializations of continuous families. | 130,061 |

The Jiang tables cover 183,498 published identifiers and 245,253 source alternatives within the paper's limits of $I_k \le 12$ and a maximum element order of 24 for noncrystallographic quotients. The Chen tables cover 130,061 internal identifiers and 130,065 public labels. Four pairs of Chen public labels identify the same concrete periodic group.

## [jiang_to_database.csv.gz](jiang_to_database.csv.gz) — From Jiang labels to catalogue entries

| Column | Contents |
| --- | --- |
| `jiang_id` | Jiang catalogue identifier, in the form `G.Ik.It.serial`, with a suffix for a collinear or coplanar group. |
| Catalogue ID (column 2) | Database identifier of the matched discrete class or continuous family. |
| `xiao_id` | Xiao identifier for the same discrete class or continuous family. For a continuous family, `standard_u_solutions` gives the parameter values for the listed Jiang alternatives. |
| `aligned_axial_k` | Three comma-separated rational components of the source axial wavevector after alignment to our primitive basis. |
| `jiang_alternatives` | Space-separated, one-based indices of the source spin-matrix alternatives represented by the row. |
| `status` | Matching outcome. The released rows are marked `matched`. |
| `standard_u_solutions` | JSON array of every exact parameter tuple modulo 1 in the standard chart for the listed alternatives. Blank for discrete classes. |

## [database_to_jiang.csv.gz](database_to_jiang.csv.gz) — Jiang labels by catalogue entry

| Column | Contents |
| --- | --- |
| Catalogue ID (column 1), `xiao_id` | Database and Xiao identifiers for the same catalogue entry. |
| `parameter_count` | Number of continuous parameters, with zero for a discrete class. |
| `jiang_count`, `jiang_ids` | Number of distinct matching Jiang identifiers and the space-separated list. For a continuous family, the list covers its published periodic specializations. |

This table groups published Jiang identifiers by catalogue entry. Use the [complete enumeration within the Jiang cutoffs](jiang_complete_enumeration.csv.gz) to identify missing or duplicate labels for concrete periodic groups.

## [jiang_complete_enumeration.csv.gz](jiang_complete_enumeration.csv.gz) — Complete enumeration within the Jiang cutoffs

This table lists all 210,036 distinct periodic SSGs in our enumeration within the Jiang cutoffs of $I_k \le 12$ and a maximum element order of 24 for noncrystallographic quotients. Each row represents one periodic group up to proper spatial affine transformations and spin conjugacy.

Filter the `jiang_ids` column to distinguish the following cases. The identifiers in a cell are separated by spaces, so `len(row["jiang_ids"].split())` gives the number of matching Jiang labels.

| `jiang_ids` | Interpretation | Concrete groups |
| --- | --- | ---: |
| Empty | The generated group has no match in the published Jiang dataset. | 26,921 |
| One identifier | The generated group matches a single Jiang label. | 182,732 |
| Two or more identifiers | Distinct Jiang labels represent the same concrete group under this equivalence relation. Each such row in this dataset contains two identifiers. | 383 |

For example, `SG002/N.1.2/0001` at `standard_u = ["0","0","1/12"]` has an empty `jiang_ids` cell. The row for `SG143/N.1.2/0003` at `standard_u = ["1/12"]` lists `143.12.1.13` and `143.12.1.17` as a duplicate pair.

| Column | Contents |
| --- | --- |
| `parent`, `dimension` | Parent space-group number and magnetic-order type. |
| Catalogue ID (column 3), `xiao_id`, `parameter_count` | The local and Xiao class or family identifiers and the number of continuous parameters. |
| `standard_u`, `standard_u_count` | Canonical exact parameter tuple and number of equivalent tuples in the standard chart. For a discrete class, the tuple is blank and the count is one. |
| `standard_axial_k`, `standard_section_phases` | Wavevector and gauge-fixed section phases of the canonical representative, when provided. |
| `Ik`, `It`, `Q_order`, `max_element_order` | Translation index, point-group index, quotient order, and largest element order in the quotient. |
| `spin_image_or_abstract_quotient` | Spin-image name or abstract quotient type. |
| `jiang_ids` | Space-separated list of all matching published Jiang identifiers. |

## [chen_to_database.csv.gz](chen_to_database.csv.gz) — From Chen labels to catalogue entries

| Column | Contents |
| --- | --- |
| `chen_id` | Public FindSpinGroup label in parent-group, kernel-group, translation-index, and serial-number order, with a magnetic-order suffix where applicable. |
| `internal_label` | Identifier used by the FindSpinGroup identification database. |
| `numbering` | Public-label assignment source. `package` denotes the package assignment, and `PRX_S1_p425` denotes a numbering cross-check against page 425 of the Chen et al. supplementary table. |
| `db`, `row_id`, `point_group_id` | Source database branch, mapping row ID, and spin point-group record ID. |
| `map_heads` | Space-separated indices of the mapping alternatives represented by the row. |
| `dimension`, `Ik`, `It` | Magnetic-order type and the translation and point-group indices. |
| Catalogue ID (column 11), `xiao_id` | Database and Xiao identifiers of the matched class or family. |
| `axial_k` | Aligned axial wavevector of the source representative as a JSON array of rational strings. |
| `standard_u`, `standard_u_solutions` | The canonical exact parameter tuple and the complete list of equivalent tuples in the standard chart. |

## [database_to_chen.csv.gz](database_to_chen.csv.gz) — Chen labels by periodic group

| Column | Contents |
| --- | --- |
| `parent`, `dimension` | Parent space-group number and magnetic-order type. |
| Catalogue ID (column 3), `xiao_id`, `parameter_count` | The two class or family identifiers and the number of continuous parameters. |
| `standard_u`, `standard_u_count` | Canonical exact parameter tuple and number of equivalent tuples in the standard chart. |
| `standard_axial_k`, `standard_section_phases` | Wavevector and gauge-fixed section phases of the canonical representative. |
| `Ik`, `It`, `Q_order`, `max_element_order` | Translation index, point-group index, quotient order, and largest element order in the quotient. |
| `spin_image_or_abstract_quotient` | Spin-image name or abstract quotient type. |
| `chen_count`, `chen_ids` | Number of matching public Chen labels and the space-separated list. |

## Reading the fields

- `dimension` uses `L` for collinear, `P` for coplanar, and `N` for noncoplanar.
- With parent space group $G$ and spatial kernel $H$, `Ik` is $[T_G:T_H]$ and `It` is $[P_G:P_H]$. Their product gives the order of $Q=G/H$.
- JSON arrays store exact rational values as strings, for example `["1/6","0"]`. Wavevectors use primitive reciprocal coordinates. Section phases are in turns modulo 1.
- For a continuous family, the catalogue ID identifies the whole family. Use the identifier together with `standard_u` to identify a concrete periodic member in the Chen tables. The canonical tuple is the first tuple in the exact solution set under lexicographic numerical ordering.
- An empty parameter or axial-wavevector field means that the corresponding data does not apply to the row.
