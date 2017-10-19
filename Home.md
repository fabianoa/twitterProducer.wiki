su kafka

klist -ket /etc/security/keytabs/kafka.service.keytab

kinit kafka/f321t018.prevnet@POC.HADOOP.PREVNET -k -t /etc/security/keytabs/kafka.service.keytab

./bin/kafka-topics.sh --zookeeper f321t003.prevnet:2181 --create --topic HelloKafka --partitions 1 --replication-factor 1

./bin/kafka-topics.sh --list --zookeeper f321t003.prevnet:2181


./bin/kafka-console-producer.sh --broker-list f321t018.prevnet:6667 --topic HelloKafka --security-protocol SASL_PLAINTEXT


./bin/kafka-console-consumer.sh  --bootstrap-server f321t018.prevnet:6667 --topic HelloKafka --from-beginning --security-protocol SASL_PLAINTEXT



java -Djava.security.auth.login.config=/usr/hdp/current/kafka-broker/conf/kafka-jaas.conf -Djava.security.krb5.conf=/etc/krb5.conf -Djavax.security.auth.useSubjectCredsOnly=true -cp "/usr/hdp/current/kafka-broker/libs/*":.  br.gov.dataprev.twitter.kafta.KafkaTwitterProducer


Referêcias:

https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.2/bk_security/content/configuring_storm_for_kerberos_using_ambari.html
