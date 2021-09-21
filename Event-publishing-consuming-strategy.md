Option 1-

One queue by domain event


https://www.cloudamqp.com/blog/part1-rabbitmq-best-practice.html

https://thepracticaldeveloper.com/produce-and-consume-json-messages-with-spring-boot-amqp/

content_type  --  application/json
content_encoding -- utf-8
priority -- 0

payload -- {"data":{"occurred_on":"2021-05-17","attributes":{"id":"a39c33b6-b565-11eb-8529-0242ac130011"},"id":"172ebe52-f1f5-4675-bf28-9a579f8dee5b","type":"training_created"},"meta":{}}