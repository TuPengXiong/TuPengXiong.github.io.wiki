# 测试代码
```
package tpx.rabbitmq;

import java.util.HashMap;
import java.util.Map;

import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.core.Queue;
import org.springframework.amqp.core.TopicExchange;
import org.springframework.amqp.rabbit.connection.CachingConnectionFactory;
import org.springframework.amqp.rabbit.connection.CachingConnectionFactory.CacheMode;
import org.springframework.amqp.rabbit.connection.ChannelListener;
import org.springframework.amqp.rabbit.connection.Connection;
import org.springframework.amqp.rabbit.connection.ConnectionFactory;
import org.springframework.amqp.rabbit.connection.ConnectionListener;
import org.springframework.amqp.rabbit.connection.SimpleRoutingConnectionFactory;
import org.springframework.amqp.rabbit.core.RabbitAdmin;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.amqp.rabbit.core.RabbitTemplate.ConfirmCallback;
import org.springframework.amqp.rabbit.core.RabbitTemplate.ReturnCallback;
import org.springframework.amqp.rabbit.listener.SimpleMessageListenerContainer;
import org.springframework.amqp.rabbit.listener.adapter.MessageListenerAdapter;
import org.springframework.amqp.rabbit.support.CorrelationData;
import org.springframework.retry.backoff.ExponentialBackOffPolicy;
import org.springframework.retry.support.RetryTemplate;

import com.rabbitmq.client.Channel;

public class CachingConnectionFactoryDemo {

	public static void main(String[] args) throws InterruptedException {

		CachingConnectionFactory connectionFactory = new CachingConnectionFactory(
				"192.168.0.12", 380);
		connectionFactory.setUsername("guest");
		connectionFactory.setPassword("guest");
		// 缓存模式
		connectionFactory.setCacheMode(CacheMode.CHANNEL);
		// 当前允许空闲的最大通道数目
		connectionFactory.setChannelCacheSize(50);
		// 当前允许空闲的最大连接数目
		connectionFactory.setConnectionCacheSize(50);
		connectionFactory.setVirtualHost("/");
		// 确认和返回消息可通过分别设置 CachingConnectionFactory 的 publisherConfirms 和
		// publisherReturns 属性为ture来完成.
		connectionFactory.setPublisherReturns(true);
		connectionFactory.setPublisherConfirms(true);
		// channel监听
		connectionFactory.addChannelListener(new ChannelListener() {
			public void onCreate(Channel channel, boolean transactional) {
				// TODO Auto-generated method stub
				/*
				 * System.out.println("channel Created:" +
				 * channel.getChannelNumber());
				 */
			}
		});
		// connection监听
		connectionFactory.addConnectionListener(new ConnectionListener() {
			public void onCreate(Connection connection) {
				// TODO Auto-generated method stub
				System.out.println("Connection Created:"
						+ connection.getLocalPort());
			}

			public void onClose(Connection connection) {
				// TODO Auto-generated method stub
				System.out.println("Connection onClose:"
						+ connection.getLocalPort());
			}
		});

		/**
		 * 申明exchange queue routingKey
		 **/
		RabbitAdmin admin = new RabbitAdmin(connectionFactory);
		Queue queue = new Queue("spring");
		admin.declareQueue(queue);
		TopicExchange exchange = new TopicExchange("amq.topic", true, false);
		admin.declareExchange(exchange);
		admin.declareBinding(BindingBuilder.bind(queue).to(exchange)
				.with("World"));

		/**
		 * 消息监听
		 */
		SimpleMessageListenerContainer container = new SimpleMessageListenerContainer();
		container.setConnectionFactory(connectionFactory);
		// 开启事务
		container.setChannelTransacted(true);
		// 不会自动创建 --默认是自动创建
		// container.setAutoDeclare(false);
		// 设置当前的消费者
		container.setConcurrentConsumers(1);
		// 添加绑定的队列
		container.addQueueNames("	java", "mqtt-subscription-clientIdqos0",
				"public", "test");
		// 添加消息监听
		container.setMessageListener(new ExampleListener());
		// 开始监听
		container.start();

		// 断开链接重新获取链接
		RabbitTemplate rabbitTemplate = new RabbitTemplate(
				container.getConnectionFactory());

		RetryTemplate retryTemplate = new RetryTemplate();
		ExponentialBackOffPolicy backOffPolicy = new ExponentialBackOffPolicy();
		// 重新实例化 延迟时间
		backOffPolicy.setInitialInterval(500);

		backOffPolicy.setMultiplier(10.0);
		// 做多延迟时间 10s
		backOffPolicy.setMaxInterval(10000);

		retryTemplate.setBackOffPolicy(backOffPolicy);
		rabbitTemplate.setRetryTemplate(retryTemplate);
		/**
		 * 只可以有一个 接受到消息回调
		 */
		rabbitTemplate.setReturnCallback(new ReturnCallback() {

			public void returnedMessage(Message message, int replyCode,
					String replyText, String exchange, String routingKey) {
				// TODO Auto-generated method stub
				System.out.println("setReturnCallback:"
						+ new String(message.getBody()));
			}
		});

		/**
		 * 只可以有一个 发布消息回调
		 */
		rabbitTemplate.setConfirmCallback(new ConfirmCallback() {

			public void confirm(CorrelationData correlationData, boolean ack,
					String cause) {
				// TODO Auto-generated method stub
				System.out.println("setConfirmCallback"
						+ correlationData.toString());
			}
		});

		int count = 3;
		// 发送信息
		for (int i = 0; i < count; i++) {
			String msg = "Hello World " + i;
			Object reply = rabbitTemplate.convertSendAndReceive("amq.topic",
					"World", msg.getBytes());

			// convertAndSend
			rabbitTemplate.convertAndSend("111");
		}

		int flag = 0;
		while (flag < count) {
			Object msg = rabbitTemplate.receiveAndConvert("spring");
			if (msg == null) {
				Thread.sleep(1000);
			} else {
				System.out.println("receiveAndConvert:"
						+ new String((byte[]) msg));
			}
			flag++;
		}
		// 关闭链接
		connectionFactory.destroy();

	}

	public static void SimpleRoutingConnectionFactory() {
		SimpleRoutingConnectionFactory connectionFactory = new SimpleRoutingConnectionFactory();
		Map<Object, ConnectionFactory> targetConnectionFactories = new HashMap<Object, ConnectionFactory>();
		targetConnectionFactories.put("192.168.0.12",
				new CachingConnectionFactory("192.168.0.12", 5672));
		connectionFactory
				.setTargetConnectionFactories(targetConnectionFactories);

		final RabbitTemplate rabbitTemplate = new RabbitTemplate(
				connectionFactory);
		RetryTemplate retryTemplate = new RetryTemplate();
		ExponentialBackOffPolicy backOffPolicy = new ExponentialBackOffPolicy();
		backOffPolicy.setInitialInterval(500);
		backOffPolicy.setMultiplier(10.0);
		backOffPolicy.setMaxInterval(10000);
		retryTemplate.setBackOffPolicy(backOffPolicy);
		rabbitTemplate.setRetryTemplate(retryTemplate);

	}

	static class ExampleListener extends MessageListenerAdapter {

		public void onMessage(Message message) {
			System.out.println("received: " + message);
		}
	}
}

```