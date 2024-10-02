//Instalar SSSD
	sudo apt-get install realmd sssd sssd-tools samba-common krb5-user packagekit adcli
	
	Inserir o dominio DOMINIO.COM.BR

//Criar BKP do arquivo krb5.conf

	mv /etc/krb5.conf  /etc/krb5.conf.BKP

//Criar e Editar krb5.conf 
	
	sudo vi /etc/krb5.conf

//Inserir os dados abaixo substituindo a palavra DOMINIO.COM.BR
	
###### [libdefaults]
###### udp_preference_limit = 0
###### default_realm = DOMINIO.COM.BR
	
//Listar Dominio
	
	sudo realm discover DOMINIO.COM.BR

//Ingressar no dominio - substituir USUARIO_DO_AD e também substituir DOMINIO.COM.BR
	
	sudo realm join --user=USUARIO_DO_AD DOMINIO.COM.BR

//Criar Backup
	
	mv /etc/sssd/sssd.conf /etc/sssd/sssd.conf.BKP


//Criar e Editar sssd.conf

	vi /etc/sssd/sssd.conf
//Inserir as informações abaixo substituindo DOMINIO.COM.BR e NOME_DA_MAQUINA
###### [sssd]
###### domains = DOMINIO.COM.BR
###### config_file_version = 2
###### services = nss, pam

###### [domain/DOMINIO.COM.BR]
###### default_shell = /bin/bash
###### krb5_store_password_if_offline = True
###### cache_credentials = True
###### krb5_realm = DOMINIO.COM.BR
###### realmd_tags = manages-system joined-with-adcli
###### id_provider = ad
###### fallback_homedir = /home/%u@%d
###### ad_domain = DOMINIO.COM.BR
###### use_fully_qualified_names = True
###### ldap_id_mapping = True
###### access_provider = simple
###### simple_allow_groups = Domain Admins, NOME_DA_MAQUINA


//Validar permissão de acesso SSH
	
	sudo vi /etc/ssh/sshd_config
//Validar se a opção abaixo esta marcada como "YES"

UsePAM yes

//Dar permissão na pasta

	sudo chmod 600 /etc/sssd/sssd.conf

//Reiniciar Seriço sssd
	
	sudo systemctl restart sssd

//Habilitar Serviço sssd
	
	sudo systemctl enable sssd

