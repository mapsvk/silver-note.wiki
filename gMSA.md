- Создать группу в AD GROUP_SERVERS
- Добавить нужные сервера в группу GROUP_SERVERS
- на контроллере домена выполнить
  ```
  Add-KdsRootKey –EffectiveTime ((get-date).addhours(-10))
  ```

  ```
  New-ADServiceAccount name_services -DNSHostName dnsname.doamin-name.local –PrincipalsAllowedToRetrieveManagedPassword GROUP_SERVERS
  ```

- Установить УЗ на серверах из группы GROUP_SERVERS
  ```
  Install-ADServiceAccount -Identity name_services
  ```

- Протестировать добавленную УЗ
  ```
  Test-ADServiceAccount name_services
  ```

#### Использовние:

domain-name.local\name_services$

Знак доллара в конце обязателен

УЗ можно найти через поиск

Без пароля
