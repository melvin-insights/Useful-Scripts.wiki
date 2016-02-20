Install Java
------------
	sudo apt-add-repository ppa:webupd8team/java
	sudo apt-get update
	sudo apt-get install oracle-java7-installer

Install Scala
-------------
	sudo mkdir /usr/local/src/scala
	sudo tar -xvf scala-2.11.7.tgz -C /usr/local/src/scala/
	nano .bashrc
	export SCALA_HOME=/usr/local/src/scala/scala-2.­11.7
	export PATH=$SCALA_HOME/bin:$PATH
	. .bashrc

Install Git
-----------
	sudo apt-get install git

Build Spark
-----------
	tar -xvf spark-1.4.1.tgz
	sbt/sbt assembly
