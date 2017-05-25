This project is our clone of the lucene-solr project in GitHub.

We use it to apply the XJoin patch. The result of this is in the `krugle/xjoin-5.3.2` branch.

The steps I followed to create this were:

1. `cd ~/git`
1. `git clone https://github.com/krugle2/lucene-solr.git lucene-solr-xjoin`
1. `cd lucene-solr-xjoin`
1. `git checkout releases/lucene-solr/5.3.2`
1. `git checkout -b krugle/xjoin-5.3.2`
1. Download the [5.3.2 XJoin patch](https://issues.apache.org/jira/secure/attachment/12789951/SOLR-7341.patch-5.3.2) from the [SOLR-7341](https://issues.apache.org/jira/browse/SOLR-7341) issue.
1. `patch -p1 < ~/Downloads/SOLR-7341.patch-5.3.2`
1. `git commit -am "Apply XJoin patch"`
1. `git push origin krugle/xjoin-5.3.2`

At this point you can run `ant jar`, and it will build everything, including the `solr/build/contrib/solr-xjoin/solr-xjoin-5.3.2-SNAPSHOT.jar`.