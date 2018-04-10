# source code

[hello world](https://github.com/chenghung/rabbitmq-learning/tree/master/hello-world)

# diagram & concept
![](https://www.rabbitmq.com/img/tutorials/python-one-overall.png)

* P: producer, 負責產生message, 傳送到queue
* C: consumer, 從queue取得message, 消耗message
* hello: queue name

## establish a connection
```js
const amqp = require('amqplib');

const host = 'amqp://localhost';
const conn = await amqp.connect(host);
```

## create a channel
```js
const ch = await conn.createChannel();
```

## assert queue existed
```js
const queue = await ch.assertQueue(q, { durable: false });
```

## Producer: send a message to queue
```js
const q = 'hello';

const content = JSON.stringify({ x: 1, y: 2 }); 
await ch.sendToQueue(q, new Buffer(content));

console.log('[x] Send', content);
setTimeout(async () => {
  await conn.close();
}, 500);

```

## Consumer: listen and process messages
```js
const q = 'hello';

const handler = (msg) => {
  const json = JSON.parse(msg.content.toString());
  console.log(" [x] Received %s", json.x, json.y);
};  
await ch.consume(q, handler);
```
