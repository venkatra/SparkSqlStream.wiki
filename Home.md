**How to implement a custom spark sql streaming source, based of v2.3 ?**

Git Repo: [SparkSqlStream](https://github.com/venkatra/SparkSqlStream)

The "SparkSqlStream" is an example project meant to demonstrate as to how to implement custom spark sql structured streaming source. 
 This is based of the implementation code from  
 [spark v2.3](https://github.com/apache/spark/tree/v2.3.0/sql/core/src/main/scala/org/apache/spark/sql/execution/streaming). 
 
 The existing dstream based streaming source documentation exists here 
 [Using the custom receiver in a Spark Streaming application](https://spark.apache.org/docs/latest/streaming-custom-receivers.html).
 However this implementation is not same for structured sql streaming. As of this writing; i was not able to find a 
 clear cut documentation on how to implement a source for structured streaming. The only clue/lead I had to start with 
 was from the stackoverflow :
 
 [How to create a custom streaming data source?](https://stackoverflow.com/questions/47604184/how-to-create-a-custom-streaming-data-source)
 
 This example project is my take on deciphering the working of the source [TextSocketSource](https://github.com/apache/spark/blob/v2.3.0/sql/core/src/main/scala/org/apache/spark/sql/execution/streaming/socket.scala)
 using which I have implemented the following streaming sources
 * __**RandomAlphaStreamSource**__ : This generates a random set of alpha numeric characters and send the same via the stream. 
 This is a stripped down to the core implementation similar to "rate source".
 * __**MeetupRSVPStreamSource**__ : This is a simple implementation of the real time stream from [Meetup RSVP](https://www.meetup.com/meetup_api/docs/2/rsvps)
 

 _Note:_ 
 * These examples are not coded to be robust for production use-cases. They also do not cover all aspects of structured
 streaming (ex: recovery ,rollback). These, if needed, should be done by the implementor. 
 * This repo will not necessarily be maintained for future releases/versions of spark. Feel free to take it and 
 explore/enhance at your own will and needs.

# Implementing the source
## Source : RandomAlphaStreamSource
  The code for this is found in the implementation class _org.apache.spark.sql.execution.streaming.RandomAlphaStreamSource_. To start of ignore the fact that this class is an extension of _org.apache.spark.sql.execution.streaming.DontCareRecoveryStreamSourceBase_; i just abstracted some of the basic code to this base class _DontCareRecoveryStreamSourceBase_.

When implementing a Sql Stream source; you basically start of by extending _org.apache.spark.sql.execution.streaming.Source_ trait. The RandomAlphaStreamSource will be instantiated with the _SQLContext_ at run time. 

The 
### Initialization
There is no concept of a "initialize" method in the base class; it is left upon the implementation specific. Hence we declare a "initialize" method and invoke it in the class.

#### PUT THE INITIALIZE METHOD CALL IMAGE HERE ####

In the initialization you would  



 