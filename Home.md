_**Note: This wiki is currently a work in progress.**_

## Introduction
This Wiki will attempt to explain how various Big Data stack components can be used together to get a Twitter feed publishing into a Kafka Topic, and in return, getting it read and processed by a Spark Streaming application.

_The guide can be followed by the numbered steps in the pages list on the right of this page._

## Motivation
With this guide, I hope that it can give aspiring Big Data developers or hobbyists a kickstart and a boost of confidence in setting up a simple streaming application end to end (and hopefully to avoid many pitfalls I have encountered in the process).

## Technologies
Cloud platform used:
* [Amazon Web Services](https://aws.amazon.com/)

Technologies used:
* [Apache Kafka](https://kafka.apache.org)
* [Apache Spark and Spark Streaming](https://spark.apache.org/streaming/) 
* [Python](https://python.org)
* [Jupyter Notebook](http://jupyter.org)

## Credits
This work is not solely my own - various websites, tutorials, and individuals were helpful in my discovery process. They are as follows:
1. [Mining Twitter Data with Python (Part 1: Collecting data)](https://marcobonzanini.com/2015/03/02/mining-twitter-data-with-python-part-1/comment-page-1/) by Marco Bonzanini 
2. [Getting Started with Spark Streaming, Python, and Kafka](https://www.rittmanmead.com/blog/2017/01/getting-started-with-spark-streaming-with-python-and-kafka/) by Robin Moffatt
3. [Run Jupyter Notebook and JupyterHub on Amazon EMR](https://aws.amazon.com/blogs/big-data/running-jupyter-notebook-and-jupyterhub-on-amazon-emr/) by Tom Zeng
4. [Using Python 3.4 on EMR Spark Applications](https://aws.amazon.com/blogs/big-data/using-python-3-4-on-emr-spark-applications/) by Bruno Faria
5. [Professor Andrew Koh](https://sis.smu.edu.sg/master-it-business/faculty-and-staff/mitb-instructors/andrew-koh-tze-ki)

Other referenced work may appear in the pages of the guide.

## Contact
For any feedback or questions, you may contact me at this email address: 
<pre>chia.yongjian [at] gmail.com</pre>

Alternatively, you can raise an issue and I will look into it asap.