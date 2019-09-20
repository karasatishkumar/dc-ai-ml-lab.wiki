We will be using spark 2.x to count words present in a text file. This is a simple project to demonstrate the distributed computing using Apache Spark. To ease the development and execution of the project, we will make use of docker to simulate the distributed computing ecosystem.

Before we start let's make sure we have the following prerequisites in place
* Java 8
* Maven 3.5
* Docker
* I use IntelliJ IDEA, you can use any other IDE
    
We will be using Maven to create a sample project for the demonstration. To create the project, execute the following command in a directory that you will use as workspace

    mvn archetype:generate -DgroupId=org.ns2.spark -DartifactId=sample-spark-wordcount -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

### POM

    <project xmlns="http://maven.apache.org/POM/4.0.0"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
        <modelVersion>4.0.0</modelVersion>
        <groupId>org.ns2.spark</groupId>
        <artifactId>sample-spark-wordcount</artifactId>
        <packaging>jar</packaging>
        <version>1.0-SNAPSHOT</version>
        <name>sample-spark-wordcount</name>
        <url>http://maven.apache.org</url>
        <dependencies>
            <!-- Import Spark -->
            <dependency>
                <groupId>org.apache.spark</groupId>
                <artifactId>spark-core_2.12</artifactId>
                <version>2.4.4</version>
            </dependency>
    
            <dependency>
                <groupId>org.apache.spark</groupId>
                <artifactId>spark-sql_2.12</artifactId>
                <version>2.4.4</version>
            </dependency>
    
            <dependency>
                <groupId>junit</groupId>
                <artifactId>junit</artifactId>
                <version>4.11</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    
        <build>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>2.0.2</version>
                    <configuration>
                        <source>1.8</source>
                        <target>1.8</target>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    </project>

### Creating an Input File    

As we’re going to create a Word Counter program, we will create a sample input file for our project in the root directory of our project with name `input.txt`. Put any content inside it, we use the following text:

    i am satish and i am working as developer
    in abc abc is a ced company and myra work
    with me we we both play cricket and cricket is a
    good game
    
    myra is studing in school

### Creating the WordCounter

    package org.ns2.spark;
    
    import org.apache.spark.api.java.function.FlatMapFunction;
    import org.apache.spark.sql.Dataset;
    import org.apache.spark.sql.Encoders;
    import org.apache.spark.sql.Row;
    import org.apache.spark.sql.SparkSession;
    
    import java.util.Arrays;
    import java.util.regex.Pattern;
    
    public class WordCounter
    {
        private static final Pattern SPACE = Pattern.compile(" ");
    
        public static void main (String[] args)
        {
            if (args.length < 1) {
                System.err.println("Usage: JavaWordCount <file>");
                System.exit(1);
            }
            SparkSession spark = SparkSession.builder().appName(WordCounter.class.getSimpleName()).master(
                "spark://master:7077").getOrCreate();
            Dataset<String> df = spark.read().textFile(args[0]);
            FlatMapFunction<String, String> wordsExtractFunction = (line) -> {
                String lowerCaseLine = line.toLowerCase();
                return Arrays.asList(lowerCaseLine.split(" ")).iterator();
            };
            Dataset<String> words = df.flatMap(wordsExtractFunction, Encoders.STRING());
            Dataset<Row> countDS = words.groupBy("value").count();
            countDS.show(50, 0, false);
        }
    }

### Docker Compose

We have taken one master, two worker and one driver container for running our example. 

    version: "2.2"
    services:
      master:
        image: gettyimages/spark
        container_name: spark-master
        command: bin/spark-class org.apache.spark.deploy.master.Master -h master
        hostname: master
        environment:
          MASTER: spark://master:7077
          SPARK_CONF_DIR: /conf
          SPARK_PUBLIC_DNS: localhost
        expose:
          - 7001
          - 7002
          - 7003
          - 7004
          - 7005
          - 7077
          - 6066
        ports:
          - 4040:4040
          - 6066:6066
          - 7077:7077
          - 8082:8080
        volumes:
          - ./conf/master:/conf
          - ./data:/tmp/data
    
      worker-1:
        image: gettyimages/spark
        container_name: spark-worker-1
        command: bin/spark-class org.apache.spark.deploy.worker.Worker spark://master:7077
        hostname: worker
        environment:
          SPARK_CONF_DIR: /conf
          SPARK_WORKER_CORES: 2
          SPARK_WORKER_MEMORY: 1g
          SPARK_WORKER_PORT: 8883
          SPARK_WORKER_WEBUI_PORT: 8083
          SPARK_PUBLIC_DNS: localhost
        links:
          - master
        expose:
          - 7012
          - 7013
          - 7014
          - 7015
          - 8881
        ports:
          - 8083:8083
        volumes:
          - ./conf/worker:/conf
          - ./data:/tmp/data
          - ./input.txt:/app/input.txt
        depends_on:
          - master
    
      worker-2:
        image: gettyimages/spark
        container_name: spark-worker-2
        command: bin/spark-class org.apache.spark.deploy.worker.Worker spark://master:7077
        hostname: worker
        environment:
          SPARK_CONF_DIR: /conf
          SPARK_WORKER_CORES: 2
          SPARK_WORKER_MEMORY: 1g
          SPARK_WORKER_PORT: 8884
          SPARK_WORKER_WEBUI_PORT: 8084
          SPARK_PUBLIC_DNS: localhost
        links:
          - master
        expose:
          - 7012
          - 7013
          - 7014
          - 7015
          - 8881
        ports:
          - 8084:8084
        volumes:
          - ./conf/worker:/conf
          - ./data:/tmp/data
          - ./input.txt:/app/input.txt
        depends_on:
          - master
    
      submit:
        image: gettyimages/spark
        container_name: spark-submit
        command: /app/run.sh
        hostname: submit
        environment:
          SPARK_CONF_DIR: /conf
          SPARK_PUBLIC_DNS: localhost
        links:
          - master
        expose:
          - 7012
          - 7013
          - 7014
          - 7015
          - 8881
        ports:
          - 8085:8085
        volumes:
          - ./input.txt:/app/input.txt
          - ./target/sample-spark-wordcount-1.0-SNAPSHOT.jar:/app/sample-spark-wordcount-1.0-SNAPSHOT.jar
          - ./run.sh:/app/run.sh
        depends_on:
          - master
          
### Supporting Scripts 
We will be using the run.sh to submit our task to spack.
  
###### run.sh 

    #!/bin/bash
    
    
    echo '#################################';
    echo '# RUNNING THE SPARK APPLICATION #';
    echo '#################################';
    
    cd /app
    
    chmod 777 *
    
    /usr/spark-2.4.1/bin/spark-submit --class org.ns2.spark.WordCounter --master spark://master:7077 sample-spark-wordcount-1.0-SNAPSHOT.jar input.txt
    

### Running the example

    docker-compose up

### Removing Containers

    docker-compose down
    
### Output
    spark-submit | +---------+-----+
    spark-submit | |value    |count|
    spark-submit | +---------+-----+
    spark-submit | |developer|1    |
    spark-submit | |cricket  |2    |
    spark-submit | |in       |2    |
    spark-submit | |with     |1    |
    spark-submit | |ced      |1    |
    spark-submit | |both     |1    |
    spark-submit | |myra     |2    |
    spark-submit | |me       |1    |
    spark-submit | |school   |1    |
    spark-submit | |studing  |1    |
    spark-submit | |is       |3    |
    spark-submit | |work     |1    |
    spark-submit | |i        |2    |
    spark-submit | |and      |3    |
    spark-submit | |abc      |2    |
    spark-submit | |company  |1    |
    spark-submit | |working  |1    |
    spark-submit | |good     |1    |
    spark-submit | |a        |2    |
    spark-submit | |satish   |1    |
    spark-submit | |as       |1    |
    spark-submit | |         |1    |
    spark-submit | |am       |2    |
    spark-submit | |play     |1    |
    spark-submit | |game     |1    |
    spark-submit | |we       |2    |
    spark-submit | +---------+-----+

### Source
Working code is at [sample-spark-wordcount](https://github.com/karasatishkumar/dc-ai-ml-lab/tree/master/sample-spark-wordcount)