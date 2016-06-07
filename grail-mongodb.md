####1.首先在项目的 /grails/conf/BuildConfig.groovy文件中加入一下代码，引入插件：
`plugins {`

    compile ':mongodb:3.0.3'//mongodb的版本，这里以3.0.3为例

`}`

*如果我们需要使用mongodb，需要先把plugins的Hibernate的配置先去掉。当然也可以在domain的代码中指定。

####2.然后在项目的 /grails/conf/BuildConfig.groovy文件中加入一下代码，引入插件：

`environments {
    development {
        grails {
            mongo {
                //replicaSet = ["s81:27017", "s82:27017", "s85:27017"]
                host = "localhost"
                databaseName = "test"
                username = "tpx"
                password = "tpx"
                options {
                    autoConnectRetry = true
                    connectTimeout = 10000
                    slaveOk = true
                }
            }
        }
    }
    test {
        grails {
            mongo {
                //replicaSet = ["s81:27017", "s82:27017", "s85:27017"]
                host = "localhost"
                databaseName = "test"
                username = "tpx"
                password = "tpx"
                options {
                    autoConnectRetry = true
                    connectTimeout = 10000
                    slaveOk = true
                }
            }
        }
    }
    production {
        grails {
            mongo {
                //replicaSet = ["s81:27017", "s82:27017", "s85:27017"]
                host = "test-mongo1.kingsilk.net"
                databaseName = "test"
                username = "test"
                password = "test"
                options {
                    autoConnectRetry = true
                    connectTimeout = 10000
                    slaveOk = true
                }
            }
        }
    }
}`