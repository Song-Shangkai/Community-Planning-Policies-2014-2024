# Dataset: Chinese Community Planning Policies (2014-2024)

## Dataset Description
This dataset collates and organizes information on 40 important policy documents related to community planning, construction, and governance promulgated at the national and local levels in China between 2014 and 2024. It includes key fields such as policy title, release date, and a custom ID, serving as a structured reference list for researchers, students, and practitioners in urban planning, public policy, and social sciences.

## Overview
- **Time Frame**: 2014 - 2024
- **Number of Policies**: 40
- **Key Topics**: Smart Communities, Complete Neighborhoods, Future Communities, Low-Carbon Communities, 15-Minute Community Life Circles, Community Service System Development, etc.
- **Data Format**: CSV
- **File List**:
    - `policies.csv`: Primary data file.
    - `README.md`: This documentation file.
    - `LICENSE`: The license file.

## Data Field Description (Headers in `policies.csv`)

| Field Name | Description | Data Type | Example |
| :--- | :--- | :--- | :--- |
| **Serial No.** (序号) | Unique sequential identifier. | Integer | 1 |
| **Code** (编号) | Custom policy code.<br>`ZY`-National Level, `DF`-Provincial/Local Level, `ZC`-Policy Type;<br>Followed by Year-Sequence number. | String | ZY-2014-01 |
| **Release Date** (颁布日期) | The year and month of promulgation. | String | 2014年5月 |
| **Title** (标题) | The full title of the policy document. | String | 《智慧社区建设指南(试行)》 |

## Data Source and Collection Method
*   **Source**: Data was collected from publicly available channels, primarily including the official website of the Ministry of Housing and Urban-Rural Development of the People's Republic of China (MOHURD), official portals of various provincial and municipal governments, and news bulletins.
*   **Method**: The dataset was compiled through manual collection, organization, and verification. While accuracy is a priority, this dataset does not guarantee being entirely error-free.

## Potential Use Cases
1.  **Policy Analysis**: Analyze the evolution of focus areas in community planning over the decade (e.g., from "Smart Communities" to "Complete Neighborhoods" and "Future Communities").
2.  **Comparative Studies**: Research how national top-level designs are responded to and refined by local policies; compare central vs. local policy approaches.
3.  **Literature Review**: Provide policy context and a reference list for academic papers and research reports.
4.  **Planning Practice**: Serve as a queryable reference for urban planners and community workers.

## Known Limitations & Notes
1.  **Non-Exhaustive**: This dataset is a representative list, not a complete collection of all relevant policies from the past decade.
2.  **Date Accuracy**: Release dates might have slight variations depending on the publication source. Always consult the original official document for definitive dating.
3.  **Metadata Only**: This dataset contains policy metadata (names, dates, etc.) but not the full text of the policies themselves.
4.  **Contributions Welcome**: Omissions or inaccuracies may exist. Contributions and corrections via Issues or Pull Requests are highly appreciated!

## License
This work is licensed under a **Creative Commons Attribution 4.0 International (CC BY 4.0)** License.

This means you are free to:
- **Share** — copy and redistribute the material in any medium or format.
- **Adapt** — remix, transform, and build upon the material for any purpose, even commercially.

You must give **appropriate credit**, provide a link to the license, and indicate if changes were made.

For full license terms, see the [LICENSE](LICENSE) file.

## How to Contribute
Contributions of all forms are welcome and appreciated! If you spot an error or have a new policy to add, please follow these steps:
1.  **Fork** this repository to your own GitHub account.
2.  Modify or add to the `policies.csv` file (please ensure correct CSV formatting).
3.  Alternatively, update the `README.md` file if necessary.
4.  Submit a **Pull Request** describing the changes you made.

For minor suggestions or issues, you can also use the GitHub **Issues** feature.

## Changelog
*   **v1.0.0 - 2024-XX-XX**: Initial version of the dataset created, containing 40 core policy records.