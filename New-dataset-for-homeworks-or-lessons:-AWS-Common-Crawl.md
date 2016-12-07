[This is a link to a possible dataset that can be explored for the class in lessons or homework](https://aws.amazon.com/public-datasets/common-crawl)

The home page summarizes the data set perfectly: "The Common Crawl corpus includes web crawl data collected over 8 years. Common Crawl offers the largest, most comprehensive, open repository of web crawl data on the cloud."  

[This link](http://nbviewer.jupyter.org/github/rdhyee/CommonCrawlTutorials/blob/master/Experiments/IPython-notebook-docker/CommonCrawl_basics.ipynb) offers a great example on how to use the toolset INFO490 is _already_ using (iPython and Jupyter) to explore the Common Crawl dataset.  The key code from the tutorial is shown before, which actually looks through the top level bucket in the dataset:

	from itertools import islice

	def keys_in_bucket(bucket, prefix, truncate_path=True, limit=None):
	    """
	    given a S3 boto bucket, yields the keys in bucket with the prefix
	    if truncate_path is True, remove prefix in keys
	    optional limit to number of keys to return
	    """
	    keys = islice(bucket.list(prefix=prefix, 
	                                   delimiter="/"),
	                       limit)
	    for key in keys:
	        name = key.name.encode("UTF-8") 
	        if truncate_path:
	            name = name.replace(prefix, "", 1)
	        yield name


This dataset is interesting and different than the datasets currently explored in INFO490 in that it could introduce students to topics like natural language processing, or elaborate on topics we learned such as regular expressions.  According to the site, "Machine-scale analysis of Common Crawl data provides insight into politics, art, economics, health, popular culture and almost every other aspects of life."

Some more relevant articles about these topics:

1.  [Wikipedia page for Common Crawl](https://en.wikipedia.org/wiki/Common_Crawl)

2.  [Natural language processing in data science](https://blog.pivotal.io/data-science-pivotal/features/text-analytics-and-natural-language-processing-in-the-era-of-big-data)

3.  [Common Crawl terms of use (could be important)](http://commoncrawl.org/terms-of-use/)