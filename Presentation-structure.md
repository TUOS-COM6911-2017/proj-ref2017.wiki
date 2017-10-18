### Analysing REF

## Introduction

* Aim of project: to develop a model to predict REF scores

* Literature review
    * Impact analysis by KCL
        * 
        * screenshots
        Upload on github
    Text processing
        tf.idf
    Machine learning
        For the specific purpose
        Prediction model
        Component we need
        Starting model
    Triangular flow?
Methodology
    Identifying parameters that contributes to final results
    Assumptions
        Keywords in collection
        Individual output is not available
    Iterate through the papers for data extraction
        Additional infor
        
Approach
    Features related to the paper rather than the actual content
        Questions 
Find the strongest department in the uni
    Find unis with most 4*
    Find most mentioned words/phrases - tf.idf - additional informations
    Additional infor - related on paper content, author, institution
        Think about dependency
            Machine learning assumes independence but knowing about dependency
        Going down the list, starting from high ranking unis
        But including all papers
        Machine learning hidden variables - latent variables
    Simple statistics on data at the beginning before detailed analysis
        First guess
        Rough properties
        Understanding the data
    Fraction of journal vs conference papers
        Set manual boundaries - binning
        Machine learning approach to choose bins for people
        Mutual validation
    Then identify possible parameters - choose in model that could affect the scores
    Test features
    Have a list of features with good/not-so-good correlations in-between features not always with final scores
        Dependence of variables is given by correlations
Timeline 
    Week 4 - 6:
    Data extraction
Harvest webpage
        Wget - downloading trees of webpages
        Homebrew - mac
        Cygwin - win
Extract infor from webpages
    Python packeges
        One off manual process is possible but documentation
        KEEP RECORD OF DATA PROCESS!
    Data cleaning and management
    Week 7 -11:
    Data analysis
    Model development and testing
    Report writing - conclusion and discussions
        Based on individual work records
