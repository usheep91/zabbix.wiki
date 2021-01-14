Welcome to the zabbix wiki!

# How to monitoring Linux Process

1. Download files
> git clone https://github.com/usheep91/zabbix.git



2. Move files
> mv zabbix/scripts/*.sh /etc/zabbix/scripts

> mv zabbix/zabbix_agentd.d/* /etc/zabbix/zabbix_agentd.d



3. Agent restart
> service zabbix-agent restart



4. Import xml file on zabbix-server
> import zbx_Linux_Process.xml on your zabbix-server



5. Create Regular Expressions for your monitoring service
> Administration->General->Regular expressions

> Name: Process for Linux Discovery

> Expressions: ex) ^(zabbix_agentd)($|[#][0-9])	[Result is TRUE]

> Please change the configuration for your service



Thank you





