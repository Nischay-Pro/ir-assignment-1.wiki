# Generating Pagerank

Pagerank can be generating by using the following steps. Data from the parser is automatically used to generate pagerank. No additional configuration is necessary.

## Generating Backlinks and Inlinks

Backlinks: Links which the URL points to.
Inlinks: Links which point to the URL.

### Step 1

In your terminal run the following command.

`> python links.py`

The script will automatically extract the backlinks, store them in the database and proceed to generate the inlinks for the URL.

### Step 2

Use **rank.py** to generate the pagerank for your URLs scrapped. The pagerank uses the generic Google Pagerank algorithm to generate individual pageranks.

Type in your terminal the following command to generate pagerank. By default the top 10 URLs ordered in decreasing order would be displayed on your terminal screen.

UID: Unique Article Identification Number. Used to identify the metadata of an article.
Page Rank values always lie between (0,1)

`> python rank.py`

### Step 3 (Optional)

Alternatively, you can also plot the URLs in a directed graph with visualization on backlinks and inlinks.
The size of the node(article) is directly proportional to the pagerank of that particular node(article).

In your terminal type.

`> python plot.py`