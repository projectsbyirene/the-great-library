<h1 align="center"> The Great Library </h1>

*A Record of the Collection: Books*

**Built with:** Microsoft Excel & Power Query

An interactive dashboard analysing publishing trends, book lengths, ratings and popularity using a book dataset from Kaggle.

<img src="assets/dashboard_image.png" width="1000" alt="The Great Library Excel dashboard">



---

<img src="assets/whimsical_book.png" width="45" align="left">

## The Idea

The inspiration for The Great Library came from two of my hobbies: reading and creative writing. I had been attempting to write a series of mini fictional scenes where I worked as an archivist in a grand library.

When I found a book dataset on Kaggle, I thought it would be fun to analyse the data and present it as if I were looking at a page from an old book documenting the library's collection.

The project was meant to be quite simple. I wanted to practise the basics of data analysis without following a tutorial and see what I could create independently.

**Project objectives**

- Clean and organise the dataset.
- Explore unique patterns and relationships between different characteristics of books.
- Create an interactive Excel dashboard.
- Develop a design resembling an old library record.

---

<img src="assets/Magnifying_glass.png" width="45" align="left">

## Behind the Build

Before analysing the data, I had to understand what I was actually working with. To do this, I looked at the different columns, filtered information and spent time learning the meaning of terms such as ISBNs.

### Cleaning the data

When it came to cleaning the dataset, there were a few mismatches.

| Issue | Approach/Solution |
| --- | --- |
| Multiple authors in one cell | Used Power Query to separate the authors. |
| Different variations of English | Created standardised language labels. |
| Missing or misplaced data | Identified blanks and inconsistent entries. |
| Books recorded as having zero pages | Categorised them as unknown where relevant. |
| Large numerical ranges | Grouped values into more manageable categories using formulas. |

```mermaid
flowchart TD
    A[Explore the original dataset] --> B[Check for duplicates and missing values]
    B --> C[Correct misplaced data and encoding errors]
    C --> D[Identify invalid and inconsistent values]
    D --> E[Standardise language labels]
    E --> F[Create numerical categories]
    D --> G[Power Query: separate authors into rows]
    G --> H[Trim names and remove duplicates and blanks]
    F --> I[Data ready for analysis]
    H --> I
```

One of the challenges was separating multiple authors. Some books had several authors listed within the same cell, which made analysing individual authors considerably more difficult.

This was what led me to explore Power Query.

### Analysing the data

I created a lot of PivotTables. A lot more than I needed.

I didn't know what I wanted to investigate, so I looked at different aspects of the dataset before deciding what was interesting enough to include in the dashboard.

I used nested IF formulas to categorise numerical values, such as the number of ratings a book received.

```excel
=IF(I3<=100,"A. 0-100",
IF(I3<=1000,"B. 101-1,000",
IF(I3<=10000,"C. 1,001-10,000",
IF(I3<=100000,"D. 10,001-100,000","E. 100,001+"))))
```

I also used nested IF formulas to categorise page lengths and review counts.

To check my results, I compared the dashboard figures against my PivotTable totals and independently filtered the data to see whether the results matched.

---

<img src="assets/data_analysis.png" width="45" align="left">

## The Finished Product

The dashboard consists of four KPIs, four charts, an interactive year slicer and a section called *Notes from the Archive*.

| Total books | Unique authors (all time) | Total publishers | Total languages |
| ---: | ---: | ---: | ---: |
| 11,127 | 9,235 | 2,264 | 24 |

### Interesting findings

**Publishing trends**

There was a particularly noticeable spike in the number of books published between 2005 and 2006 within the dataset.

**Popularity and ratings**

| Mean ratings count | Median ratings count |
| ---: | ---: |
| 17,936.41 | 745 |

The large difference between the mean and the median suggested that a relatively small number of books received disproportionately high numbers of ratings, pulling the mean upwards.

This made the median a more useful representation of how many ratings a typical book received.

**Book length and average rating**

Something that I found surprising was that very long books received higher average ratings.

I thought shorter books would perform better since reading a longer book requires a lot more commitment, and some readers may not even finish them.

Although this doesn't necessarily mean longer books are better, it was an interesting relationship to discover.

### Current limitations

The charts and most KPIs respond to the selected year. However, the total number of authors, mean and median ratings counts, and written observations remain static.

---

<img src="assets/notepad_and_pencil.png" width="45" align="left">

## Looking Back

I learned a lot more from doing this project independently than I expected. Without a tutorial to follow, I actually had to think about what I was doing, understand why something wasn't working and find my own solutions.

I am nowhere near expert level in Excel, but I'm not completely clueless about these tools like I was when I started.

### What I learned

- How to identify inconsistencies and validate data.
- How to create, edit and refresh PivotTables.
- How to change PivotTable data sources.
- How to categorise data using nested formulas.
- How to connect slicers to multiple PivotTables.
- The fundamentals of Power Query.
- How to organise and design dashboard elements.

### What I would do differently

| Area | Improvement |
| --- | --- |
| Analysis | Establish interesting analytical questions before creating numerous PivotTables. |
| Design | Create a simplified layout first and set strict formatting time limits. |
| Dashboard dimensions | Work with predetermined dimensions and decide how much information can realistically fit. |
| Organisation | Maintain a more organised workbook throughout the project. |

Despite the amount of time I spent formatting the dashboard, it's probably the aspect I'm most proud of.

I was initially worried that Excel would restrict me to creating something quite corporate-looking. This project showed me that a dashboard can be informative, functional and a little whimsical at the same time.

### Where next?

I'd like to create another dashboard focused specifically on strengthening my analytical skills, alongside a separate project dedicated to exploring Power Query in more depth.

---

Book dataset from Kaggle.
