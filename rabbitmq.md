# rabbitmq 

[rabbitmq-流程](rabbitmq-流程)

# docker 安装
* yum 更新

```
 sudo yum update
```

* Add the yum repo 
```
sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF
```

* Install the Docker package 
```
sudo yum install docker-engine
```

*  启动 docker service.
```
sudo systemctl enable docker.service
```
*  启动 docker 
```
sudo systemctl start docker
```

# docker rabbitmq mqtt 服务 

```
# 下载 rabbitmq 镜像 端口映射 fork 运行
docker run -itd -p 8883:8883 -p 1883:1883 -p 5617:5671 -p 5672:5672 -p 15672:15672 -p 15675:15675 -p 4369:4369 -p 25672:25672 docker.io/rabbitmq
```

* docker ps 
```
1b7b52b7fb40        docker.io/rabbitmq   "docker-entrypoint.sh"   2 minutes ago       Up 2 minutes        0.0.0.0:1883->1883/tcp, 0.0.0.0:4369->4369/tcp, 0.0.0.0:5672->5672/tcp, 0.0.0.0:8883->8883/tcp, 0.0.0.0:25672->25672/tcp, 0.0.0.0:5617->5671/tcp  ... sad_kare
```

* 加载rabbitmq的mqtt插件 1b7b52b7fb40 为容器id  默认端口号为 1883 ssl:8883
```
docker exec -it  1b7b52b7fb40 rabbitmq-plugins enable rabbitmq_mqtt
```

* 加载rabbitmq的rabbitmq_management插件 1b7b52b7fb40 为容器id 默认端口号为 15672
```
docker exec -it  1b7b52b7fb40 rabbitmq-plugins enable rabbitmq_management
```
* 加载 rabbitmq_web_mqtt 插件 js webSocket使用 默认端口 15675

 1. 由于rabbitmq_web_mqtt 插件 在rabbitmq中不存在，我们需要手动将其资源添加到 
    rabbitmq_server-version/plugins (depending on where it was installed) 的位置
    
 1. 在docker中进入相应的容器
```
docker exec -it  1b7b52b7fb40 /bin/bash
cd  /usr/lib/rabbitmq/lib/rabbitmq_server-3.6.5/plugins

插件的下载地址：https://bintray.com/rabbitmq/community-plugins/rabbitmq_web_mqtt/v3.6.x#files

apt-get update

apt-get install wget

下载 插件 
wget https://bintray.com/rabbitmq/community-plugins/download_file?file_path=rabbitmq_web_mqtt-3.6.x-14dae543.ez
如果下载的文件名不是 rabbitmq_web_mqtt-3.6.x-14dae543.ez 将其改名为 rabbitmq_web_mqtt-3.6.x-14dae543.ez

下载完成之后 ctrl + c /  ctrl + d退出

保存刚才在容器中的操作 并将tag值设为 rabbitmq
docker commit 1b7b52b7fb40 rabbitmq

杀掉容器 进程 防止端口冲突
docker kill 1b7b52b7fb40

启动 rabbitmq（commit的tag值） 而不是 docker.io/rabbitmq
docker run -itd -p 8883:8883 -p 1883:1883 -p 5617:5671 -p 5672:5672 -p 15672:15672 -p 15675:15675 -p 4369:4369 -p 25672:25672 rabbitmq

找到启动的容器id
docker ps 
# 假设 容器id为 7a189affa24c 查看插件列表
docker exec -it 7a189affa24c rabbitmq-plugins list

# 假设 容器id为 7a189affa24 启用 rabbitmq_web_mqt插件
docker exec -it 7a189affa24c rabbitmq-plugins enable rabbitmq_web_mqtt

```



* [installing-plugins](http://www.rabbitmq.com/installing-plugins.html)

#访问 rabbitmq 管理
http:localhost:15672
用户名：密码 guest:guest


# java client 使用 eclipse.paho 测试

* jar 包依赖
```
<dependency>
 <groupId>org.eclipse.paho</groupId>
 <artifactId>org.eclipse.paho.client.mqttv3</artifactId>
 <version>1.1.0</version>
</dependency>
```

# 测试代码

```
package tpx.rabbitmq;

import org.eclipse.paho.client.mqttv3.IMqttDeliveryToken;
import org.eclipse.paho.client.mqttv3.MqttCallback;
import org.eclipse.paho.client.mqttv3.MqttClient;
import org.eclipse.paho.client.mqttv3.MqttConnectOptions;
import org.eclipse.paho.client.mqttv3.MqttException;
import org.eclipse.paho.client.mqttv3.MqttMessage;
import org.eclipse.paho.client.mqttv3.persist.MemoryPersistence;

/**
 * 发布
 * 
 * @author tpx
 *
 */
public class RabbitMQMqttPaho {

	// paho -> RabbotMQ Server
	public static void main(String[] args) {

		String topic = "World";
		String content = "Message from RabbitMQMqttPaho";
		int qos = 0;
		// String broker = "tcp://test13.kingsilk.xyz:1883";
		String broker = "tcp://test13.kingsilk.xyz:1883";
		String clientId = "tpx";
		MemoryPersistence persistence = new MemoryPersistence();

		try {
			MqttClient sampleClient = new MqttClient(broker, clientId,
					persistence);
			MqttConnectOptions connOpts = new MqttConnectOptions();
			connOpts.setCleanSession(true);
			System.out.println("Connecting to broker: " + broker);
			sampleClient.connect(connOpts);
			System.out.println("Connected");
			System.out.println("Publishing message: " + content);

			// 发送100次
			for (int i = 0; i < 1; i++) {
				MqttMessage message = new MqttMessage((content + i).getBytes());
				message.setQos(qos);
				
				//发布消息
				sampleClient.publish(topic, message);
				System.out.println("Message published");
			}

			//订阅
			sampleClient.subscribe("World");

			sampleClient.setCallback(new MqttCallback() {
				public void messageArrived(String topic, MqttMessage message)
						throws Exception {
					System.out.println(message.getId() + topic);
					System.out.println("messageArrived:"
							+ new String(message.getPayload()));
					System.out.println(message.isRetained());
					// TODO 最多接收50条消息，然后 System.exit() , 模拟程序异常终止，
					// 并再次开启，判断是否接收到剩下的50条消息

				}

				public void deliveryComplete(IMqttDeliveryToken token) {
					System.out.println("deliveryComplete:"
							+ token.getMessageId());
				}

				public void connectionLost(Throwable cause) {
					System.out.println("connectionLost:" + cause);
				}
			});
			// sampleClient.disconnect();
			// System.out.println("Disconnected");
			// System.exit(0);
		} catch (MqttException me) {
			System.out.println("reason " + me.getReasonCode());
			System.out.println("msg " + me.getMessage());
			System.out.println("loc " + me.getLocalizedMessage());
			System.out.println("cause " + me.getCause());
			System.out.println("excep " + me);
			me.printStackTrace();
		}
	}
}
```

* docker的用户
```
sudo docker exec -it 1a90547000a8 rabbitmqctl -n  rabbit@1a90547000a8 list_users
```

# 测试 rabbitmq_web_mqtt 使用 eclipse paho-mqtt/1.0.1/mqttws31.js
```
<!doctype html>
<html>
<head>
    <title>rabbitmq_web_mqtt test</title>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=0, minimum-scale=1.0, maximum-scale=1.0">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black">
    <meta name="format-detection" content="telephone=no">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/paho-mqtt/1.0.1/mqttws31.js" type="text/javascript"></script>
</head>

<body layout ng-cloak>
<script>

    // Create a client instance
    client = new Paho.MQTT.Client("192.168.0.13", 15675, "/ws","clientId");

    // set callback handlers
    client.onConnectionLost = onConnectionLost;
    client.onMessageArrived = onMessageArrived;

    // connect the client
    client.connect({onSuccess:onConnect});


    // called when the client connects
    function onConnect() {
        // Once a connection has been made, make a subscription and send a message.
        console.log("onConnect");
        client.subscribe("World");
        message = new Paho.MQTT.Message("Hello");
        message.destinationName = "World";
        client.send(message);
    }

    // called when the client loses its connection
    function onConnectionLost(responseObject) {
        if (responseObject.errorCode !== 0) {
            console.log("onConnectionLost:"+responseObject.errorMessage);
        }
    }

    // called when a message arrives
    function onMessageArrived(message) {
        console.log("onMessageArrived:"+message.payloadString);
    }
</script>
</body>
</html>
```
