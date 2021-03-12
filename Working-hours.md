Here we will keep book of working hours.


Date     | Hours | Who  | What  
-------- |:-------:|:-----:|------
28.1.    | 2     | Everyone |start of week 2's task 
28.1     | 1.5   | Essi     | building structure for different queries
30.1.    | 1.5   | Helmiina | handled longer queries without parentheses
1.2.     | 2     | Jusu     | handled the 'not unknown'-type queries
1.2.     | 0.5   | Helmiina | brainstorming with Jusu
2.2.     | 0.5   | Jusu     | improvements for queries with not-terms
2.2.     | 2.25  | Laura    | basic cases for queries with OOV words and parenthesis, small touch-ups
3.2.     | 0.25  | Jusu     | fixed a bug with OR-queries
3.2.     | 0.25  | Helmiina | cleaned code and generalized a rule concerning and-queries and OOV-words
4.2.     | 0.4   | Essi     | added module variables and tried to research handling of OOV-words
4.2.     | 2     | Everyone | fixing code for week 2 and getting started with week 3's tasks 
4.2.     | 2     | Laura    | structure refactoring, improvements to UI, the option to use both exact and stemmed search (separately) 
5.2.     | 2     | Helmiina | implemented exact multi-word search
6.2.     | 2     | Essi     | covered preliminary combined search for stemmed & exact, separated functionalities into their own functions
9.2.     | 1     | Jusu     | fixed a bug with exact match n-gram queries
9.2.     | 2     | Jusu     | implemented a simple wildcard search
9.2.     | 0.25  | Helmiina | fixed a bug in exact search
11.2.    | 2.5   | Everyone | starting tasks for week 4
11.2.    | 2     | Helmiina | better printing for results, individual pages for documents, nicer font
12.2.    | 3     | Laura    | transition from one document back to results, engine choice persistance, tiny UI edits
13.2.    | 1.25  | Essi     | highlight search query in document view page, centered search engine, show number of matches in document 
16.2.    | 0.75  | Essi     | fixed highlighting search query for boolean search
17.2.    | 2.5   | Jusu     | Struggled with HTML and added a tooltip button.
18.2.    | 2.5   | Everyone | Starting tasks for week 5 and brainstorming for ideas for project
18.2.    | 1     | Essi     | Started exercise by adding button, plot generation function and show/hide functionality for button
18.2.    | 2     | Helmiina | Basic theme plotting for individual documents
23.2.    | 1     | Laura    | Final project data research
23.2.    | 0.5   | Everyone | Final project topic brainstorming
23.2.    | 1.25  | Helmiina | Collected data for final project and started implementing it to search engine
24.2.    | 1     | Jusu     | Added word cloud plotting of document themes
24.2.    | 2     | Laura    | Managed final project backlog, small UI and logic tweaks to search engine
25.2.    | 3     | Everyone | Final project start: General UI, wine description search implementation, wine animation
25.2.    | 1     | Helmiina | Improvements to individual wine page: country flag and winery information
26.2.    | 2     | Laura    | Managing static contents: clean Github, edit .gitignore settings and paths. Widened search to cover also wine name and variety.  Added more info to result listing, UI tweaks
27.2.    | 1     | Essi     | Made new branch for UI change proposals: edited color theme (background, highlighting, borders), centered "no results" text, changed welcome title font theme, slowed wine animation duration
27.2.    | 1.5   | Helmiina | Added redirect from root to search, fixed some bugs in highlighting, added info to individual wine pages and extended query for highlighting to variety
2.3.     | 1     | Essi     | Investigated bug on search "expensive". Found out that gv_stem.transform([new_query_string]).tocsc() goes wrong in match_stems() function in search_engine.py. Could not resolve yet.
2.3.     | 0.5   | Essi     | Trying to fix bug on search "expensive"
2.3.     | 2     | Jusu     | Added a slider for filtering matches by price.
3.3.     | 0.5   | Jusu     | Added a slider for filtering matches by minimum rating.
3.3.     | 1.5   | Jusu     | Got started with country plotting in search results.
3.3.     | 1.5   | Helmiina | Added a link to information about wine variety (to some wines, to be improved) and continued Jusu's work of origin country plotting in search results
3.3.     | 3.25  | Laura    | Fought an ill-fated battle agains several styling issues and was left with very little but epic tales to tell to grandchildren. (Did manage to edit search tools and results for cleaner layout and test opening wine pages to different tabs, in the end) 
4.3.     | 0.5   | Everyone | Planning for final week.
5.3.     | 2     | Helmiina | Added a link to the Wikipedia page of wine variety to individual wine pages (if one exists), added wildcard search words to UI, cleaned code.
6.3.     | 2     | Essi     | Added requirements and installation instructions, did clean install to test the instructions, added suggestion for price-quality ratio addition
7.3.     | 0.5   | Jusu     | Fixed an issue with overlapping labels in country chart.
7.3.     | 3.75  | Laura    | Added function for sorting results by different attributes.
8.3.     | 1     | Helmiina | Added an image to wine.html, made formatting nicer, cleaned code by deleting repetition and fixing some indentation issues in wine.html
8.3.     | 2     | Jusu     | Added word cloud plot for search results & fixed a bug with country plotting.
12.3.    | 0.5   | Laura    | Made engine re-use existing plots instead of recreating them everytime. Small bug hunting.