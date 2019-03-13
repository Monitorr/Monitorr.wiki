last edited: 12 MAR 2019 by @seanvree



# Unraid installation using template

## Add custom template repository

Go to the Docker tab and scroll down to the bottom of the page.

Add The template below in the `Template repositories box`

https://github.com/Monitorr/Monitorr/tree/unraid/template

Click `Save`

![](https://github.com/gilbN/Nostromo/blob/master/Server/Docker/monitorr/template%20repo.png)


## Add the container

At the bottom of the Docker tab page click on `Add Container` and select the Monitorr template.

![](https://github.com/gilbN/Nostromo/blob/master/Server/Docker/monitorr/template.png)

* Set your `Host Port` (Has to be something else than 80 as unraid uses that)

* Set your `Host Path` for the configuration files.

Click `Apply`




### Unraid template:

```
<?xml version="1.0"?>
<Container>
	<TemplateURL>https://raw.githubusercontent.com/Monitorr/Monitorr/unraid/template/monitorr.xml</TemplateURL>
	<Name>monitorr</Name>
	<Repository>monitorr/monitorr</Repository>
	<Registry>https://hub.docker.com/r/monitorr/monitorr/~/dockerfile/</Registry>
	<Project>https://github.com/Monitorr/Monitorr/</Project>
	<Network>bridge</Network>
	<BindTime>true</BindTime>
	<Privileged>false</Privileged>
	<Support>https://github.com/Monitorr/Monitorr/issues/new</Support>
	<Description>Monitorr is a webfront to live display the status of any webapp or service[br][br]&#xD; &#xD; See full configuration instructions in the WiKi: https://github.com/Monitorr/Monitorr/wiki[br]&#xD; [br][br][b][u][span style='color: #E80000;']Configuration[/span][/u][/b][br]&#xD;
		[b]8700[/b] Port for Monitorr's webui [br]&#xD; [b]/app[/b] Location for storing configuration files[br]
	</Description>
	<Overview>Monitorr is a webfront to live display the status of any webapp or service[br][br]&#xD; &#xD; See full configuration instructions in the WiKi: https://github.com/Monitorr/Monitorr/wiki[br]&#xD; [br][br][b][u][span style='color: #E80000;']Configuration[/span][/u][/b][br]&#xD;
		[b]8700[/b] Port for Monitorr's webui [br]&#xD; [b]/app[/b] Location for storing configuration files[br] </Overview>
	<Category>Tools:</Category>
	<WebUI>http://[IP]:[PORT:80]</WebUI>
	<Icon>https://github.com/Monitorr/Monitorr/raw/master/assets/img/monitorr.png</Icon>
	<ExtraParams>--restart=on-failure</ExtraParams>
	<Networking>
		<Mode>bridge</Mode>
		<Publish>
			<Port>
				<HostPort>80</HostPort>
				<ContainerPort>80</ContainerPort>
				<Protocol>tcp</Protocol>
			</Port>s
		</Publish>
	</Networking>
	<Data>
		<Volume>
			<HostDir>/mnt/user/appdata/monitorr/</HostDir>
			<ContainerDir>/app</ContainerDir>
			<Mode>rw</Mode>
		</Volume>
	</Data>
	<Environment>
		<Variable>
			<Value>99</Value>
			<Name>PUID</Name>
			<Mode/>
		</Variable>
		<Variable>
			<Value>100</Value>
			<Name>PGID</Name>
			<Mode/>
		</Variable>
	</Environment>
</Container>
```