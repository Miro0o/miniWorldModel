# DNS Resource Record (RR)

[TOC]



## Res
### Related Topics


### Other Resources



## Intro
Every domain, whether it is a Top Level Domain, or an Authoritative server, or simply a single host have a set of **resource records** associated with it in the DNS distributed database. **These RR provide the mapping of hostname to IP address.** The RR is stored in binary format for internal use, but when a RR is transmitted in cyberspace it is text format.

When a query is made to the DNS server, the querier (host/server who sends that query) receives a response which is nothing but the resource record associated with it.


---
The answer, authority, and additional sections all share the same format: a variable number of resource records, where the number of records is specified in the corresponding count field in the header. Each resource record has the following format:
```shell
								1  1  1  1  1  1
  0  1  2  3  4  5  6  7  8  9  0  1  2  3  4  5
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                                               |
/                                               /
/                      NAME                     /
|                                               |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                      TYPE                     |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                     CLASS                     |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                      TTL                      |
|                                               |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                   RDLENGTH                    |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--|
/                     RDATA                     /
/                                               /
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
```

NAME
- a domain name to which this resource record pertains.

TYPE
- two octets containing one of the RR type codes.  This field specifies the meaning of the data in the RDATA field.

CLASS
-  two octets which specify the class of the data in the RDATA field.

TTL
- a 32 bit unsigned integer that specifies the time interval (in seconds) that the resource record may be cached before it should be discarded.  Zero values are interpreted to mean that the RR can only be used for the transaction in progress, and should not be cached.

RDLENGTH
- an unsigned 16 bit integer that specifies the length in octets of the RDATA field.

RDATA
- a variable length string of octets that describes the resource.  The format of this information varies according to the TYPE and CLASS of the resource record. For example, the if the TYPE is A and the CLASS is IN, the RDATA field is a 4 octet ARPA Internet address.



## RR Scheme
The Resource Records is a 5 tuple that contains the following: 
```json
( Name,  Time to live, Class, Type, Value)
```


### 1️⃣ RR Name
Name: It is the domain name to which this resource record belongs to. More than one resource records may exists for the same domain.


### 2️⃣ RR Type
Type: The type field defines the type of resource record – Address, Name Service, Mail Exchange, Canonical Name.

Various type fields along with the details are mentioned below.
#### A /AAA
‘A’ stands for address where 
``` json
Name = Hostname (e.g. yahoo.com)
Value = IP address (e.g. 216.109.112.135)    
```

Thus it can provide mapping of hostname to IP address.
#### CNAME
‘CNAME’ refers to canonical name. It is used to define alias hostname
```json
Name = Alias name (e.g. www.ibm.com)
Value = Real name of that host (e.g. servereast.backup2.ibm.com)
```
#### DNAME

#### NS
‘NS’ stands for Name Service
``` json
Name = Domain name (e.g. yahoo.com)
Value = Host name of Authoritative DNS server (e.g. dns.yahoo.com)
```
#### MX
'MX’ stands for Mail Exchange.
```json
Name = Domain name (e.g. yahoo.com)
Value = Name of mail server associated with that name. (e.g. mx.mail.yahoo.com)
```
#### TXT

#### SOA

#### SRV

#### PTR

#### SPF

#### DMARC

#### DKIM

#### CERT

#### CAA

#### Wildcard

#### DNSKEY
>[!links]
>↗ [DNSSEC (Domain Name System Security Extensions)](../../../../../../../../CyberSecurity/Network%20%28&%20Communication%29%20Security/Network%20Security%20Mechanisms/🏇%20Network%20Security%20Protocol%20Stacks/📱%20Application%20Layer%20Security%20Protocols/Secure%20Communication/DNSSEC%20%28Domain%20Name%20System%20Security%20Extensions%29/DNSSEC%20%28Domain%20Name%20System%20Security%20Extensions%29.md)
>↗ [Key Management](../../../../../../../../CyberSecurity/🚬%20Cryptology%20&%20Secure%20Communication/Key%20Management/Key%20Management.md)

|   |   |   |
|---|---|---|
|DNSKEY|DNS Public Key|发布区域的公钥|
|RRSIG|Resource Record Signature|保存 DNS 数据的数字签名|
|DS|Delegation Signer|建立父区域与子区域的信任关系|
|NSEC|Next Secure|证明域名或记录不存在|
|NSEC3|Next Secure Version 3|基于哈希的不存在性证明|
|NSEC3PARAM|NSEC3 Parameters|NSEC3 相关的参数|
|CDS / CDNSKEY|Child DS / DNSKEY|辅助自动化维护委派信任关系|


### 3️⃣ RR Class
Class: The field usually contains the value ‘IN’ it represents if this record is to be used by internet.


### 4️⃣ RR TTL
Time to live: This is a 32 bit integer. The TTL is measured in seconds. The value zero indicates the data should not be cached.


### 5️⃣ RR Value
Value: This field can be a number, ASCII strings or any domain. The semantics of Name and Value depends on the type field.



## DNS Resource Record Updates
Until now we have seen how DNS is used to find IP address of any host in the cyberspace and the use of it. Here the most important question arise is: How these resource records are inserted into DNS database. For this we consider a real time example, Lets say a company name INetwork is established and want to publish a website on internet. 

The company INetwork approaches the registrar to register its domain name ‘inetwork.com’. The registrar is responsible to maintain uniqueness of domain.

The company INetwork provides the registrar with the names and IP address of their primary and secondary authority DNS server. The registrar enters the information in form of resource record and stores it into DNS database
```json
(   inetwork.com,           NS    ,     dns.inetwork.com   )
(   dns.inetwork.com,       A     ,     203.166.178.34     )
```

The company needs to make sure that the Type ‘A’ resource record for the their web server inetwork.com and Type ‘MX’ resource record for the company’s mail server are entered into our authority DNS server to make sure that others can access your website and employees can use the system to send mails.

#TODO 


## Ref
[Communication Networks/DNS | wikibooks]: https://en.wikibooks.org/wiki/Communication_Networks/DNS

[👍 DNS的各种记录类型的应用解析]: https://www.cnblogs.com/mengdd/p/dns-types.html