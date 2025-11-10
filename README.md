# postman2jmx
This repository converts Postman collections into JMeter-compatible JMX test plans. It automates the transformation process, preserving request details, variables, and test structure for performance testing.

### Note
- postman2jmx converter only converts the Postman V2+ exported files!

### Installation

postman2jmx requires Java8+ and Maven 3+.

- Clone or download the project.
```sh
$ git clone https://github.com/farhaanshareef/postman_to_jmeter_jmx.git
```
- Build the project.
```sh
$ cd postman2jmx
$ mvn package
```

### Usage

- After build, go to the Postman2Jmx folder. It is located under the target folder.
```sh
$ cd target/Postman2Jmx
```
- Then execute the following command to convert your postman json collection file to the jmx file.
```sh
$ java -jar Postman2Jmx.jar my_postman_collection.json my_jmx_file.jmx
```

