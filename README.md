# SummaryGoals: Using LLMs to Extract Character Goals from Narrative Summaries

This repository contains code, data and prompts for the paper "SummaryGoals: Using LLMs to Extract Character Goals from Narrative Summaries" presented at Computational Humanities Research 2027 in Manchester, United Kingdom.

**Authors:** Julian Häußler, Evelyn Gius

**Institution:** *fortext lab*, Technical University of Darmstadt, Germany

**Reference:** Julian Häußler, and Evelyn Gius. "SummaryGoals: Using LLMs to Extract Character Goals from Narrative Summaries." In: *Computational Humanities Research 2027*, ed. by Evelyn Gius, Giovanni Colavizza, and Kaspar Beelen. Vol. 7. Anthology of Computers and the Humanities. 2027, 2313–2325. https://doi.org/10.63744/ZneaJKevGqeL.

**GitHub Repository:** https://github.com/forTEXT/SummaryGoals

# Repository Contents

```
├── README.md
├── code            	
│   └── py	    				    <- python files used on a GPU server, requires ollama
│   └── ipynb	    					<- jupyter notebooks used to further analyze data
├── data				
│   └── results		    		
│		└── goal_extraction_LLMs	  <- goal extraction with LLMs
│		└── goal_extraction_manual	<- manual analysis
│		└── qualitative_evaluation	<- qualitative evaluation of the goal extraction with LLMs
│		└── question_answering		  <- question answering evaluation
└── prompts							    <- prompts used for goal extraction and evaluation
```
