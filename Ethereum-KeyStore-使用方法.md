导出 Keystore
```
EthECKeyPair key = *;
KeyStoreFile light = KeyStore.createStandard("123456",key);
String keystore = light.toString();
```

导入 Keystore
```
KeyStoreFile keyStoreFile = KeyStoreFile.parse(keystore 字符串);
EthECKeyPair decrypt = KeyStore.decrypt("123456", keyStoreFile);
```