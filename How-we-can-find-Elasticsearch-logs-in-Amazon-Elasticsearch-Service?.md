Hi, I am trying to sync my data from MongoDB into Amazon [Elasticsearch](https://mindmajix.com/elasticsearch) Service using mongoosastic For some reason, sync is not happening as expected.

I do not see any error from the mongoosastic plugin. Not sure what is failing in AWS Elasticsearch service

Is there any way to get Elasticsearch logs in Amazon Elasticsearch Service?

`elasticsearch = require('elasticsearch');

this.es_connection = new elasticsearch.Client("Amazon Elasticsearch Service address");
return this.es_connection.ping({
  requestTimeout: 30000,
  hello: 'elasticsearch'
}, function(error) {
  if (error) {
    console.error('elasticsearch cluster is down!' + JSON.stringify(error));
  } else {
    logger.info('All is well in elasticsearch');
  }
});`

Thanks.