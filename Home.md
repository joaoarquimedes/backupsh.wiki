# BackupSH Linux

Este programa tem por objetivo realizar backups locais das aplicações e baco de dados, compactando, armazenando em um diretório local e posteriormente levando estes arquivos a um servidor remoto.

O procedimento para instalação é simples. Em um servidor linux, basta baixar o script e adicionar a rotina no cront do sistema operacional. Procedimento:
```
cd /opt/
git clone https://github.com/joaoarquimedes/backupsh.git

cp backupsh/backupsh.conf.dist backupsh/backupsh.conf
chown -R root. backupsh/
chmod 700 backupsh/
chmod 600 backupsh/*
chmod 700 backupsh/backupsh.sh
```

Editar e ajustar o arquivo (**backupsh.conf**) conforme as necessidades de cada servidor.
Depois de ajustar as configurações, executar o script e certificar de que não houve saída de erro.

Adicionar a rotina de backup no CRON (**/etc/crontab**)
```
# Backup
00 23   * * *   root   bash /opt/backupsh/backupsh.sh
```

Adicionar a rotina de rotação dos log's no sistema operacional (**/etc/logrotate.d/backupsh**).
```
/var/log/backupsh*.log {
   rotate 5
   weekly
   missingok
   notifempty
   copytruncate
   compress
}
```