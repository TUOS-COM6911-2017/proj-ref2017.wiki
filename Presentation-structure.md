### Analysing REF

## Introduction

* Aim of project: to develop a model to predict REF scores

* Literature review
    * Impact analysis by KCL [ACTION by Gloria]
        * What they did
        * What methodology they adopted
        * Screenshots of reports and metrics
        * Upload on github
    * Text processing [ACTION by George]
        * How to incorporate tf.idf in finding correlations
    * Machine learning [?]
        * Specify prediction model for specific purpose
        * Component we need
        * The model may be subject to changes
        * Latent variables
        
* Approach
    * What are the features that potentially correlate with one another and contribute to the final score [ACTION by the group]
    * Looking at data throug the ranking approach
        * Choose UOA
        * Start with top university until the bottom
    * Think about dependencies between features
        * E.g. Additional infor - related to paper content, author, institution
        * Machine learning assumes independence but we need to know about dependency
    * Simple statistics analysis on data at the beginning before detailed analysis
        * First guess
        * Rough properties
        * Understanding the data
        * E.g. Fraction of journal vs conference papers
            * Set manual boundaries - binning
            * Machine learning approach to choose bins for people
            * Mutual validation
    * Have a list of features with good/not-so-good correlations in-between features not always with final scores

* Timeline 
    * Week 4 - 6: Data extraction and cleaning
        * Harvest webpage
            * Wget - downloading trees of webpages
            * Homebrew - mac
            * Cygwin - win
        * Extract infor from webpages
    * Week 7 -11: Detailed data analysis and model development
        * Report writing - conclusion and discussions
