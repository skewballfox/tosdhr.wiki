## Current Data Representation

Data for Documents is stored in a object Bookshelf, which is basically a wrapper around a dict, with a few extra methods for stats: 
- the keys are numeric `document_id`s 
- the values are [document](https://github.com/skewballfox/tosdhr/wiki/Terminology#documents) objects which: 
    - have the text for a document stored as a string, and 
    - a list of [annotations](https://github.com/skewballfox/tosdhr/wiki/Terminology#points) which point to a specific slice of that string, and a [case_id](https://github.com/skewballfox/tosdhr/wiki/Terminology#cases).
