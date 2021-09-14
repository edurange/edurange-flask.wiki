# Created Metasploitable Dev Page

---

The guide for Metasploitable 2 can be found [here](https://github.com/edurange/edurange-flask/blob/master/edurange_refactored/templates/tutorials/Metasploitable/Metasploitable.md).

---

## predrafted steps and questions
### Learning objectives: students will be able to
   - scan a target to find vulnerabilities
   - use the metasploit console to evaluate vulerabilities
   - use the metasploit console to exploit vulnerabilities
### steps:
   - find the vulnerabilities
      - give them a target to scan
      - get the student to recognize which ports are vulnerable and which are not?

   - exploit vulnerabilities using metasploit
      - msfconsole
      - help
      - search [vuln]
      - use [exploit path]
      - options
      - set [option] [value]
      - exploit
      - back

   - learn how the vulnerabilities can be removed (?)


### questions:
   - how do we let students know which ports / services to try and exploit and which to ignore?
   - mh.splt sometimes has multiple exploits for certain services, how do we guide students to the intended exploit? 
   - should we guide students to one exploit for a service or should we expand the exercise to use all exploits for a given service?
   - how does one learn which exploits are which in the first place?

---

### suggested nmap scans

SERVICE/VERSION DETECTION:
  `-sV`: Probe open ports to determine service/version info
  `--version-intensity <level>`: Set from 0 (light) to 9 (try all probes)


`--version-trace` (Trace version scan activity)
           This causes Nmap to print out extensive debugging info about what
           version scanning is doing. It is a subset of what you get with
           `--packet-trace`.


`--version-intensity` intensity (Set version scan intensity)
           When performing a version scan (`-sV`), Nmap sends a series of
           probes, each of which is assigned a rarity value between one and
           nine. The lower-numbered probes are effective against a wide
           variety of common services, while the higher-numbered ones are
           rarely useful. The intensity level specifies which probes should
           be applied. The higher the number, the more likely it is the

---
### potential walkthrough guides for reference:
https://www.hackingarticles.in/comprehensive-guide-on-metasploitable-2/

https://metaspolitable2.wordpress.com/2017/10/06/first-blog-post/

https://matrixlabsblog.wordpress.com/2019/04/02/metasploitable-2-full-walkthrough/

https://bluestarcyber.com/metasploitable-two-my-walkthrough/

---
---

### Metasploitable 2 Services

| Port  | Service      | Identified          |
|-------|--------------|---------------------|
|   21  | ftp          | vsftpd              |
|       |              |                     |
|   22  | ssh          |                     |
|   23  | telnet       |                     |
|   25  | smtp         |                     |
|   53  | domain       |                     |
|   80  | http         |                     |
|  111  | rpcbind      |                     |
|       |              |                     |
|  139  | netbios-ssn  | samba               |
|  445  | microsoft-ds | samba               |
|       |              |                     |
|  512  | exec         | r services          |
|  513  | login        | r services          |
|  514  | shell        | r services          |
|       |              |                     |
| 1099  | rmiregistry  |                     |
|       |              |                     |
| 1524  | ingreslock   |                     |
|       |              |                     |
| 2049  | nfs          | network file system |
|       |              |                     |
| 2121  | ccproxy-ftp  | ccproxy ftp server  |
|       |              |                     |
| 3306  | mysql        |                     |
|       |              |                     |
| 3632  | distccd      |                     |
|       |              |                     |
| 5432  | postgresql   |                     |
|       |              |                     |
| 5900  | vnc          |                     |
| 6000  | X11          |                     |
|       |              |                     |
| 6667  | irc          | unrealircd          |
|       |              |                     |
| 6697  | unknown      |                     |
| 8009  | ajp13        |                     |
| 8180  | unknown      |                     |
| 8787  | unknown      |                     |
| 39292 | unknown      |                     |
| 43729 | unknown      |                     |
| 44813 | unknown      |                     |
| 55852 | unknown      |                     |

---

### Metasploitable 3 Services

| Port | Service     | Identified            | Path        |
|------|-------------|-----------------------|-------------|
|   21 | ftp         | proftpd               | /etc/init.d |
|   22 | ssh         | openssh               | /etc/init.d |
|   80 | http        | apache 2              | /etc/init.d |
|   80 | http ?      | drupal                |             |
|   80 | http ?      | phpmyadmin            |             |
|  445 | netbios-ssn | samba                 | /etc/init.d |
|  631 | ipp         | cups                  | /etc/init.d |
| 3000 | ppp         | user-level ppp daemon | /etc/init.d |
| 3306 | mysql       | mysql                 | /etc/init.d |
| 3500 | http        | webrick               |             |
| 6697 | irc         | unrealircd            | /etc/init.d |
| 8080 | http ?      | apache continuum      |             |
| 8181 | http        | webrick               |             |

#### Possible Service Paths:

- Drupal:
    - /var/www/html/drupal
    - /var/lib/mysql-default/drupal

- phpMyAdmin:
    - /var/www/html/phpmyadmin
    - /usr/local/php
    - /usr/local/lib/php
    - /usr/local/include/php
    - /usr/local/bin/php
    - /var/www/html/drupal/modules/php

- WEBrick:
    - /usr/lib/ruby/1.9.1/webrick
    - /usr/lib/ruby/2.3.0/webrick
    - /opt/chef/embedded/lib/ruby/2.4.0/webrick

- Apache Continuum:
    - /etc/init.d
    - /opt/apache_continuum/apache-continuum-1.4.2/bin/continuum

---
