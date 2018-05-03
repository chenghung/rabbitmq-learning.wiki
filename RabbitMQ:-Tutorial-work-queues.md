
# source code

[hello world](https://github.com/chenghung/rabbitmq-learning/tree/master/work-queues)


# diagram & concept

![](https://www.rabbitmq.com/img/tutorials/python-two.png)


## consumer ack if message is processed

```javascript
  const handler = async (msg) => {
    const json = JSON.parse(msg.content.toString());
    console.log(" [x] Received %s", json.x, json.y);
    await ch.ack(msg);
  };
  await ch.consume(q, handler);
```