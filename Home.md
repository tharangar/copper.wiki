

Welcome to the copper-base wiki!

Copper-base contains several main components.
- **Postfix** as MTA (Mail Transfer Agent) and works as the SMTP (Simple Mail Transfer Protocol) server.
- **Dovecot** as MDA (Mail Delivery Agent) and works as the IMAP (Internet Message Access Protocol) and POP (Post Office Protocol) server.
- **OpenLDAP** for user management.
- **RspamD** for spam filtering.
- **Rainloop** for webmail.


Postfix Configuration

- SSLDovecotConfiguration (https://wiki.dovecot.org/SSL/DovecotConfiguration)
  The most important SSL settings are (in conf.d/10-ssl.conf):
 - ssl = yes
   // Preferred permissions: root:root 0444
   ssl_cert = </etc/ssl/certs/dovecot.pem
   // Preferred permissions: root:root 0400
   ssl_key = </etc/ssl/private/dovecot.pem 
  


