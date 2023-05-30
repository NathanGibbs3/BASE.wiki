# ACID: Database (v100-103) ER diagram
---
![ACID: Database (v100-103) ER diagram](https://github.com/NathanGibbs3/BASE/blob/master/docs/legacy/db_schema_v102.jpg)

Snort (and other devices) log to database with the following schema:

<P>
<CENTER>
<B>Snort 1.8 (DB v100-103) and ACID 0.9.6b10 Database ER diagram</B><BR>
<IMG SRC="[db_schema_v102.jpg](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/db_schema_v102.jpg)">
</CENTER>

<P>
<table WIDTH="100%" BORDER=1>
<TR>
  <TD ALIGN=CENTER BGCOLOR="#AA0000"><FONT COLOR="#FFFFFF"><B>Table</B></FONT></TD>
  <TD ALIGN=CENTER BGCOLOR="#AA0000"><FONT COLOR="#FFFFFF"><B>Component</B></FONT></TD>
  <TD ALIGN=CENTER BGCOLOR="#AA0000"><FONT COLOR="#FFFFFF"><B>Description</B></FONT></TD>
</TR>

<TR>
  <TD><A HREF="[#schema](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#schema)">schema</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Self-documented information about the database</TD>
</TR>

<TR>
  <TD><A HREF="[#sensor](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#sensor)">sensor</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Sensor name</TD>
</TR>

<TR>
  <TD><A HREF="[#event](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#event)">event</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Meta-data about the detected alert</TD>
</TR>

<TR>
  <TD><A HREF="[#signature](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#signature)">signature</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Normalized listing of alert/signature names, priorities, and revision IDs</TD>
</TR>

<TR>
  <TD><A HREF="[#sig_reference](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#sig_reference)">sig_reference</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Reference information for a signature</TD>
</TR>

<TR>
  <TD><A HREF="[#reference](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#reference)">reference</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Reference IDs for a signature</TD>
</TR>

<TR>
  <TD><A HREF="[#reference_system](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#reference_system)">reference_system</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>(lookup table) Reference system list</TD>
</TR>

<TR>
  <TD><A HREF="[#sig_class](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#sig_class)">sig_class</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Normalized listing of alert/signature classifications</TD>
</TR>

<TR>
  <TD><A HREF="[#data](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#data)">data</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>Contents of packet payload</TD>
</TR>

<TR>
  <TD><A HREF="[#iphdr](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#iphdr)">iphdr</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>IP protocol fields</TD>
</TR>

<TR>
  <TD><A HREF="[#tcphdr](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#tcphdr)">tcphdr</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>TCP protocol fields</TD>
</TR>

<TR>
  <TD><A HREF="[#udphdr](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#udphdr)">udphdr</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>UDP protocol fields</TD>
</TR>

<TR>
  <TD><A HREF="[#icmphdr](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#icmphdr)">icmphdr</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>ICMP protocol fields</TD>
</TR>

<TR>
  <TD><A HREF="[#opt](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#opt)">opt</A></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>IP and TCP options</TD>
</TR>

<TR>
  <TD><CODE>detail</CODE></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>(lookup table) Level of detail with which a sensor is logging</TD>
</TR>

<TR>
  <TD><CODE>encoding</CODE></TD>
  <TD ALIGN=CENTER>Snort</TD>
  <TD>(lookup table) Type of encoding used for the packet payload</TD>
</TR>

<TR>
  <TD><CODE>protocols</CODE></TD>
  <TD ALIGN=CENTER>SnortDB extra</TD>
  <TD>(lookup table) Layer-4 (IP encoded) protocol list</TD>
</TR>

<TR>
  <TD><CODE>services</CODE></TD>
  <TD ALIGN=CENTER>SnortDB extra</TD>
  <TD>(lookup table) TCP and UDP service list</TD>
</TR>

<TR>
  <TD><CODE>flags</CODE></TD>
  <TD ALIGN=CENTER>SnortDB extra</TD>
  <TD>(lookup table) TCP flag list</TD>
</TR>

<TR>
  <TD><A HREF="[#acid_ag](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#acid_ag)">acid_ag</A></TD>
  <TD ALIGN=CENTER>ACID</TD>
  <TD>Meta-data for alert groups</TD>
</TR>

<TR>
  <TD><A HREF="[#acid_ag_alert](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#acid_ag_alert)">acid_ag_alert</A></TD>
  <TD ALIGN=CENTER>ACID</TD>
  <TD>Alerts in each alert group</TD>
</TR>

<TR>
  <TD><A HREF="[#acid_ip_cache](view-source:https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html#acid_ip_cache)">acid_ip_cache</A></TD>
  <TD ALIGN=CENTER>ACID</TD>
  <TD>Cached DNS and whois information</TD>
</TR>

</TABLE>

<P>
<P>
<A NAME="schema"></A>
<H3><HR noshade> schema <HR noshade></H3>
<PRE>
+-------+------------------+------+-----+---------------------+----------------------------------------+
| Field | Type             | Null | Key | Default             | Description                            |
+-------+------------------+------+-----+---------------------+----------------------------------------+
| vseq  | int(10) unsigned |      | PRI | 0                   | Database schema ID number (e.g. '102') |
| ctime | datetime         |      |     | 0000-00-00 00:00:00 | Timestamp of database creation time    |
+-------+------------------+------+-----+---------------------+----------------------------------------+

</PRE>


<P>
<P>
<A NAME="sensor"></A>
<H3><HR noshade> sensor <HR noshade></H3>
<PRE>
+-----------+------------------+------+-----+---------+----------------------------------------------+
| Field     | Type             | Null | Key | Default | Description                                  |
+-----------+------------------+------+-----+---------+----------------------------------------------+
| sid       | int(10) unsigned |      | PRI | NULL    | Sensor ID                                    |
| hostname  | text             | YES  |     | NULL    | Hostname of the sensor (IP if can't qualify) |
| interface | text             | YES  |     | NULL    | Network interface (e.g. eth0)                |
| filter    | text             | YES  |     | NULL    | BPF filter                                   |
| detail    | tinyint(4)       | YES  |     | NULL    | Detail level of the logging                  |
| encoding  | tinyint(4)       | YES  |     | NULL    | Encoding format of the payload               |
+-----------+------------------+------+-----+---------+----------------------------------------------+

</PRE>

<P>
<P>
<A NAME="event"></A>
<H3><HR noshade> event <HR noshade></H3>
<PRE>
+-----------+------------------+------+-----+---------------------+----------------------------------------+
| Field     | Type             | Null | Key | Default             | Description                            |
+-----------+------------------+------+-----+---------------------+----------------------------------------+
| sid       | int(10) unsigned |      | PRI | 0                   | Sensor ID                              |
| cid       | int(10) unsigned |      | PRI | 0                   | Event ID                               |
| signature | int(10) unsigned |      | MUL | 0                   | Signature ID                           |
| timestamp | datetime         |      | MUL | 0000-00-00 00:00:00 | Timestamp of when the event was logged |
+-----------+------------------+------+-----+---------------------+----------------------------------------+

</PRE>

<P>
<P>
<A NAME="signature"></A>
<H3><HR noshade> signature <HR noshade></H3>
<PRE>
+--------------+------------------+------+-----+---------+-----------------------+
| Field        | Type             | Null | Key | Default | Description           |
+--------------+------------------+------+-----+---------+-----------------------+
| sig_id       | int(10) unsigned |      | PRI | NULL    | Signature ID          |
| sig_name     | varchar(255)     |      | MUL |         | Signature Name        |
| sig_class_id | int(10) unsigned | YES  | MUL | NULL    | Classification ID     |
| sig_priority | int(10) unsigned | YES  |     | NULL    | Priority              |
| sig_rev      | int(10) unsigned | YES  |     | NULL    | Revision number       |
| sig_sid      | int(10) unsigned | YES  |     | NULL    | Internal signature ID |
+--------------+------------------+------+-----+---------+-----------------------+

</PRE>

<P>
<P>
<A NAME="sig_reference"></A>
<H3><HR noshade> sig_reference <HR noshade></H3>
<PRE>
+---------+------------------+------+-----+---------+-------------------------------------------------+
| Field   | Type             | Null | Key | Default | Description                                     |
+---------+------------------+------+-----+---------+-------------------------------------------------+
| sig_id  | int(10) unsigned |      | PRI | 0       | Signature ID                                    |
| ref_seq | int(10) unsigned |      | PRI | 0       | Reference sequence number (multiple references) |
| ref_id  | int(10) unsigned |      |     | 0       | Reference ID                                    |
+---------+------------------+------+-----+---------+-------------------------------------------------+

</PRE>

<P>
<P>
<A NAME="reference"></A>
<H3><HR noshade> reference <HR noshade></H3>
<PRE>
+---------------+------------------+------+-----+---------+--------------------------------------+
| Field         | Type             | Null | Key | Default | Description                          |
+---------------+------------------+------+-----+---------+--------------------------------------+
| ref_id        | int(10) unsigned |      | PRI | NULL    | Reference ID                         |
| ref_system_id | int(10) unsigned |      |     | 0       | Reference system ID                  |
| ref_tag       | varchar(20)      |      |     |         | Reference tag (e.g. CVE-CAN-2001-01) |
+---------------+------------------+------+-----+---------+--------------------------------------+

</PRE>

<P>
<P>
<A NAME="reference_system"></A>
<H3><HR noshade> reference_system <HR noshade></H3>
<PRE>
+-----------------+------------------+------+-----+---------+----------------------------------+
| Field           | Type             | Null | Key | Default | Description                      |
+-----------------+------------------+------+-----+---------+----------------------------------+
| ref_system_id   | int(10) unsigned |      | PRI | NULL    | Reference system ID              |
| ref_system_name | varchar(20)      | YES  |     | NULL    | Reference system name (e.g. CVE) |
+-----------------+------------------+------+-----+---------+----------------------------------+
</PRE>

<P>
<P>
<A NAME="sig_class"></A>
<H3><HR noshade> sig_class <HR noshade></H3>
<PRE>
+----------------+------------------+------+-----+---------+----------------------------------+
| Field          | Type             | Null | Key | Default | Description                      |
+----------------+------------------+------+-----+---------+----------------------------------+
| sig_class_id   | int(10) unsigned |      | PRI | NULL    | Signature classification ID      |
| sig_class_name | varchar(60)      |      | MUL |         | Classification name (e.g. recon) |
+----------------+------------------+------+-----+---------+----------------------------------+

</PRE>

<P>
<P>
<A NAME="data"></A>
<H3><HR noshade> data <HR noshade></H3>
<PRE>
+--------------+------------------+------+-----+---------+-----------------------------------------------------+
| Field        | Type             | Null | Key | Default | Description                                         |
+--------------+------------------+------+-----+---------+-----------------------------------------------------+
| sid          | int(10) unsigned |      | PRI | 0       | Sensor ID                                           |
| cid          | int(10) unsigned |      | PRI | 0       | Event ID                                            |
| data_payload | text             | YES  |     | NULL    | Packet payload encoded according to sensor.encoding |
+--------------+------------------+------+-----+---------+-----------------------------------------------------+

</PRE>

<P>
<P>
<A NAME="iphdr"></A>
<H3><HR noshade> iphdr <HR noshade></H3>
<PRE>
+----------+----------------------+------+-----+---------+----------------------------------------------+
| Field    | Type                 | Null | Key | Default | Description                                  |
+----------+----------------------+------+-----+---------+----------------------------------------------+
| sid      | int(10) unsigned     |      | PRI | 0       | Sensor ID                                    |
| cid      | int(10) unsigned     |      | PRI | 0       | Event ID                                     |
| ip_src   | int(10) unsigned     |      | MUL | 0       | Source IP address (32-bit unsigned int)      |
| ip_dst   | int(10) unsigned     |      | MUL | 0       | Destination IP address (32-bit unsigned int) |
| ip_ver   | tinyint(3) unsigned  | YES  |     | NULL    | IP version                                   |
| ip_hlen  | tinyint(3) unsigned  | YES  |     | NULL    | IP Header length                             |
| ip_tos   | tinyint(3) unsigned  | YES  |     | NULL    | IP type-of-service                           |
| ip_len   | smallint(5) unsigned | YES  |     | NULL    | IP datagram length                           |
| ip_id    | smallint(5) unsigned | YES  |     | NULL    | IP ID                                        |
| ip_flags | tinyint(3) unsigned  | YES  |     | NULL    | IP flags                                     |
| ip_off   | smallint(5) unsigned | YES  |     | NULL    | IP fragment offset                           |
| ip_ttl   | tinyint(3) unsigned  | YES  |     | NULL    | IP time-to-live                              |
| ip_proto | tinyint(3) unsigned  |      |     | 0       | IP protocol                                  |
| ip_csum  | smallint(5) unsigned | YES  |     | NULL    | IP checksum                                  |
+----------+----------------------+------+-----+---------+----------------------------------------------+

</PRE>

<P>
<P>
<A NAME="tcphdr"></A>
<H3><HR noshade> tcphdr <HR noshade></H3>
<PRE>

+-----------+----------------------+------+-----+---------+----------------------+
| Field     | Type                 | Null | Key | Default | Description          |
+-----------+----------------------+------+-----+---------+----------------------+
| sid       | int(10) unsigned     |      | PRI | 0       | Sensor ID            |
| cid       | int(10) unsigned     |      | PRI | 0       | Event ID             |
| tcp_sport | smallint(5) unsigned |      | MUL | 0       | TCP source port      |
| tcp_dport | smallint(5) unsigned |      | MUL | 0       | TCP destination port |
| tcp_seq   | int(10) unsigned     | YES  |     | NULL    | TCP sequence number  |
| tcp_ack   | int(10) unsigned     | YES  |     | NULL    | TCP ACK number       |
| tcp_off   | tinyint(3) unsigned  | YES  |     | NULL    | TCP offset           |
| tcp_res   | tinyint(3) unsigned  | YES  |     | NULL    | TCP reserved         |
| tcp_flags | tinyint(3) unsigned  |      | MUL | 0       | TCP flags            |
| tcp_win   | smallint(5) unsigned | YES  |     | NULL    | TCP window           |
| tcp_csum  | smallint(5) unsigned | YES  |     | NULL    | TCP checksum         |
| tcp_urp   | smallint(5) unsigned | YES  |     | NULL    | TCP urgent pointer   |
+-----------+----------------------+------+-----+---------+----------------------+

</PRE>

<P>
<P>
<A NAME="udphdr"></A>
<H3><HR noshade> udphdr <HR noshade></H3>
<PRE>

+-----------+----------------------+------+-----+---------+----------------------+
| Field     | Type                 | Null | Key | Default | Description          |
+-----------+----------------------+------+-----+---------+----------------------+
| sid       | int(10) unsigned     |      | PRI | 0       | Sensor ID            |
| cid       | int(10) unsigned     |      | PRI | 0       | Event ID             |
| udp_sport | smallint(5) unsigned |      | MUL | 0       | UDP soure port       |
| udp_dport | smallint(5) unsigned |      | MUL | 0       | UDP destination port |
| udp_len   | smallint(5) unsigned | YES  |     | NULL    | UDP length           |
| udp_csum  | smallint(5) unsigned | YES  |     | NULL    | UDP checksum         |
+-----------+----------------------+------+-----+---------+----------------------+
</PRE>

<P>
<P>
<A NAME="icmphdr"></A>
<H3><HR noshade> icmphdr <HR noshade></H3>
<PRE>
+-----------+----------------------+------+-----+---------+----------------------+
| Field     | Type                 | Null | Key | Default | Description          |
+-----------+----------------------+------+-----+---------+----------------------+
| sid       | int(10) unsigned     |      | PRI | 0       | Sensor ID            |
| cid       | int(10) unsigned     |      | PRI | 0       | Event ID             |
| icmp_type | tinyint(3) unsigned  |      | MUL | 0       | ICMP type            |
| icmp_code | tinyint(3) unsigned  |      |     | 0       | ICMP code            |
| icmp_csum | smallint(5) unsigned | YES  |     | NULL    | ICMP checksum        |
| icmp_id   | smallint(5) unsigned | YES  |     | NULL    | ICMP ID              |
| icmp_seq  | smallint(5) unsigned | YES  |     | NULL    | ICMP sequence number |
+-----------+----------------------+------+-----+---------+----------------------+
</PRE>

<P>
<P>
<A NAME="opt"></A>
<H3><HR noshade> opt <HR noshade></H3>
<PRE>
+-----------+---------------------+------+-----+---------+----------------------------------------+
| Field     | Type                | Null | Key | Default | Description                            |
+-----------+---------------------+------+-----+---------+----------------------------------------+
| sid       | int(10) unsigned    |      | PRI | 0       | Sensor ID                              |
| cid       | int(10) unsigned    |      | PRI | 0       | Event ID                               |
| optid     | int(10) unsigned    |      | PRI | 0       | Option ID (multiple options per alert) |
| opt_proto | tinyint(3) unsigned |      |     | 0       | Option protocol (IP, TCP)              |
| opt_code  | tinyint(3) unsigned |      |     | 0       | Option code                            |
| opt_len   | smallint(6)         | YES  |     | NULL    | Option length                          |
| opt_data  | text                | YES  |     | NULL    | Option data                            |
+-----------+---------------------+------+-----+---------+----------------------------------------+

</PRE>

<P>
<P>
<A NAME="acid_ag"></A>
<H3><HR noshade> acid_ag <HR noshade></H3>
<PRE>

+----------+------------------+------+-----+---------+-----------------------------------+
| Field    | Type             | Null | Key | Default | Description                       |
+----------+------------------+------+-----+---------+-----------------------------------+
| ag_id    | int(10) unsigned |      | PRI | NULL    | Alert Group (AG) ID               |
| ag_name  | varchar(40)      | YES  |     | NULL    | AG name                           |
| ag_desc  | text             | YES  |     | NULL    | AG description                    |
| ag_ctime | datetime         | YES  |     | NULL    | Timestamp of AG creation time     |
| ag_ltime | datetime         | YES  |     | NULL    | Timestamp of last AG modification |
+----------+------------------+------+-----+---------+-----------------------------------+
</PRE>

<P>
<P>
<A NAME="acid_ag_alert"></A>
<H3><HR noshade> acid_ag_alert <HR noshade></H3>
<PRE>

+--------+------------------+------+-----+---------+---------------------+
| Field  | Type             | Null | Key | Default | Description         |
+--------+------------------+------+-----+---------+---------------------+
| ag_id  | int(10) unsigned |      | PRI | 0       | Alert Group (AG) ID |
| ag_sid | int(10) unsigned |      | PRI | 0       | Sensor ID           |
| ag_cid | int(10) unsigned |      | PRI | 0       | Event ID            |
+--------+------------------+------+-----+---------+---------------------+
</PRE>

<P>
<P>
<A NAME="acid_ip_cache"></A>
<H3><HR noshade> acid_ip_cache <HR noshade></H3>
<PRE>
+---------------------+------------------+------+-----+---------+----------------------------------+
| Field               | Type             | Null | Key | Default | Description                      |
+---------------------+------------------+------+-----+---------+----------------------------------+
| ipc_ip              | int(10) unsigned |      | PRI | 0       | IP address (32-bit unsigned int) |
| ipc_fqdn            | varchar(50)      | YES  | MUL | NULL    | FQDN                             |
| ipc_dns_timestamp   | datetime         | YES  |     | NULL    | DNS lookup timestamp             |
| ipc_whois           | text             | YES  |     | NULL    | whois information                |
| ipc_whois_timestamp | datetime         | YES  |     | NULL    | whois lookup time                |
+---------------------+------------------+------+-----+---------+----------------------------------+


</PRE>

---
Pulled from: https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_db_er_v102.html