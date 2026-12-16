---
layout: page
title: Schedule
menu: true
order: 2
---


For {% include term-name.html %} we are offering *two sections* of BIMM-143. Both sections cover identical material and meet **in-person** twice a week.  

- Section 1 meets on Tuesday and Thursday at 9:30 - 12:30pm in TATA 2501 ([Map](https://goo.gl/maps/Cd8z9Zexx6q){:target="_blank"}).  
- Section 2 meets on Wednesday and Friday at 9:30 - 12:30pm in York 3050  ([Map](https://maps.app.goo.gl/5xMZTotbTaswEZvY9){:target="_blank"}).  

Clicking on the topics below will take you to supporting class content including video lectures, hands-on "lab session" sheets, walk-through screencasts, required reading material and homework assignments.

<br>

| Week | Class | Topics for {% include term-name.html %}                                                                                                 |
| :--: | :--:  | :--------------------------------------------------------------------------------------------------------------------- |
| 0  | 0 | [**Getting Oriented**](#0) <br> Course introduction, Learning goals & expectations, Meet the instructional team. Setup your computer with required software.   |
| 1  | 1 | [**Welcome to Bioinformatics**](#1) <br> Biology is an information science, History of Bioinformatics, Types of data, Application areas and introduction to upcoming course segments, Hands on with major Bioinformatics databases and key online NCBI and EBI resources        |
| 1  | 2 | [**Sequence alignment fundamentals, algorithms and applications**](#2) <br> Homology, Sequence similarity, Local and global alignment, classic Needleman-Wunsch, Smith-Waterman and BLAST heuristic approaches, Hands on with dot plots, Needleman-Wunsch and BLAST algorithms highlighting their utility and limitations.     |
| 2  | 3 | **Project:** [**Find a gene project assignment**](#21) <br> (Part 1) Principles of database searching, due in 2 weeks. (Part 2) Sequence analysis, structure analysis and general data analysis with R due at the end of the quarter.       |
| 2  | 3 | [**Advanced sequence alignment and database searching**](#3) <br> Detecting remote sequence similarity, Database searching beyond BLAST, Substitution matrices, Using PSI-BLAST, Profiles and HMMs, Protein structure comparisons as a gold standard.    |
| 2  | 4 | [**Bioinformatics data analysis with R**](#4) <br> Why do we use R for bioinformatics? R language basics and the RStudio IDE, Major R data structures and functions, Using R interactively from the RStudio console. Introducing Rmarkdown documents.                                                                                              |
| 3  | 5  | [**Data exploration and visualization in R**](#5) <br> The exploratory data analysis mindset, Data visualization best practices, Simple base graphics (including scatterplots, histograms, bar graphs, dot chats, boxplots and heatmaps), Building more complex charts with ggplot.                                                          |
| 3  | 6 | [**Why, when and how of writing your own R functions**](#6) <br> The basics of writing your own functions that promote code robustness, reduce duplication and facilitate code re-use. Extending functionality and utility with R packages from CRAN and BioConductor, Working with Bio3D for molecular data.     |
| 4  | 7 | [**Introduction to machine learning for Bioinformatics 1**](#7) <br> Unsupervised learning, K-means clustering, Hierarchical clustering, Heatmap representations. Dimensionality reduction, Principal Component Analysis (PCA)     |
| 4  | 8 | **Project:** [**Unsupervised learning mini-project**](#8) <br> Longer hands-on session with unsupervised learning analysis of cancer cells further highlighting Practical considerations and best practices for the analysis and visualization of high dimensional datasets                                                                                                                             |
| 5 | 9 | **Project:** [**Candy mini-project**](#9) <br> A fun and topical mini-project with unsupervised learning analysis of halloween_candy, Practical considerations and best practices for the exploratory analysis and visualization of high dimensional datasets.        |
| 5 | 10 | [**Structural Bioinformatics (pt1)**](#10) <br> Comparative structure and sequence analysis. Working with sequence and structure data in R. (If time allows) Protein motion and conformational variants, Molecular simulation and small molecule docking and drug optimization.                                |
| 6| 11 | [**Structural Bioinformatics (pt2 AlphaFold)**](#11) <br> The new age of structural biology. Structure prediction with AlphaFold and the importance of learning from Multiple Sequence Alignments (MSAs). ESM-Fold and large language models for protein structure.    |
| 6 | 12 | [**Genome informatics and high throughput sequencing**](#12) <br> Searching genes and gene functions, Genome databases, Variation in the Genome, High-throughput sequencing technologies, biological applications, bioinformatics analysis methods; The Galaxy platform along with resources from the EBI & UCSC.  <br> **N.B.** This is an **online only session!**    | 
| 7 | 13 | [**Transcriptomics, RNA-Seq analysis, and the interpretation of gene lists**](#13) <br> RNA-Seq differential expression tests, RNA-Seq statistics, Counts and FPKMs and avoiding P-value misuse, Hands-on analysis of RNA-Seq data with R. Gene functional annotation, Functional databases KEGG, InterPro, GO ontologies and functional enrichment.    |
| 7  |  14 | **Project:** [**RNA-Seq mini project**](#14) <br> Differential expression analysis project with DESeq2 followed by gene enrichment and functional annotation with KEGG, InterPro, and GO ontologies.                                |
| 8  | 15  | [**Hands-on with Git and GitHub**](#15) <br> Why you should use a version control system, How to perform common operations with Git. Creating and working with your own GitHub repos and navagating and using those of others.                                                                      |
| 8  | 16 | [**Essential UNIX for bioinformatics**](#16) <br> Bioinformatics on the command line, Understanding processes, File system structure, Connecting to remote servers, Redirection, streams and pipes, Workflows for batch processing, Launching and using AWS EC2 instances (A.K.A. Virtual Machines).                                                                    |
| 9  | 17  | [**Analyzing sequencing data in the cloud**](#17) <br> A mini-project using AWS EC2 to query, download, decompress and analyze large data sets from the Sequence Read Archive. Practical considerations and best practices for installing bioinformatics software on Linux, transfering large data sets, and performing analysis either locally or on AWS.  |
| 9  | 18 | **Project:** [**Investigating pertussis resurgence mini-project**](#18) <br> A topical mini-project using web-scraping,JSON based APIs and advanced dplyr and ggplot to investigate brand new datasets associated with pertussis cases and longitudinal RNA-Seq on the immune response to vaccination.   |
| 10  | 19 | **Project:** [**Cancer mutation analysis mini-project**](#19) <br> A mini-project for independent analysis of NGS data on tumor specific mutations.  |
| 10 | 20 | [**Portfolio building and discussion of bioinformatics in industry**](#20) <br>Course summary and review, Making a public facing GitHub pages portfolio of your bioinformatics work; <br> Livestream interview with leading bioinformatics and genomics scientists from industry. <br> **Project: Find a gene assignment due\!**        |


# Class material

---



<a name="0"></a>
## 0: Getting oriented

**Topics:**  
Course introduction, Learning goals & expectations, Meet the instructional team. Setting up your computer with required software.   

**Goals:**
- Understand course scope, expectations, logistics and ethics code.  
- Complete the pre-course questionnaire.  
- Setup your computer for this course.  


**Videos:**
- 0.1 - [Welcome to BIMM143 (course introduction and overview)](https://youtu.be/hXd58ESRf9w){:target="_blank"}  
- 0.2 - [Website overview (finding course content and installing software)](http://youtu.be/DjUZaPHxObk){:target="_blank"}  


**Supporting material:**  
- Handout: [Class Syllabus]({{ site.baseurl}}{{site.data.authors.corelinks.syllabus}}){:.no-push-state}{:target="_blank"},  
- Pre-course [Questionnaire]({{ site.data.authors.corelinks.questionnaire }}){:target="_blank"},   
- Computer [Setup Instructions]({{ site.baseurl }}/setup/).  
- Sign up for our [Piazza class Q&A site]({{ site.data.authors.corelinks.piazza }}){:target="_blank"},     
- Join our class [**GradeScope**]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"} assignment submission site.  


---

<a name="1"></a>
## 1: Welcome to Bioinformatics

**Topics:**
Biology is an information science, History of Bioinformatics, Types of data, Application areas and introduction to upcoming course segments, Introduction to NCBI & EBI resources for the molecular domain of bioinformatics, Hands-on session using NCBI-BLAST, Entrez, GENE, UniProt, Muscle and PDB bioinformatics tools and databases.

**Goals:**
- Understand the increasing necessity for computation in modern life sciences research.  
- Get introduced to how bioinformatics is practiced. 
- Be able to query, search, compare and contrast the data contained in major bioinformatics databases (GenBank, GENE, UniProt, PFAM, OMIM, PDB) and describe how these databases intersect. 
- The goals of the hands-on session is to introduce a range of core bioinformatics databases and associated online services whilst actively investigating the molecular basis of several common human disease.  


**Videos:**
- 1.1 - [Introduction to bioinformatics (what, where and why of bioinformatics)](https://youtu.be/FNXMFXZR6HU){:.no-push-state}{:target="_blank"},  
- 1.2 - [Major bioinformatics resource providers (NCBI and EBI)](https://youtu.be/o_IO7dDUZPM){:.no-push-state}{:target="_blank"},  
- 1.3 - [A quick tour of major NCBI and EBI resources (GENE, UniProt, GO, OMIM, PDB, PFAM)](https://youtu.be/afqB87ZSkXw){:.no-push-state}{:target="_blank"}.    


**Supporting Material**:  
- Presented Slides [Large PDF]({{ site.baseurl }}/class-material/slides_class1-bimm143.pdf){:.no-push-state}{:target="_blank"},  
- Background Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture01-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture01-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},      
- Handout: [Major Bioinformatics Databases]({{ site.baseurl }}/class-material/Major_Databases_BIMM143.pdf){:.no-push-state}{:target="_blank"},  
- Lab: [Hands-on section worksheet]({{ site.baseurl }}/class-material/lab01.pdf){:target="_blank"}{:.no-push-state},  
- Lab: [Live-stream video walk-through](https://youtu.be/ps0BkDZaiwo){:target="_blank"}{:.no-push-state},   
- Office/Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   
- Feedback: [Muddy Point Assessment](https://forms.gle/EnkEdCS4VRuhSfGD9){:.no-push-state}{:target="_blank"},    


**Homework**:  
- Answer the *`01_HW_quiz`* questions on [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- Submit your completed *`01_Lab_report`* (i.e. filled in PDF form) to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  

  
- Readings: 
  - PDF1: [What is bioinformatics? An introduction and overview]({{ site.baseurl }}/class-material/bioinformatics_review.pdf){:.no-push-state},  
  - PDF2: [Advancements and Challenges in Computational Biology]({{ site.baseurl }}/class-material/bioinformatics_challenges_2015.pdf){:.no-push-state}.  
  

---

<a name="2"></a>
## 2: Sequence alignment fundamentals, algorithms and applications

**Topics:**
Sequence Alignment and Database Searching: Homology, Sequence similarity, Local and global alignment, Heuristic approaches, Database searching with BLAST, E-values and evaluating alignment scores and statistics.

**Goals:**
- Be able to describe how dynamic programming works for pairwise sequence alignment.  
- Appreciate the differences between global and local alignment along with their major application areas.  
- Understand how aligning novel sequences with previously characterized genes or proteins provides important insights into their common attributes and evolutionary origins.  
- The goals of the hands-on session are to explore the principles underlying the computational tools that can be used to compute and evaluate sequence alignments.  


**Videos:**  
- 2.1 - [Alignment fundamentals](https://www.youtube.com/watch?v=SU22pycFrDk){:.no-push-state}{:target="_blank"},    
- 2.2 - [Dot plots](http://youtu.be/nnPNwlzX2qg){:.no-push-state}{:target="_blank"},    
- 2.3 - [Dynamic programing, global alignment](https://youtu.be/LkwgI2mHbik){:.no-push-state}{:target="_blank"},    
- 2.4 - [Dynamic programing, local alignment and BLAST basics](https://youtu.be/uhD77hnxM2g){:.no-push-state}{:target="_blank"},    
  

**Supporting Material:**
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture02-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture02-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},    
- Dot Plot App Mirrors: [app-1](https://barryus.shinyapps.io/dotplot/){:.no-push-state}{:target="_blank"},  [app-2](https://bioboot.shinyapps.io/dotplot/){:.no-push-state}{:target="_blank"},     
- Lab: [Hands-on section worksheet]({{ site.baseurl }}/class-material/lab02.pdf){:.no-push-state}{:target="_blank"}  
- Lab: [Video walk-through](https://youtu.be/U4u8jJqA2PI){:target="_blank"}{:.no-push-state},   
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   
- Feedback: [Muddy Point Assessment](https://forms.gle/XFgux3J6pU34Qeen6){:.no-push-state}{:target="_blank"}.   
     


**Homework**:   
- Answer the *`02_HW_quiz`* questions on [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- Submit your completed *`02_Lab_report`* (i.e. filled in PDF form) to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- Complete and submit the following [Alignment Problem]({{ site.baseurl }}/class-material/wk2_homework.pdf){:.no-push-state}{:target="_blank"},  
- For next week please [install R and RStudio](https://www.datacamp.com/community/tutorials/installing-R-windows-mac-ubuntu){:.no-push-state}{:target="_blank"} and sign-up to our [**27_bioinformatics** group](https://app.datacamp.com/groups/27_bioinformatics/dashboard){:.no-push-state}{:target="_blank"} via the link on Piazza or in your UCSD email. We will use this from next week onward. However, feel free to get started with your first course [Introduction to R!](https://learn.datacamp.com/courses/free-introduction-to-r){:.no-push-state}{:target="_blank"}.  


- Readings: 
  - PDF1: [What is dynamic programming?]({{ site.baseurl }}/class-material/Dynamic_programming_primer.pdf){:.no-push-state},  
  - PDF2: [Fundamentals of database searching]({{ site.baseurl }}/class-material/Fundamentals.pdf){:.no-push-state}.   


 
---
<a name="21"></a>
<br>



## 3: (**Project**) Find a Gene Assignment Part 1        
The [**find-a-gene project**]({{ site.baseurl }}/class-material/Find_A_Gene_Project.pdf){:.no-push-state} is a required assignment for BIMM-143. The objective with this assignment is for you to demonstrate your grasp of database searching, sequence analysis, structure analysis and the R environment that we have covered to date in class.
 
You may wish to consult the scoring rubric at the end of the above linked project description and an older [**example report**]({{ site.baseurl }}/class-material/Find_A_Gene_Project_Example.pdf){:.no-push-state} from a previous quarter for format and content guidance. N.B. The questions in this older example report differ from those assigned this quarter.   
 
- Your responses to questions Q1-Q4 are due **in two weeks** time.   
 
- The complete assignment, including responses to all questions, is due **Monday of week 10** at 12pm San Diego time.  
 
- In both instances your PDF format report should be submitted to GradeScope. Late responses will not be accepted under any circumstances.    

**Videos:**  
- 3.1 - [Project introduction](https://youtu.be/t0EfxbEpvW4){:.no-push-state}{:target="_blank"} Please note: due dates may differ from those in video.    



---
<a name="3"></a>

## 3: Advanced sequence alignment and database searching

**Topics**:  
Detecting remote sequence similarity, Substitution matrices, Database searching beyond BLAST with PSI-BLAST, Profiles and HMMs, Protein structure comparisons, Beginning with command line based database searches.

**Goal**:  
- Be able to calculate the alignment score between protein (or nucleotide) sequences using a provided scoring matrix such as BLOSUM62.  
- Understand the limits of homology detection with tools such as BLAST.  
- Know how to derive a PROSITE style regular expression for aligned motifs.  
- Be able to calculate a PSSM profile and for aligned sequences and subsequently score new sequences using a PSSM.  
- Be able to perform PSI-BLAST, HMMER and protein structure based database searches and interpret the results in terms of the biological significance of an e-value.  
- Be familiar with the concepts of True Positives, False Positives, Sensitivity and Specificity.  

**Material**:   
 
 - Presented Slides: [Large PDF]({{ site.baseurl }}/class-material/slides_class3-bimm143.pdf){:.no-push-state}{:target="_blank"},  
- Background Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture03-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture03-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},    
- Lab: [Hands-on section worksheet]({{ site.baseurl }}/class-material/lab03.pdf){:.no-push-state}{:target="_blank"},  
- Bonus: [Alignment App](https://bioboot.github.io/bimm143_W20/class-material/nw/){:.no-push-state}{:target="_blank"},  
- Feedback: [Muddy Point Assessment](https://forms.gle/TxSZcAG29qv84DEc6){:.no-push-state}{:target="_blank"}.   
  



**Homework**:   
- [Questions](https://docs.google.com/document/d/1AjrDB-XdfZyJUZmA-_KEqkNB5P1iUrMkKyj8QjGRM50/copy){:.no-push-state}{:target="_blank"} click and select "make a copy" then follow instructions,   
- Submit your completed *`03_Lab_report`* (i.e. filled in PDF form) to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- **DataCamp**: Sign-up to our [**27_bioinformatics** group/organization](https://app.datacamp.com/groups/27_bioinformatics/){:.no-push-state}{:target="_blank"} via the link in your UCSD email and **start** (you do not have to finish yet) [**Introduction to R!**](https://learn.datacamp.com/courses/free-introduction-to-r){:.no-push-state}{:target="_blank"} (we will complete this next week).  
- [RStudio and R download and setup]({{ site.baseurl }}/setup/).  


---
<a name="4"></a>
## 4: Bioinformatics data analysis with R


**Topics:**
Why do we use R for bioinformatics? R language basics and the RStudio IDE, Major R data structures and functions, Using R interactively from the RStudio console.

**Goal:**
- Understand why we use R for bioinformatics
- Familiarity with R’s basic syntax,
- Familiarity with major R data structures (vectors, data.frames and lists),
- Understand the basics of using functions (arguments, vectorizion and re-cycling).


**Videos:**
- 4.1 [Why R and RStudio](https://youtu.be/Asm2PHOZAcE){:.no-push-state}{:target="_blank"},    
- 4.2 [Major R data structures, data types, and using functions](http://youtu.be/3LOTxeQEHSM){:.no-push-state}{:target="_blank"},  
- 4.3 [Working with DataCamp](https://youtu.be/oO2RFvpHjDg){:.no-push-state}{:target="_blank"}  **N.B.** Use your UCSD email invite to sign up and visit our class group/organization.    

**Supporting Material:**
- Presented Slides: [Large PDF]({{ site.baseurl }}/class-material/slides_class4-bimm143.pdf){:.no-push-state}{:target="_blank"},  
- Background Slides [Large PDF]({{ site.baseurl }}/class-material/slides_class4_bimm143.pdf){:.no-push-state}{:target="_blank"},  
- Background Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture04-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture04-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},  
- Cheat Sheet: [Base R overview](https://bioboot.github.io/bimm143_W25/class-material/base-r.pdf){:target="_blank"}{:.no-push-state},
- Lab: [Hands-on section]({{ site.baseurl }}/class-material/r_intro/r_intro.html){:.no-push-state}{:target="_blank"},  
- Lab: [Video walk-through](https://youtu.be/QQ7KPg2NnpY?t=1098){:target="_blank"}{:.no-push-state} focusing on introducing R data structures and core syntax,
- Extra credit lab: [Introduction to data in R]({{ site.baseurl }}/class-material/lab04.pdf){:.no-push-state}{:target="_blank"},  
- Optional extension: [Advanced conservation analysis of globins with R]({{ site.baseurl }}/class-material/globin_analysis){:.no-push-state} this demonstrates where we are going on our R learning journey. You should be able to do analysis like this on your own at the end of the course.  
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   
- Feedback: [Muddy point assessment](https://forms.gle/pGzaaSRGnQ1r9mrL9){:.no-push-state}{:target="_blank"},  
  


**Homework**:   
- Answer the *`04_HW_quiz`* questions on [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- Submit your rendered *`04_Lab_report`* (i.e. a PDF report generated from R) to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- **DataCamp**: Sign-up to our **27_bioinformatics group/organization** via the link in your UCSD email and **complete** [**Introduction to R!**](https://learn.datacamp.com/courses/free-introduction-to-r){:.no-push-state}{:target="_blank"} (4hrs).  
    



---
<a name="5"></a>
## 5: Data exploration and visualization in R

**Topics:** 
The exploratory data analysis mindset, Data visualization best practices, Simple base graphics (including scatterplots, histograms, bar graphs, dot chats, boxplots and heatmaps), Building more complex charts with ggplot.


**Goal:**
- Appreciate the major elements of exploratory data analysis and why it is important to visualize data.  
- Be conversant with data visualization best practices and understand how good visualizations optimize for the human visual system.  
- Be able to generate informative graphical displays including scatterplots, histograms, bar graphs, boxplots, dendrograms and heatmaps and thereby gain exposure to the extensive graphical capabilities of R.  
- Appreciate that you can build even more complex charts with ggplot and additional R packages.  
- Be able to write and (re)use basic R scripts to aid with reproducibility.  



**Videos:**
- 5.1 - [Why visualize data?](https://youtu.be/R_b7g5sGzwY){:.no-push-state}{:target="_blank"},   
- 5.2 - [Data visualization best practices](https://youtu.be/0WPeOxrboug){:.no-push-state}{:target="_blank"},   
- 5.3 - [Introduction to ggplot](https://youtu.be/qtfJa8muH9E){:.no-push-state}{:target="_blank"},   


**Supporting Material:**
- Presented Slides: [Large PDF]({{ site.baseurl }}/class-material/slides_class5-bimm143.pdf){:.no-push-state}{:target="_blank"},  
- Background Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture05-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture05-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},  
- Lab: [Hands-on worksheet]({{ site.baseurl }}/class-material/lab05.html){:.no-push-state}{:target="_blank"},
- Lab: Live screencast [video walk-through](https://youtu.be/p9ap6X1V3mo){:target="_blank"}{:.no-push-state}.
- NoteBookLM: Preloaded [R Foundations for Data Analysis and Visualization Notebook](https://notebooklm.google.com/notebook/b705e744-3827-4f56-8ac4-c428f774b0f9){:target="_blank"}{:.no-push-state},  
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   
- Feedback: [Muddy point assessment](https://forms.gle/FJHD9Bnrmgj32Tk69){:.no-push-state}{:target="_blank"},  
 
 
**Homework**:   
- Answer the *`05_HW_quiz`* questions on [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- Submit your completed PDF lab report *`05_Lab_report`* to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},   
- DataCamp: [Introduction to Data Visualization with ggplot2](https://learn.datacamp.com/courses/introduction-to-data-visualization-with-ggplot2){:.no-push-state}{:target="_blank"} (~4hrs).    
- SideNote: [Convincing with graphics](https://xkcd.com/833/){:.no-push-state}.  
- Check-out the new website: [Data-to-Viz](https://www.data-to-viz.com/){:.no-push-state}{:target="_blank"} and [ggplot cheat sheat](https://www.rstudio.com/resources/cheatsheets/){:.no-push-state}{:target="_blank"}.  

 

---
<a name="6"></a>
## 6: R functions and R packages from CRAN and BioConductor

**Topics:** 
The why, when and how of writing your own R functions with worked examples. Further extending functionality and utility with R packages, Obtaining R packages from CRAN and Bioconductor, Working with Bio3D for molecular data, Managing genome-scale data with bioconductor.

**Goals:**
- Understand the structure and syntax of R functions and how to view the code of any R function,  
- Be able to follow a step by step process of going from a working code snippet to a more robust function that reduces duplication and facilitate code re-use,    
- Be able to find and install R packages from CRAN and bioconductor,  
- Understand how to find and use package vignettes, demos, documentation, tutorials and source code repository where available.    

**Videos:**  
- 6.1 - [Writing your own functions (why, when and how)](https://youtu.be/NzIHZyywsAo){:.no-push-state}{:target="_blank"},
- 6.2 - [Introduction to CRAN & BioConductor](https://youtu.be/qAvJ92qCGqE){:.no-push-state}{:target="_blank"},
- 6.3 - [Quick introduction to RMarkdown](https://www.youtube.com/watch?v=O7GMs9V3HQk){:.no-push-state}{:target="_blank"},  
- 6.4 - Optional longer video: [Getting started with RMarkdown](https://rstudio.com/resources/webinars/getting-started-with-r-markdown/){:.no-push-state}{:target="_blank"}.  


**Supporting material:**  
- Presented Slides: [Large PDF]({{ site.baseurl }}/class-material/slides_class6-bimm143.pdf){:.no-push-state}{:target="_blank"},  
- Background Slides: [Pt1. Large PDF]({{ site.baseurl }}/class-material/lecture06-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Pt2. Large PDF]({{ site.baseurl }}/class-material/lecture07-BIMM143-large.pdf){:.no-push-state}{:target="_blank"},  
- Lab: [Hands-on section worksheet]({{ site.baseurl }}/class-material/lab06.pdf){:.no-push-state}{:target="_blank"},  
- Lab supplement: [Hands-on section supplemental information]({{ site.baseurl }}/class-material/lecture06-BIMM143_W19.pdf){:.no-push-state}{:target="_blank"},   
- Lab: Live screencast [video walk-through](https://youtu.be/Zr9BVGGhaNc){:target="_blank"}{:.no-push-state}.   
- Extra: [Introductory tutorial on R packages](https://www.datacamp.com/community/tutorials/r-packages-guide){:.no-push-state}{:target="_blank"},  
- **LLMguide**: [**NoteBookLM**: R Foundations for Data Analysis and Visualization](https://notebooklm.google.com/notebook/b705e744-3827-4f56-8ac4-c428f774b0f9){:.no-push-state}{:target="_blank"},  
- **TritonGPT**: [Custom course specific private LLM tailored for teaching](https://tritongpt.ucsd.edu/chat){:.no-push-state}{:target="_blank"} click *"Explore Assistants > BIMM143/BGGN213 Bioinformatics Assistant > Chat"*,  
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   
- Feedback: [Muddy point assessment](https://forms.gle/Y8un1ziwe99GYq1r6){:.no-push-state}.  

 
**Homework**:   
- Answer the *`06_HW_quiz`* questions on [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- Submit your completed PDF lab report *`06_Lab_report`* to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},   
- **Write a function**: See **Q6** of the [hands-on lab supplement above]({{ site.baseurl }}/class-material/lecture06-BIMM143_F20.pdf){:.no-push-state}{:target="_blank"}. This entails turning a supplied code snippet into a more robust and re-usable function that will take any of the three listed input proteins and plot the effect of drug binding. Note assessment rubric and submission instructions within document.      
- **DataCamp**: Please work toward completing any outstanding courses including [Intro to R](https://learn.datacamp.com/courses/free-introduction-to-r){:.no-push-state}{:target="_blank"}, [Intro to ggplot2](https://learn.datacamp.com/courses/introduction-to-data-visualization-with-ggplot2){:.no-push-state}{:target="_blank"} and [Intermediate R](https://learn.datacamp.com/courses/intermediate-r){:.no-push-state}{:target="_blank"}.   






---
<a name="7"></a>
## 7: Introduction to machine learning for Bioinformatics

**Topics:** 
Unsupervised learning, supervised learning and reinforcement learning; Focus on unsupervised learning, K-means clustering, Hierarchical clustering, Dimensionality reduction, visualization and analysis, Principal Component Analysis (PCA) Practical considerations and best practices for the analysis of high dimensional datasets.


**Goal:**  
- Understand the major differences between unsupervised and supervised learning.  
- Be able to create k-means and hierarchical cluster models in R  
- Be able to describe how the k-means and bottom-up hierarchical cluster algorithms work.  
- Know how to visualize and integrate clustering results and select good cluster models.  
- Be able to describe in general terms how PCA works and its major objectives.  
- Be able to apply PCA to high dimensional datasets and visualize and integrate PCA results (e.g identify outliers, find structure in features and aid in complex dataset visualization).



**Videos:**
- 7.1 - [Introduction to unsupervised learning and K-means clustering](http://youtu.be/k2QPXRtTons){:.no-push-state}{:target="_blank"},  
- 7.2 - [Hierarchical clustering](https://youtu.be/lU8S_Do3OPQ){:.no-push-state}{:target="_blank"},  
- 7.3 - [Principal component analysis (PCA) Pt.1](http://youtu.be/Olm0gW6OXIg){:.no-push-state}{:target="_blank"}.   
  

**Supporting material:**  
- Presented Slides: [Large PDF]({{ site.baseurl }}/class-material/slides_class7-bimm143.pdf){:.no-push-state}{:target="_blank"},  
- Background Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture08-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture08-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},  
- WebApp: [Introduction to PCA]({{ site.baseurl }}/class-material/pca/){:.no-push-state}{:target="_blank"}, Draft [clustering app]({{ site.baseurl }}/class-material/clustering_pca_demo.html){:.no-push-state}{:target="_blank"}, [v2](https://claude.ai/public/artifacts/ac35afaf-8cf9-421f-a141-64fc0857629b){:.no-push-state}{:target="_blank"},   
- Lab: [Hands-on section worksheet for PCA]({{ site.baseurl }}/class-material/lab07.html){:.no-push-state}{:target="_blank"},  
- Data files: [UK_foods.csv]({{ site.baseurl }}/class-material/UK_foods.csv){:.no-push-state}.  
- Lab: Live screencast [video walk-through](https://youtu.be/SERsmSnwpnk){:target="_blank"}{:.no-push-state}.
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   

- Feedback: [Muddy point assessment](https://docs.google.com/forms/d/e/1FAIpQLSdiQn7n6XvvRGq5AfQWaRa7G22-twFCN4bYNANCWSK09DBYZg/viewform){:.no-push-state}.  

 

**Homework**:   
- Submit your completed PDF lab report to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- DataCamp: [Introduction to the Tidyverse](https://learn.datacamp.com/courses/introduction-to-the-tidyverse){:.no-push-state}{:target="_blank"} (~4hrs).   
 


**Other Material**:  
- Bonus: [StackExchange discussion on PCA](https://stats.stackexchange.com/questions/2691/making-sense-of-principal-component-analysis-eigenvectors-eigenvalues?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa){:.no-push-state}{:target="_blank"}.   



---
<a name="8"></a>


## 8: Unsupervised Learning Mini-Project  
**Topics**: Hands-on project session with unsupervised learning analysis of cancer cells, Practical considerations and best practices for the analysis and visualization of high dimensional datasets.  

**Goals**:   
- Be able to import data and prepare data for unsupervised learning analysis.
- Be able to apply and test combinations of PCA, k-means and hierarchical clustering to high dimensional datasets and critically review results.

**Material**:  
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture09-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture09-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},  
- Lab Mini-Project: [Unsupervised learning analysis of breast cancer cells]({{ site.baseurl }}/class-material/lab08.html){:.no-push-state}{:target="_blank"},  
- Data file: [WisconsinCancer.csv]({{ site.baseurl }}/class-material/WisconsinCancer.csv){:.no-push-state}, [new_samples.csv]({{ site.baseurl }}/class-material/new_samples.csv){:.no-push-state}.     
- Feedback: [Muddy point assessment](https://goo.gl/forms/1dkWdpJ4BNgtGHsR2){:.no-push-state}.   

- Bonus: [Kevin’s StackExchange Link on PCA](https://stats.stackexchange.com/questions/2691/making-sense-of-principal-component-analysis-eigenvectors-eigenvalues?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa){:.no-push-state}{:target="_blank"}.   


**Homework**:   
- Submit your completed PDF lab report to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  
- DataCamp: Complete [Introduction to the Tidyverse](https://learn.datacamp.com/courses/introduction-to-the-tidyverse){:.no-push-state}{:target="_blank"} (~4hrs).   


---
<a name="9"></a>
## 9: Candy Mini-Project

**Topics:** 
A fun and topical mini-project with unsupervised learning analysis of halloween_candy, Practical considerations and best practices for the analysis and visualization of high dimensional datasets.  

- Lab: [Mini-Project: Exploratory analysis of Halloween cand]({{ site.baseurl }}/class-material/lab09_Halloween_candy.html){:.no-push-state}{:target="_blank"}.   



---
<a name="10"></a> 

## 10: Structural Bioinformatics (pt1)      
**Topics**: Protein structure function relationships, Protein structure and visualization resources, Modeling energy as a function of structure, Homology modeling, AlphaFold, Predicting functional dynamics, Inferring protein function from structure.

**Goal**: 
- View and interpret the structural models in the PDB,  
- Understand the classic `Sequence>Structure>Function` via energetics and dynamics paradigm,  
- Be able to use VMD for biomolecular visualization and analysis,  
- Appreciate how AlphaFold has advanced structural bioinformatics,  
- Be able to use the Bio3D package for exploratory analysis of protein  sequence-structure-function-dynamics relationships.    

**Videos:**  
- 10.1 - [Introduction to structural bioinformatics](https://www.youtube.com/watch?v=lLLXkdTl8aQ){:.no-push-state}{:target="_blank"},
- 10.2 - [Visualization, interpretation and modeling of protein structure](https://www.youtube.com/watch?v=8GO9kUOPfMQ){:.no-push-state}{:target="_blank"},

- 10.3 - [The story of AlphaFold](https://www.youtube.com/watch?v=gg7WjuFs8F4){:.no-push-state}{:target="_blank"},  



**Material**:  
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture11-BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture11-BIMM143-small.pdf){:.no-push-state}{:target="_blank"},  
- Lab: [Hands-on structural bioinformatics analysis (pt. 1)]({{ site.baseurl }}/class-material/lab10.html){:.no-push-state}{:target="_blank"},    
- Feedback: [Muddy point assessment](https://forms.gle/3eDPRMCZt23rGNaH8){:.no-push-state}.   


**Homework**:   
- Your homework is to complete the lab session and all questions therein.  




---
<a name="11"></a>
## 11: Structural Bioinformatics (pt2. Focus on new AlphaFold2)  

**Topics:** 
The new age of structural biology. Structure prediction with AlphaFold2 and the importance of learning from Multiple Sequence Alignments (MSAs). ESM-Fold and large language models for protein structure. Modeling protein energy as a function of structure.

- Lab: [Protein Structure Prediction with AlphaFold]({{ site.baseurl }}/class-material/lab11_alphafold.html){:.no-push-state}{:target="_blank"},  
- AlphaFold: [ColabFold Notebook](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb){:target="_blank"},  
- ESM-Fold: [Metagenomic Atlas Fold Sequence](https://esmatlas.com/resources?action=fold){:target="_blank"}.  
- Slides: [Small PDF]({{ site.baseurl }}/class-material/lecture12_BIMM143-small.pdf){:.no-push-state}{:target="_blank"}.  



---
<a name="12"></a>
## 12: Genome informatics (online class)

**Topics:** 
Genome sequencing technologies past, present and future (Sanger, Shotgun, PacBio, Illumina, toward the $500 human genome), Biological applications of sequencing, Variation in the genome, RNA-Sequencing for gene expression analysis; Major genomic databases, tools and visualization resources from the EBI & UCSC, The Galaxy platform for quality control and analysis; Sample Galaxy RNA-Seq workflow with FastQC and Bowtie2. **N.B.** This is an **online-only class session**.  

**Goals:**
- Appreciate and describe in general terms the rapid advances in sequencing technologies and the new areas of investigation that these advances have made accessible.  
- Understand the process by which genomes are currently sequenced and the bioinformatics processing and analysis required for their interpretation.  
- For a genomic region of interest (e.g. the neighborhood of a particular SNP), use a genome browser to view nearby genes, transcription factor binding regions, epigenetic information, etc.  
- Be able to use the Galaxy platform for basic RNA-Seq analysis from raw reads to expression value determination.  
- Understand the FASTQ file format and the information it holds.  
- Understand the SAM/BAM file format and the information it holds.  

**Videos:**  
- 12.1 - [Introduction to genomics](http://youtu.be/QWOYBFfsKIE){:.no-push-state}{:target="_blank"},   
- 12.2 - [Sequencing methods](https://www.ibiology.org/techniques/dna-sequencing/){:.no-push-state}{:target="_blank"} from Jonathan Weissman (UCSF),    
- 12.3 - [The basics of RNASeq work-flows](http://youtu.be/PCn9GiD4cUI){:.no-push-state}{:target="_blank"},   
- 12.4 - Optional: [Lessons from the Human Genome Project](https://www.youtube.com/watch?v=qOW5e4BgEa4){:.no-push-state}{:target="_blank"}.   

**Supporting material:**
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture13_BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture13_BIMM143-small.pdf){:.no-push-state}{:target="_blank"},
- Lab: [Hands-on section worksheet]({{ site.baseurl }}/class-material/lab12_galaxy.pdf){:.no-push-state}{:target="_blank"} (as PDF form),
- Lab: Live screencast [video walk-through](https://youtu.be/jfAlMYAJNw8){:target="_blank"}{:.no-push-state} with section time-stamps. 
- [Galaxy Server](https://usegalaxy.org){:target="_blank"}{:.no-push-state}, create a free account for section 3 of the lab.  
- RNA-Seq data files: [HG00109_1.fastq]({{ site.baseurl }}/class-material/HG00109_1.fastq){:.no-push-state}, [HG00109_2.fastq]({{ site.baseurl }}/class-material/HG00109_2.fastq){:.no-push-state}, [genes.chr17.gtf]({{ site.baseurl }}/class-material/genes.chr17.gtf){:.no-push-state}, [Expression genotype results]({{ site.baseurl }}/class-material/rs8067378_ENSG00000172057.6.txt){:.no-push-state}.
- [SAM/BAM file format description]({{ site.baseurl }}//class-material/sam_format/){:.no-push-state}{:target="_blank"}.  
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   

- Feedback: [Muddy point assessment](https://forms.gle/Qx4UTSc4zkpafRvq9){:.no-push-state}{:target="_blank"}.  



**Homework**:   
- **Population analysis**: Submit to GradeScope your RMarkdown/Quarto generated PDF with working code, output and narrative text answering Q13 and Q14 in this weeks [Hands-on section worksheet]({{ site.baseurl }}/class-material/lab12_galaxy.pdf){:.no-push-state}{:target="_blank"}.   



---
<a name="13"></a>
## 13: Transcriptomics and the analysis of RNA-Seq data

**Topics:** 
Analysis of RNA-Seq data with R, Differential expression tests, RNA-Seq statistics, Counts and FPKMs, Normalizing for sequencing depth, DESeq2 analysis. Gene finding and functional annotation from high throughput sequencing data, Functional databases KEGG, InterPro, GO ontologies and functional enrichment.  


**Goals:**  
- Given an RNA-Seq dataset, find the set of significantly differentially expressed genes and their annotations.  
- Gain competency with data import, processing and analysis with DESeq2 and other bioconductor packages.  
- Understand the structure of count data and metadata required for running analysis.  
- Be able to extract, explore, visualize and export results.  
- Perform a GO analysis to identify the pathways relevant to a set of genes (e.g. identified by transcriptomic study or a proteomic experiment). Use both Bioconductor packages and online tools to interpret gene lists and annotate potential gene functions.

**Videos:**
- 13.1 - [Differential expression analysis of RNA-Seq data](http://youtu.be/vn5Fy2VVWBw){:.no-push-state}{:target="_blank"},  
- 13.2 - [Differential expression tests and pathway analysis](http://youtu.be/EIMK4TSnQLE){:.no-push-state}{:target="_blank"},    
- 13.3 - [Installing Bioconductor and DESeq2](http://youtu.be/aekKXg0U1Rg){:.no-push-state}{:target="_blank"}.  
- Lab screencast - [Live video walk-through](https://youtu.be/HnT1YL_KxQk){:target="_blank"}{:.no-push-state}.      


**Supporting material:**
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture14_BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture14_BIMM143-small.pdf){:.no-push-state}{:target="_blank"}.
- Detailed [Bioconductor setup]({{ site.baseurl }}//class-material/bioconductor_setup/){:.no-push-state}{:target="_blank"} instructions.
- Lab: [Hands-on section worksheet]({{ site.baseurl }}/class-material/lab13_deseq.html){:.no-push-state}{:target="_blank"},  
- Lab: Live screencast [video walk-through](https://youtu.be/HnT1YL_KxQk){:target="_blank"}{:.no-push-state}.  
- Data files: [airway_scaledcounts.csv]({{ site.baseurl }}/class-material/airway_scaledcounts.csv){:.no-push-state}, [airway_metadata.csv]({{ site.baseurl }}/class-material/airway_metadata.csv){:.no-push-state}.  
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   
- [Muddy point assessment](https://goo.gl/forms/CjzYyzBT0VsuOvBt2){:.no-push-state}.  


**Readings**:
 - Excellent review article: [Conesa et al. A survey of best practices for RNA-seq data analysis. _Genome Biology_ 17:13 (2016)](http://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0881-8){:.no-push-state}.
 - An oldey but a goodie: [Soneson et al. "Differential analyses for RNA-seq: transcript-level estimates improve gene-level inferences." _F1000Research_ 4 (2015)](https://f1000research.com/articles/4-1521/v2).
 - Good review article: Trapnell C, Hendrickson DG, Sauvageau M, Goff L et al. "*Differential analysis of gene regulation at transcript resolution with RNA-seq*". Nat Biotechnol 2013 Jan;31(1):46-53. [PMID: 23222703](https://www.ncbi.nlm.nih.gov/pubmed/23222703){:.no-push-state}.   
 - Abstract and introduction sections of: [Himes et al. "RNA-Seq transcriptome profiling identifies CRISPLD2 as a glucocorticoid responsive gene that modulates cytokine function in airway smooth muscle cells." _PLoS ONE_ 9.6 (2014): e99625](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0099625){:.no-push-state}.  


**Homework:**
- Submit your completed PDF lab report to [GradeScope]({{ site.data.authors.corelinks.gradescope }}){:.no-push-state}{:target="_blank"},  


--- 
<a name="14"></a>
## 14: RNA-Seq analysis mini-project

**Topics:** 
Differential expression analysis project with DESeq2 followed by gene enrichment and functional annotation with KEGG, InterPro, and GO ontologies.  

- Lab: [DESeq2 analysis mini-project]({{ site.baseurl }}/class-material/lab14.html){:.no-push-state}{:target="_blank"} Submit your work to gradescope,  
- Data files: [GSE37704_featurecounts.csv]({{ site.baseurl }}/class-material/GSE37704_featurecounts.csv){:.no-push-state}, [GSE37704_metadata.csv]({{ site.baseurl }}/class-material/GSE37704_metadata.csv){:.no-push-state}.   


---
<a name="15"></a>
## 15: Hands-on with Git and GitHub

**Topics:** 
Today’s lecture and hands-on sessions introduce Git, currently the most popular version control system. We will learn how to perform common operations with Git and RStudio. We will also cover syncing your bioinformatics work to date to GitHub.     

**Videos:**  
- 15.1 - OPTIONAL: [Git for humans](https://youtu.be/eWxxfttcMts){:.no-push-state}{:target="_blank"}, 

**Supporting material:**
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture15_BIMM143-large.pdf){:.no-push-state}{:target="_blank"},  
- Hands-on section worksheet
  * (Part I) [Hands-on with Git and GitHub]({{ site.baseurl }}/class-material/lab15.html){:.no-push-state}{:target="_blank"},
  * (Part II) [Getting started with GitHub Copilot]({{ site.baseurl }}/class-material/github_copilot.html){:.no-push-state}{:target="_blank"},
- Notes: [Git conflict rescue cheat sheet]({{ site.baseurl }}/class-material/git_conflict/){:.no-push-state}{:target="_blank"} 


**Homework**:   
Submit your GitHub class repository URL on GradeScope.  





---
<a name="16"></a>
## 16: Essential UNIX for bioinformatics

**Topics:** 
Bioinformatics on the command line, Why do we use UNIX for bioinformatics? UNIX philosophy, 21 Key commands, Understanding processes, File system structure, Connecting to remote servers, Redirection, streams and pipes, Workflows for batch processing, Organizing computational projects,  Going further with your own computer in the cloud, Launching and using AWS EC2 instances (A.K.A. Virtual Machines). 


**Goals:**  
- Understand why we use UNIX for bioinformatics  
- Use UNIX command-line tools for file system navigation and text file manipulation.  
- Have a familiarity with 21 key UNIX commands that we will use ~90% of the time.  
- Be able to connect to remote servers from the command line.  
- Use existing programs at the UNIX command line to analyze bioinformatics data.  
- Understand IO Redirection, Streams and pipes.  
- Understand best practices for organizing computational projects.  

**Videos:**
- 16.1 - [Essential UNIX for bioinformatics I](http://youtu.be/qsDzjQm_Wp0){:.no-push-state}{:target="_blank"},  
- 16.2 - [Essential UNIX for bioinformatics II](http://youtu.be/11t1GuZB77M){:.no-push-state}{:target="_blank"},  
- 16.3 - [Manipulating files on UNIX machines](http://youtu.be/_jVgj6UutwA){:.no-push-state}{:target="_blank"}
- 16.4 - [UNIX superpowers: using pipes and conecting to remote machines](http://youtu.be/AKLha-_IurU){:.no-push-state}{:target="_blank"}.            


**Supporting material:**
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture16_BIMM143-large.pdf){:.no-push-state}{:target="_blank"}, [Small PDF]({{ site.baseurl }}/class-material/lecture16_BIMM143-small.pdf){:.no-push-state}{:target="_blank"}.
- Lab screencast [Launching an AWS EC2 instance](http://youtu.be/5-Nxt85UmoA){:.no-push-state}{:target="_blank"},  
- Hands-on section worksheet
  * (Part I) [Starting your own computer in the cloud]({{ site.baseurl }}/class-material/aws_01.html){:.no-push-state}{:target="_blank"},
  * (Part II) [Accessing and using your AWS instance]({{ site.baseurl }}/class-material/aws_02.html){:.no-push-state}{:target="_blank"},  
- AWS Console URL: [https://awsed.ucsd.edu/](https://awsed.ucsd.edu/){:.no-push-state}{:target="_blank"}.  
- Student Hours: [{{ site.data.authors.corelinks.officetime }}]({{ site.data.authors.corelinks.officehours }}){:.no-push-state}{:target="_blank"},   
- [Muddy point assessment](https://goo.gl/forms/W2G06LVrn2pADB2q1){:.no-push-state}.  
 



**Homework**:   
- [Questions]({{ site.baseurl }}/class-material/HW8_unix_questions.pdf){:.no-push-state}{:target="_blank"}  complete PDF form with your answers, save, and submit to GradeScope under *16. HW Class16 (Unix Basics)*,   
- DataCamp: [Introduction to the Unix shell](https://learn.datacamp.com/courses/introduction-to-shell){:.no-push-state}{:target="_blank"} (~4hrs).   
 



---
<a name="17"></a>
## 17: Analyzing sequencing data in the cloud
  
**Topics:** 
A mini-project whre we use bespoke cloud computing resources to query, download, decompress and analyze large data sets from NCBI’s main Sequence Read Archive (SRA). Practical considerations and best practices for installing bioinformatics software on Linux, transfering large data sets, and performing analysis either locally or on AWS.  

- Lab: [Obtaining and processing SRA datasets on AWS]({{ site.baseurl }}/class-material/aws_03.html){:.no-push-state}{:target="_blank"},  
- AWS Console URL: [https://awsed.ucsd.edu/](https://awsed.ucsd.edu/){:.no-push-state}{:target="_blank"},  
- NoteBookLM: [LLM guide](https://notebooklm.google.com/notebook/1e8d1498-5651-4ee5-808b-77f04609eede){:.no-push-state}{:target="_blank"}.  




---
<a name="18"></a>
## 18: Mini Project: Investigating Pertussis Resurgence 

**Topics:** 
A topical mini-project using web-scraping, JSON based APIs and advanced dplyr and ggplot to investigate brand new datasets associated with pertussis cases and longitudinal RNA-Seq on the immune response to distinct vaccination strategies.  

- Lab: [Investigating pertussis resurgence mini-project](https://bioboot.github.io/cmi-pb_teaching/introduction/intro_to_cmi-pb.html){:.no-push-state}{:target="_blank"} **submit to gradescope**,  
- Additional resources:
  * Slides [Large PDF]({{ site.baseurl }}/class-material/lecture18_BIMM143-large.pdf){:.no-push-state}{:target="_blank"},   
  * CDC pertussis [case tracking data](https://www.cdc.gov/pertussis/php/surveillance/pertussis-cases-by-year.html){:.no-push-state}{:target="_blank"},
  * Timeline of [major milestones in our history with Pertussis](https://bioboot.github.io/cmi-pb_teaching/timeline/pertussis_timeline.html){:.no-push-state}{:target="_blank"},  
  * The [CMI-PB resource]( https://www.cmi-pb.org/){:.no-push-state}{:target="_blank"},  
  * [NotebookLM Ai resource](https://notebooklm.google.com/notebook/88da1cb6-860e-40e1-95dc-94d04b7b57c4){:.no-push-state}{:target="_blank"},  
- Feedback: [Muddy-Point-Assessment](https://forms.gle/5vfeDMxYeLdujUVg7){:.no-push-state}{:target="_blank"}.


**Homework**:   
-  Generate a complete lab report with all sections and question responses for submission to gradescope.  
- There are no homework quiz questions this week.


---
<a name="19"></a>
## 19: Mini Project Cancer Mutation Analysis 

**Topics:** 
A mini-project for independent analysis of NGS data on tumor specific mutations.   

- Lab: [Class 19 labsheet PDF]({{ site.baseurl }}/class-material/lab19.pdf){:.no-push-state}{:target="_blank"},  
- Additional resources: [Student Specific Sequences]({{ site.baseurl }}/class-material/lab19_sequence_listing.html){:.no-push-state}{:target="_blank"},  
- Feedback: [Muddy-Point-Assessment](){:.no-push-state}.


**Homework**:   
- Upload your completed labsheet PDF to GradeScope.  


---
<a name="20"></a>
## 20: GitHub pages, online portfolio completion, GitHub copilot plus bonus Bioinformatics in industry session

**Topics:** 
Today’s lecture and hands-on sessions introduce Git, currently the most popular version control system. We will learn how to perform common operations with Git and RStudio. We will also cover making a public facing GitHub pages portfolio of your bioinformatics work. Project assignment troubleshooting. Discussion of Bioinformatics and genomics career opportunities.     

**Videos:**  
- 20.1 - OPTIONAL: [Git for humans](https://youtu.be/eWxxfttcMts){:.no-push-state}{:target="_blank"}, 
- 20.2 [Turn on GitHub Pages](https://youtu.be/DqjPr7auwdY){:.no-push-state}{:target="_blank"} that we will use for building your portfolio website.
- 20.3 [Introduction to GitHub Pages](https://youtu.be/QyFcl_Fba-k?si=IHyfW93gUAG2Uvub){:.no-push-state}{:target="_blank"} with a basic HTML page rather than Jekyll generated content.  
- 20.4 [**Live stream interview**](https://youtu.be/UFYeovcGcwY){:.no-push-state}{:target="_blank"} with leading bioinformatics and genomics scientists from industry including **Dr Ali Crawford** (Associate Director, Scientific Research, *Illumina Inc.*), **Dr. Bjoern Peters** (Full Professor and Principal Investigator, *La Jolla Institute*) and **Dr. Ana Grant** (Director of Research Informatics, *Synthetic Genomics Inc.*).


**Supporting material:**
- Lecture Slides: [Large PDF]({{ site.baseurl }}/class-material/lecture20_BIMM143-large.pdf){:.no-push-state}{:target="_blank"},  
- Ether-pad: [**Feedback**](https://board.net/p/bimm143_f26){:.no-push-state}{:target="_blank"},  
- Lab: [Getting started with GitHub Copilot]({{ site.baseurl }}/class-material/github_copilot.html){:.no-push-state}{:target="_blank"}.



- Resource for going further: [Happy Git with R](https://happygitwithr.com/){:.no-push-state}{:target="_blank"},  
- DataCamp: [Bioinformatics Extension Track](https://bioboot.github.io/bimm143_W20/class-material/datacamp_extras.pdf){:.no-push-state}{:target="_blank"},
- [**SET evaluations**](https://academicaffairs.ucsd.edu/Modules/Evals){:.no-push-state}{:target="_blank"}. 




