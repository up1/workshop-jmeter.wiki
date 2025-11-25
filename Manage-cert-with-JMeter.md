# Manage cert with JMeter


## 1. Configure JMeter System Properties

### 1.1 system.properties
```
javax.net.ssl.keyStore=/path/to/your/keystore.jks
javax.net.ssl.keyStorePassword=your_keystore_password
```

### 1.2 Config in CLI (-D)
```
$jmeter -Djavax.net.ssl.keyStore=/path/to/your/keystore.jks -Djavax.net.ssl.keyStorePassword=your_keystore_password -n -t your_test_plan.jmx
```

## 2. Add Keystore Configuration Element
* Test Plan > Add > Config Element > [Keystore Configuration](https://jmeter.apache.org/usermanual/component_reference.html#Keystore_Configuration)