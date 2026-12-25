<h1 align="center"> The Great Library </h1>

<p align="center"><i>An interactive dashboard analysing publishing trends, book lengths, ratings and popularity using a book dataset from Kaggle.</i></p>

<img src="assets/dashboard_image.png" width="1000" alt="The Great Library Excel dashboard">

<img src="assets/whimsical_book.png" width="45" align="left">

### THE IDEA

The inspiration for The Great Library came from two of my hobbies: reading and creative writing. I had been attempting to write a series of mini fictional scenes where I worked as an archivist in a grand library.

When I found a book dataset on Kaggle, I thought it would be fun to analyse the data and present it as if I were looking at a page from an old book documenting the library's collection.

The project was meant to be quite simple. I wanted to practise the basics of data analysis without following a tutorial and see what I could create independently.

<img src="assets/Magnifying_glass.png" width="45" align="left">

### BEHIND THE BUILD

Before analysing the data, I had to understand what I was actually working with. To do this, I looked at the different columns, filtered information and spent time learning the meaning of terms such as ISBNs.

<details>
<summary><strong><h3>Cleaning the data</strong></h3></summary>

When it came to cleaning the dataset, there were a few mismatches.

| Issue | Approach/Solution |
| --- | --- |
| Multiple authors in one cell | Used Power Query to separate the authors. |
| Different variations of English | Created standardised language labels. |
| Missing or misplaced data | Identified blanks and inconsistent entries. |
| Books recorded as having zero pages | Categorised them as unknown where relevant. |
| Large numerical ranges | Grouped values into more manageable categories using formulas. |


One of the challenges was separating multiple authors. Some books had several authors listed within the same cell, which made analysing individual authors considerably more difficult.

This was what led me to explore Power Query.
</details>

### ANALYSING THE DATASET

I created a lot of PivotTables. A lot more than I needed.

I didn't know what I wanted to investigate, so I explored different aspects of the dataset before deciding what to include. 

I also used nested IF formulas to categorise page lengths, ratings and review counts.

<details>
<summary><h5> Nested IF formula: </summary></h5>

```excel
=IF(I3<=100,"A. 0-100",
IF(I3<=1000,"B. 101-1,000",
IF(I3<=10000,"C. 1,001-10,000",
IF(I3<=100000,"D. 10,001-100,000","E. 100,001+"))))
```
</details>
  
To check my results, I compared the dashboard figures against my PivotTables and filtered the original data.


<img src="assets/data_analysis.png" width="45" align="left">

### THE FINISH

The dashboard consists of four KPIs, four charts, an interactive year slicer and a section called *Notes from the Archive*.

| Total books | Unique authors (all time) | Total publishers | Total languages |
| ---: | ---: | ---: | ---: |
| 11,127 | 9,235 | 2,264 | 24 |

#### A few things I found interesting

- The number of books published in the dataset peaked between 2005 and 2006.

- The mean ratings count was 17,936 compared to a median of just 745

- 
The large difference between the mean and the median suggested that a relatively small number of books received disproportionately high numbers of ratings, pulling the mean upwards.


- Surprisingly, very long books received higher average ratings. I had expected shorter books to perform better because they require less commitment.
Most of the dashboard responds to the year slicer, although some statistics and written observations remain fixed.

| Mean ratings count | Median ratings count |
| ---: | ---: |
| 17,936.41 | 745 |

The large difference between the mean and the median suggested that a relatively small number of books received disproportionately high numbers of ratings, pulling the mean upwards.

This made the median a more useful representation of how many ratings a typical book received.

The charts and most KPIs respond to the selected year. However, the total number of authors, mean and median ratings counts, and written observations remain static.

<img src="assets/notepad_and_pencil.png" width="45" align="left">
</details>

## LOOKING BACK

I learned a lot more from doing this project independently than I expected. Without a tutorial to follow, I actually had to think about what I was doing, understand why something wasn't working and find my own solutions.

I am nowhere near expert level in Excel, but I'm not completely clueless about these tools like I was when I started.

### WHAT I LEARNED

- How to identify inconsistencies and validate data.
- How to create, edit and refresh PivotTables.
- How to change PivotTable data sources.
- How to categorise data using nested formulas.
- How to connect slicers to multiple PivotTables.
- The fundamentals of Power Query.
- How to organise and design dashboard elements.

<details>
<summary><strong><h3>What I would do differently</strong></h3></summary>

| Area | Improvement |
| --- | --- |
| Analysis | Establish interesting analytical questions before creating numerous PivotTables. |
| Design | Create a simplified layout first and set strict formatting time limits. |
| Dashboard dimensions | Work with predetermined dimensions and decide how much information can realistically fit. |
| Organisation | Maintain a more organised workbook throughout the project. |

Despite the amount of time I spent formatting the dashboard, it's probably the aspect I'm most proud of.

I was initially worried that Excel would restrict me to creating something quite corporate-looking. This project showed me that a dashboard can be informative, functional and a little whimsical at the same time.
</details>

### WHAT NEXT?

I'd like to create another dashboard focused specifically on strengthening my analytical skills, alongside a separate project dedicated to exploring Power Query in more depth.


Built with:Microsoft Excel & Power Query

Book dataset from Kaggle.
